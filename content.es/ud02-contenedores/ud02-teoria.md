---
title: "2 · Aprende"
weight: 1
bookToc: true
---

# 2 · Trabajar con contenedores

## Lo que vas a aprender

- Arrancar contenedores **en segundo plano** y con **nombre**.
- **Publicar puertos** para entrar desde el navegador.
- Configurar un contenedor con **variables de entorno**.
- Ver **qué está haciendo**: estado, registros, procesos y consumo.
- **Entrar dentro** de un contenedor en marcha.
- El **ciclo de vida**: crear, arrancar, parar, reiniciar y borrar.

---

## 1. Anatomía de `docker run`

```text
docker run  -d  --name web  -p 8080:80  -e TZ=Europe/Madrid  nginx:alpine
│           │   │           │           │                    │
│           │   │           │           │                    └─ imagen:etiqueta
│           │   │           │           └─ variable de entorno
│           │   │           └─ puerto del EQUIPO : puerto del CONTENEDOR
│           │   └─ nombre del contenedor
│           └─ en segundo plano (detached)
└─ crear y arrancar un contenedor
```

| Opción | Para qué | Si no la pones |
|---|---|---|
| `-d` | Se ejecuta en segundo plano y te devuelve la terminal | La terminal se queda «enganchada» a la salida del contenedor |
| `--name web` | Un nombre fácil para referirte a él | Docker inventa uno (`festive_turing`) |
| `-p 8080:80` | Abre el puerto 8080 del equipo hacia el 80 del contenedor | Nadie de fuera puede llegar al servicio |
| `-e CLAVE=valor` | Configura la aplicación sin cambiar la imagen | Se usan los valores por defecto |
| `--rm` | Borra el contenedor al terminar | El contenedor parado se queda en la lista |
| `-it` | Terminal interactiva (para usar `sh` o `bash` dentro) | No puedes escribir dentro |
| `--restart unless-stopped` | Vuelve a arrancar si se cae o se reinicia el equipo | Si se cae, se queda caído |

> [!IMPORTANT]
> Las opciones van **antes** del nombre de la imagen. Lo que pongas **después** de la imagen es la orden que se ejecuta dentro: `docker run alpine ls -l` ejecuta `ls -l` en el contenedor.

{{< ilustra id="ud02-docker-run" alt="La orden docker run por partes: menos d, en segundo plano; name, el nombre; menos p 8080:80, el puerto de tu equipo y el del contenedor; y al final la imagen nginx:alpine." pie="El puerto de la izquierda es el de tu equipo; el de la derecha, el del contenedor." >}}

---

## 2. Puertos: la puerta de entrada

Un contenedor tiene su propia red. Su puerto 80 no es el puerto 80 de tu equipo. Con `-p` haces una **redirección**, como el portero de un edificio que pasa las visitas del portal al piso:

```mermaid
flowchart LR
    N["Navegador<br/>http://docker-lab:8080"] --> P["Equipo docker-lab<br/>puerto 8080"]
    P -- "-p 8080:80" --> C["Contenedor web<br/>puerto 80 (nginx)"]
```

> [!TIP]
> **Pruébalo.** Dos servidores web a la vez, cada uno en su puerto del equipo:

```bash
docker run -d --name web1 -p 8080:80 nginx:alpine
docker run -d --name web2 -p 8081:80 nginx:alpine
docker ps
```

```text
CONTAINER ID   IMAGE          COMMAND                  CREATED         STATUS         PORTS                  NAMES
3f0c1c8a9e21   nginx:alpine   "/docker-entrypoint.…"   2 seconds ago   Up 2 seconds   0.0.0.0:8081->80/tcp   web2
7f4660f75691   nginx:alpine   "/docker-entrypoint.…"   5 seconds ago   Up 5 seconds   0.0.0.0:8080->80/tcp   web1
```

Los dos usan el puerto 80 **dentro**, y no chocan porque cada uno tiene su red. Lo que no puede repetirse es el puerto del **equipo**. Si intentas un tercero en el 8080:

```text
docker: Error response from daemon: ... Bind for 0.0.0.0:8080 failed: port is already allocated
```

| Forma | Qué significa |
|---|---|
| `-p 8080:80` | Puerto 8080 de **todas** las interfaces del equipo |
| `-p 127.0.0.1:8080:80` | Solo desde el propio equipo (más seguro para paneles de administración) |
| `-p 80` | Un puerto del equipo elegido al azar (míralo con `docker port`) |

