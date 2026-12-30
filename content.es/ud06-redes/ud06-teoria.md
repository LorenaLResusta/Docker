---
title: "6 · Aprende"
weight: 1
bookToc: true
---

# 6 · Redes

## Lo que vas a aprender

- Cómo está conectado un contenedor a la red.
- Por qué en la red por defecto los contenedores **no se encuentran por nombre**.
- Crear **redes propias** con DNS interno.
- **Aislar** servicios: que la base de datos no sea accesible desde fuera.
- Qué es exactamente **publicar un puerto** y cuándo no hace falta.

---

## 1. Cómo se conecta un contenedor

Docker crea dentro de tu equipo una especie de **switch virtual** (un *bridge*) y conecta a él cada contenedor, con su propia IP privada. Desde ahí, Docker hace NAT para que los contenedores salgan a Internet, igual que el router de casa.

```mermaid
flowchart LR
    INT((Internet)) --- EQ["Equipo docker-lab<br/>192.168.56.10"]
    EQ --- BR["Switch virtual docker0<br/>172.17.0.1"]
    BR --- C1["web<br/>172.17.0.2"]
    BR --- C2["bd<br/>172.17.0.3"]
```

```bash
docker network ls
```

```text
NETWORK ID     NAME      DRIVER    SCOPE
300789f064b7   bridge    bridge    local
7de6c1390f6f   host      host      local
a670cf8415c1   none      null      local
```

| Red | Qué es | Cuándo |
|---|---|---|
| `bridge` | La red por defecto: todos los contenedores sin `--network` van aquí | Pruebas rápidas |
| `host` | El contenedor usa **directamente** la red del equipo, sin aislamiento | Casos muy concretos de rendimiento |
| `none` | Sin red (solo `lo`) | Procesos que no deben comunicarse con nada |
| **Las tuyas** | Redes que creas con `docker network create` | **Siempre que haya varios contenedores** |

---

## 2. El problema de la red por defecto

En la red `bridge` por defecto los contenedores tienen IP, pero **no se encuentran por nombre**:

```bash
docker run -d --name servidor nginx:alpine
docker run --rm alpine:3.22 wget -qO- -T 3 http://servidor
```

```text
wget: bad address 'servidor'
```

Y usar la IP no es buena idea: **cambia** cada vez que se recrea el contenedor.

{{< ilustra id="ud06-dns" alt="En la red por defecto los contenedores solo se encuentran por IP, y la IP cambia al recrearlos. En una red propia se encuentran por su nombre: web llama a db." pie="En una red propia se llama por el nombre, que no cambia." >}}

---

## 3. Redes propias: DNS incluido

En una red creada por ti, Docker hace de **servidor DNS**: cada contenedor se encuentra por su **nombre**.

```bash
docker network create red-foguera
docker run -d --name servidor --network red-foguera nginx:alpine
docker run --rm --network red-foguera alpine:3.22 sh -c 'getent hosts servidor; wget -qO- http://servidor | grep title'
```

```text
172.18.0.2        servidor  servidor
<title>Welcome to nginx!</title>
```

> [!IMPORTANT]
> Esta es la forma en que la web se conecta a su base de datos: en la configuración de WordPress pones `DB_HOST=db`, y `db` es **el nombre del contenedor** de MariaDB en la misma red. Docker Compose (unidad 7) crea esta red automáticamente.

{{< animacion titulo="En una red propia, los contenedores se llaman por su nombre" alto="230" >}}
nodos:
  - {id: red, x: 320, y: 125, t: "", w: 520, h: 170, c: 3}
  - {id: rt, x: 320, y: 55, t: "red mitienda-net", forma: texto, w: 200, h: 20}
  - {id: web, x: 160, y: 140, t: "web", sub: "172.20.0.2", w: 120, h: 56, c: 1}
  - {id: dns, x: 320, y: 140, t: "DNS de Docker", sub: "127.0.0.11", w: 130, h: 50, c: 5}
  - {id: bd, x: 480, y: 140, t: "bd", sub: "172.20.0.3", w: 120, h: 56, c: 2}
pasos:
  - texto: "`docker network create mitienda-net` y arrancas `web` y `bd` con `--network mitienda-net`."
    mostrar: [red, rt, web, bd]
  - texto: "El código de la web se conecta a `bd:3306`. No hace falta saber la IP: pregunta al **DNS interno** de Docker."
    mostrar: [dns]
    viaje: [{de: web, a: dns, t: "¿bd?", c: 1}]
  - texto: "El DNS responde con la IP actual del contenedor `bd`."
    viaje: [{de: dns, a: web, t: "172.20.0.3", c: 5}]
  - texto: "Y la web conecta directamente. Si `bd` se recrea con otra IP, **el nombre sigue funcionando**. En la red `bridge` por defecto esto no pasa."
    resaltar: [bd]
    viaje: [{de: web, a: bd, t: "SQL", c: 3}]
{{< /animacion >}}

---

## 4. Publicar puertos o no

Dentro de una red, los contenedores se hablan por **cualquier** puerto, sin `-p`. Publicar (`-p`) solo hace falta para que entre tráfico **desde fuera** del equipo.

| Servicio | ¿Publicar puerto? | Por qué |
|---|---|---|
| La web (nginx, WordPress) | **Sí** (`-p 80:80` o detrás de un proxy) | La visitan personas desde fuera |
| La base de datos | **No** | Solo la usa la web, que está en la misma red |
| Un panel de administración (Adminer) | Solo en `127.0.0.1` | Accesible desde el propio servidor o un túnel SSH |

> [!CAUTION]
> Publicar el puerto 3306 de MariaDB «para probar» con `-p 3306:3306` lo deja abierto a toda la red, y Docker añade sus reglas al cortafuegos **por delante** de las tuyas: aunque `ufw` diga que el 3306 está cerrado, quedará abierto. Si necesitas entrar desde el equipo, `-p 127.0.0.1:3306:3306`.

{{< ilustra id="ud06-publicar" alt="La web publica el puerto 8080 y se ve desde fuera. La base de datos no publica ninguno: la web llega a ella por la red interna, pero desde fuera no se puede entrar." pie="Solo se publica lo que tiene que verse desde fuera." >}}

---

## 5. Aislar con varias redes

Un contenedor puede estar en **varias redes** a la vez. Así se separa lo público de lo interno, como las zonas de un cortafuegos (lo viste en SAD):

```mermaid
flowchart LR
    U((Visitante)) -- ":80" --> P["proxy"]
    subgraph front ["red front"]
      P --- A["app"]
    end
    subgraph back ["red back"]
      A2["app"] --- BD[("basedades")]
    end
    A -. mismo contenedor .- A2
```

```bash
docker network create front
docker network create back
docker run -d --name basedades --network back -e MARIADB_ROOT_PASSWORD=x mariadb:11.8
docker run -d --name app --network back nginx:alpine
docker network connect front app
docker run -d --name proxy --network front nginx:alpine
docker exec proxy sh -c 'getent hosts app; getent hosts basedades || echo "basedades: no encontrado"'
docker exec app getent hosts basedades
```

```text
172.20.0.2        app  app
basedades: no encontrado
172.21.0.2        basedades  basedades
```

**Qué observar.** `proxy` ve a `app`, pero **no** a `basedades`: están en redes distintas. `app` está en las dos y ve a ambos. Si alguien compromete el proxy, la base de datos no está a su alcance.

---

## 6. Herramientas para investigar la red

| Pregunta | Orden |
|---|---|
| ¿En qué redes está un contenedor y con qué IP? | `docker inspect app --format '{{range $k,$v := .NetworkSettings.Networks}}{{$k}}={{$v.IPAddress}} {{end}}'` |
| ¿Qué contenedores hay en una red? | `docker network inspect back --format '{{range .Containers}}{{.Name}} {{end}}'` |
| ¿Resuelve el nombre? | `docker exec web getent hosts db` |
| ¿Llega al puerto? | `docker run --rm --network red alpine:3.22 nc -zv db 3306` |
| ¿Qué puertos están publicados? | `docker port web` |

> [!TIP]
> Si la imagen no trae herramientas de red (muy habitual), no las instales en ella: arranca un contenedor auxiliar **en la misma red** (`--network red-foguera`) con `alpine` o `nicolaka/netshoot` y prueba desde ahí.

> [!TIP]
> **Pregunta en orden:** ¿están en la misma red?, ¿resuelve el nombre?, ¿responde el puerto? Para en el primer «no»: ahí está el fallo.

---

## 7. Errores típicos