{{< animacion titulo="docker run -p 8080:80: la petición entra por el puerto del anfitrión" alto="220" >}}
nodos:
  - {id: nav, x: 80, y: 110, t: "Navegador", sub: "localhost:8080", forma: pc, w: 130, h: 62, c: 4}
  - {id: host, x: 330, y: 110, t: "", w: 240, h: 180, c: 3}
  - {id: ht, x: 330, y: 36, t: "Tu ordenador (anfitrión)", forma: texto, w: 220, h: 20}
  - {id: p8080, x: 225, y: 110, t: "8080", forma: etiqueta, c: 2}
  - {id: ctr, x: 370, y: 115, t: "nginx", sub: "escucha en el 80", w: 120, h: 80, c: 1}
  - {id: p80, x: 310, y: 115, t: "80", forma: etiqueta, c: 1}
  - {id: otro, x: 560, y: 110, t: "Otro equipo", sub: "IP-anfitrión:8080", forma: pc, w: 130, h: 62, c: 4}
pasos:
  - texto: "El contenedor `nginx` escucha en **su** puerto 80, dentro de su red aislada. Desde fuera, nadie llega."
    mostrar: [host, ht, ctr, p80]
  - texto: "`-p 8080:80` abre el **8080 del anfitrión** y lo conecta con el **80 del contenedor** (`anfitrión:contenedor`)."
    mostrar: [p8080]
    resaltar: [p8080, p80]
  - texto: "Abres `http://localhost:8080`: la petición entra por el 8080 y Docker la reenvía al 80 del contenedor."
    mostrar: [nav]
    viaje: [{de: nav, a: p8080, t: "GET /", c: 3, dur: 800}, {de: p8080, a: ctr, t: "GET /", c: 3, dur: 700, tras: 750}]
  - texto: "La respuesta vuelve por el mismo camino. Otros equipos de la red también pueden entrar por `IP-anfitrión:8080`. Para limitarlo al propio equipo: `-p 127.0.0.1:8080:80`."
    mostrar: [otro]
    viaje: [{de: ctr, a: nav, t: "200 OK", c: 2}]
{{< /animacion >}}

> [!TIP]
> **De fuera hacia dentro.** Lee `-p 8080:80` como «entro por el 8080 y llego al 80». El primero es el que escribes en el navegador.

---

## 3. Variables de entorno: configurar sin cambiar la imagen

Muchas imágenes leen su configuración de **variables de entorno**. Es como dejarle una nota al cocinero: la receta (imagen) no cambia, pero hoy le pides la paella sin marisco.

```bash
docker run --rm -e NOM=Maria -e FOGUERA="Portal de Mar" alpine:3.22 \
  sh -c 'echo "Hola $NOM, de la foguera $FOGUERA"'
```

```text
Hola Maria, de la foguera Portal de Mar
```

Un ejemplo real: la imagen oficial de MariaDB **exige** variables para arrancar.

```bash
docker run -d --name bd -e MARIADB_ROOT_PASSWORD=canvia-aco -e MARIADB_DATABASE=foguera mariadb:11.8
```

> [!WARNING]
> ¿Qué variables admite una imagen? Está en su página de **Docker Hub** (sección *Environment Variables*). No se adivinan: se leen.

---

## 4. Ver qué está pasando

| Pregunta | Orden |
|---|---|
| ¿Qué contenedores hay en marcha? | `docker ps` |
| ¿Y los parados? | `docker ps -a` |
| ¿Qué ha escrito por pantalla? | `docker logs web` (`-f` para seguirlo, `--tail 20` las últimas) |
| ¿Qué procesos tiene dentro? | `docker top web` |
| ¿Cuánta CPU y memoria usa? | `docker stats` (`--no-stream` para una foto) |
| ¿Qué puertos tiene publicados? | `docker port web` |
| Todo lo demás (IP, variables, montajes…) | `docker inspect web` |

```bash
docker stats --no-stream --format 'table {{.Name}}\t{{.CPUPerc}}\t{{.MemUsage}}'
docker top web -o pid,user,args
docker inspect web --format 'IP: {{.NetworkSettings.Networks.bridge.IPAddress}}  Estado: {{.State.Status}}'
```