| Síntoma | Causa | Solución |
|---|---|---|
| `bad address 'db'` / `Unknown MySQL server host 'db'` | Los contenedores están en la red por defecto o en redes distintas | Ponlos en la misma red propia |
| La web dice que no conecta con la base de datos, pero el nombre resuelve | La base de datos aún está arrancando | Espera o usa un `healthcheck` (unidad 7) |
| Desde fuera no se llega al servicio | Puerto sin publicar, publicado en `127.0.0.1` o la aplicación escucha solo en `127.0.0.1` **dentro** del contenedor | `docker port`; la aplicación debe escuchar en `0.0.0.0` |
| `network ... has active endpoints` al borrar una red | Hay contenedores conectados | `docker network disconnect` o borra los contenedores |
| Dos proyectos se ven entre sí sin querer | Comparten una red | Una red por proyecto |

## 8. Resumen en cinco líneas

1. Cada contenedor tiene su IP en una red virtual; las IP cambian, los nombres no.
2. En la red por defecto no hay DNS por nombre: crea siempre redes propias.
3. En la misma red, los contenedores se hablan por cualquier puerto sin `-p`.
4. Publica solo lo que deben ver desde fuera; nunca la base de datos.
5. Varias redes = aislamiento, como las zonas de un cortafuegos.

## 9. Comprueba que lo has entendido

{{< quiz >}}
- q: "WordPress no conecta con `DB_HOST=db` y los dos contenedores se crearon con `docker run` sin `--network`. ¿Por qué?"
  options: ["Porque falta publicar el 3306", "Porque en la red por defecto no hay DNS por nombre", "Porque WordPress no admite nombres", "Porque MariaDB solo acepta IP"]
  answer: 1
  explain: "En la red `bridge` por defecto no se resuelven los nombres. En una red propia, `db` se resolvería a la IP del contenedor."
- q: "¿Hace falta `-p 3306:3306` para que la web hable con MariaDB en la misma red?"
  options: ["Sí, siempre", "No: dentro de la red se usa cualquier puerto directamente", "Solo con MariaDB 11", "Solo si la web está en otro equipo"]
  answer: 1
  explain: "`-p` es para entrar desde fuera del equipo. Entre contenedores de la misma red no hace falta, y publicar la base de datos es un riesgo."
- q: "El contenedor `proxy` está en la red `front` y `basedades` solo en `back`. ¿Puede `proxy` conectarse a `basedades`?"
  options: ["Sí, todos los contenedores se ven", "No: están en redes distintas", "Solo por IP", "Solo si se reinicia Docker"]
  answer: 1
  explain: "Cada red está aislada. Solo los contenedores conectados a las dos redes ven a ambos lados."
- q: "¿Por qué no conviene configurar la aplicación con la IP del contenedor de la base de datos?"
  options: ["Porque las IP son públicas", "Porque la IP cambia al recrear el contenedor", "Porque Docker no permite IP", "Porque es más lento"]
  answer: 1
  explain: "Cada contenedor nuevo puede recibir otra IP. El nombre en una red propia siempre apunta al contenedor actual."
- q: "Publicas `-p 3306:3306` y `ufw` dice que el 3306 está cerrado. ¿Está protegido?"
  options: ["Sí, ufw manda", "No: Docker añade sus reglas antes que las de ufw", "Solo para IPv6", "Depende del navegador"]
  answer: 1
  explain: "Docker gestiona sus propias reglas de iptables/nftables para los puertos publicados. Si no quieres exponerlo, no lo publiques, o publícalo en 127.0.0.1."
{{< /quiz >}}

> [!NOTE]
> **En el curso de especialización.** [Despliegue · UD04 · 1. Redes en Docker](https://lorenalresusta.github.io/Despliegue-Contenedores/ud04-redes-almacenamiento/ud04-teoria/#1-redes-en-docker) amplía los controladores (*macvlan*, *overlay*) y la práctica [4.1 Redes de Docker y DNS interno](https://lorenalresusta.github.io/Despliegue-Contenedores/ud04-redes-almacenamiento/ud04-practicas/#práctica-41--redes-de-docker-y-dns-interno).

> [!TIP]
> **Ponte a prueba.** ¿Has terminado la unidad? Intenta ganar la medalla en el [juego](/ud06-redes/ud06-juego/): quiz, parejas y caza de errores.