```text
NAME      CPU %     MEM USAGE / LIMIT
web       0.00%     3.602MiB / 7.836GiB

PID                 USER                COMMAND
6115                root                nginx: master process nginx -g daemon off;
6160                101                 nginx: worker process
6161                101                 nginx: worker process

IP: 172.17.0.2  Estado: running
```

**Qué observar.**

- Un nginx en un contenedor ocupa **menos de 4 MB** de memoria.
- `docker top` enseña los procesos **vistos desde el equipo**: el número de proceso (PID) es el del equipo, no el del contenedor. Los procesos del contenedor son procesos normales del sistema, solo que aislados.
- El usuario `101` es el del usuario `nginx` **dentro** de la imagen. Si en tu equipo hay otro usuario con el número 101, aparecerá con ese nombre: los números de usuario se comparten entre el contenedor y el equipo (lo retomaremos en seguridad, unidad 8).

> [!TIP]
> `docker logs` es lo **primero** que hay que mirar cuando un contenedor no funciona. Las aplicaciones bien hechas escriben sus mensajes en la salida estándar precisamente para que Docker los recoja.

---

## 5. Entrar en un contenedor en marcha

`docker exec` ejecuta una orden **dentro** de un contenedor que ya está funcionando, como entrar por SSH, pero sin SSH:

```bash
docker exec web nginx -v
docker exec -it web sh
```

Dentro puedes mirar ficheros, probar la configuración o cambiar algo para hacer una prueba:

```bash
docker exec web sh -c 'echo "<h1>Hola Foguera</h1>" > /usr/share/nginx/html/index.html'
curl -s http://localhost:8080
```

```text
<h1>Hola Foguera</h1>
```

> [!WARNING]
> Cambiar cosas «a mano» dentro de un contenedor está bien **para probar**, nunca como forma de trabajar. Ese cambio no está en la imagen ni en ningún fichero tuyo, y desaparecerá al borrar el contenedor. Lo verás en la sección siguiente.

---

## 6. El ciclo de vida

```mermaid
stateDiagram-v2
    [*] --> Creado: docker create
    Creado --> EnMarcha: docker start
    [*] --> EnMarcha: docker run
    EnMarcha --> Parado: docker stop / el proceso termina
    Parado --> EnMarcha: docker start
    EnMarcha --> EnMarcha: docker restart
    Parado --> [*]: docker rm
    EnMarcha --> [*]: docker rm -f
```

> [!TIP]
> **Pruébalo.** El experimento más importante de la unidad: ¿qué pasa con el cambio que hicimos con `exec`?

```bash
docker stop web
docker ps -a --format 'table {{.Names}}\t{{.Status}}'
docker start web
curl -s http://localhost:8080          # ¿sigue el cambio?
docker rm -f web
docker run -d --name web -p 8080:80 nginx:alpine
curl -s http://localhost:8080 | grep title   # ¿y ahora?
```

```text
NAMES     STATUS
web       Exited (0) Less than a second ago
<h1>Hola Foguera</h1>
<title>Welcome to nginx!</title>
```

| Acción | ¿Se conserva el cambio? | Por qué |
|---|---|---|
| `stop` y `start` | **Sí** | Es el mismo contenedor, solo estaba parado |
| `rm` y volver a `run` | **No** | Es un contenedor **nuevo**, creado desde la imagen original |

### Cuando el contenedor se para solo

Un contenedor vive **mientras vive su proceso principal**. Si el programa termina (bien o con error), el contenedor se para:

```bash
docker run -d --name falla alpine:3.22 sh -c 'echo arrancant; sleep 2; exit 3'
sleep 3
docker ps -a --filter name=falla --format '{{.Status}}'
docker logs falla
```

```text
Exited (3) 1 second ago
arrancant
```

El número entre paréntesis es el **código de salida**: `0` significa que terminó bien; cualquier otro, que hubo un error.

### Políticas de reinicio

| `--restart` | Qué hace |
|---|---|
| `no` (por defecto) | Nunca lo reinicia |
| `on-failure:3` | Lo reinicia si termina con error, hasta 3 veces |
| `unless-stopped` | Siempre, también al reiniciar el equipo, salvo que lo hayas parado tú |
| `always` | Siempre, incluso si lo habías parado (al reiniciar Docker) |

Para un servicio como la web de la foguera, lo habitual es `--restart unless-stopped`.

---

## 7. Errores típicos

| Mensaje o síntoma | Causa | Solución |
|---|---|---|
| `port is already allocated` | Otro contenedor o programa usa ese puerto del equipo | Otro puerto o `docker ps` para ver quién lo tiene |
| `Conflict. The container name "/web" is already in use` | Ya existe un contenedor con ese nombre (aunque esté parado) | `docker rm -f web` o usa otro nombre |
| El contenedor aparece `Exited (1)` nada más arrancar | La aplicación falla al iniciar (falta una variable, error de configuración) | `docker logs nombre` |
| `Exited (0)` nada más arrancar | El programa termina enseguida (una orden que no es un servicio) | Es normal para órdenes puntuales; un servicio debe quedarse en primer plano |
| `OCI runtime exec failed: exec: "bash": executable file not found` | La imagen no tiene `bash` (Alpine y otras imágenes mínimas) | Usa `sh` |
| No se ve la web desde otro equipo | Puerto publicado solo en `127.0.0.1` o cortafuegos | Revisa `docker port` y el cortafuegos |

## 8. Resumen en cinco líneas

1. `docker run -d --name X -p equipo:contenedor -e CLAVE=valor imagen` es la forma más habitual de arrancar un servicio.
2. Los puertos del equipo no se pueden repetir; los de dentro de cada contenedor, sí.
3. `docker logs`, `ps`, `top`, `stats` e `inspect` te dicen qué está pasando.
4. `docker exec` sirve para mirar y probar dentro; no para hacer cambios definitivos.
5. Parar y arrancar conserva el contenedor; borrarlo y crear otro empieza de cero desde la imagen.

## 9. Comprueba que lo has entendido

{{< quiz >}}
- q: "Con `-p 8080:80`, ¿en qué puerto escucha el servicio dentro del contenedor?"
  options: ["8080", "80", "Los dos", "Depende del navegador"]
  answer: 1
  explain: "El formato es EQUIPO:CONTENEDOR. Dentro, nginx escucha en el 80; desde fuera se entra por el 8080."
- q: "Arrancas un contenedor de MariaDB y aparece como `Exited (1)`. ¿Qué haces primero?"
  options: ["Reinstalar Docker", "`docker logs` para leer el error", "Borrar la imagen", "Cambiar el puerto"]
  answer: 1
  explain: "Los registros dicen casi siempre el motivo. En la imagen de MariaDB lo típico es que falte la variable de la contraseña de root."
- q: "Haces un cambio con `docker exec`, después `docker stop` y `docker start`. ¿Sigue el cambio?"
  options: ["Sí, porque es el mismo contenedor", "No, se pierde al parar", "Solo si usaste `-it`", "Solo si el cambio estaba en /tmp"]
  answer: 0
  explain: "Parar no borra. El cambio se pierde cuando se borra el contenedor y se crea otro desde la imagen."
- q: "¿Qué política de reinicio pondrías a la web de la foguera?"
  options: ["`no`", "`on-failure:1`", "`unless-stopped`", "Ninguna, se reinicia a mano"]
  answer: 2
  explain: "`unless-stopped` la levanta si se cae y al reiniciar el servidor, pero respeta que la hayas parado tú a propósito."
- q: "¿Qué hace `docker run alpine:3.22 ls -l /etc`?"
  options: ["Da un error: `ls` no es una opción de Docker", "Ejecuta `ls -l /etc` dentro de un contenedor Alpine y termina", "Lista los ficheros de /etc de tu equipo", "Descarga la carpeta /etc de la imagen"]
  answer: 1
  explain: "Lo que va después del nombre de la imagen es la orden que se ejecuta dentro. Al terminar `ls`, el contenedor se para."
{{< /quiz >}}

> [!NOTE]
> **En el curso de especialización.** El ciclo de vida y las opciones de `docker run` se repasan en [Despliegue · UD02 · 3. Ciclo de vida de un contenedor](https://lorenalresusta.github.io/Despliegue-Contenedores/ud02-motores-contenedores/ud02-teoria/#3-ciclo-de-vida-de-un-contenedor), junto con otros motores como Podman.

> [!TIP]
> **Ponte a prueba.** ¿Has terminado la unidad? Intenta ganar la medalla en el [juego](/ud02-contenedores/ud02-juego/): quiz, parejas y caza de errores.
