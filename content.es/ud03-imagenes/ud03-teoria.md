---
title: "3 · Aprende"
weight: 1
bookToc: true
---

# 3 · Imágenes y registros

## Lo que vas a aprender

- Leer el **nombre completo** de una imagen: registro, usuario, repositorio y etiqueta.
- Elegir una imagen **de confianza** en Docker Hub.
- Qué son las **capas** y por qué hacen que Docker sea rápido.
- **Inspeccionar** una imagen para saber qué hace al arrancar.
- **Limpiar** el disco sin romper nada.

---

## 1. El nombre completo de una imagen

Cuando escribes `nginx`, Docker completa el nombre por su cuenta:

```text
docker.io / library / nginx : alpine
│           │         │       │
│           │         │       └─ etiqueta (versión). Si no pones nada: latest
│           │         └─ repositorio (la aplicación)
│           └─ usuario u organización. «library» = imágenes oficiales
└─ registro. Si no pones nada: Docker Hub (docker.io)
```

| Lo que escribes | Lo que Docker entiende |
|---|---|
| `nginx` | `docker.io/library/nginx:latest` |
| `mariadb:11.8` | `docker.io/library/mariadb:11.8` |
| `bitnami/redis:7.4` | `docker.io/bitnami/redis:7.4` |
| `ghcr.io/lorena/foguera:1.0` | Registro de GitHub, usuario `lorena`, repositorio `foguera`, etiqueta `1.0` |

{{< ilustra id="ud03-nombre-imagen" alt="El nombre completo docker.io/library/nginx:alpine por partes: registro, usuario u organización, repositorio y etiqueta. Si solo se escribe nginx, Docker completa el resto y pone la etiqueta latest." pie="Lo gris lo pone Docker si no lo escribes." >}}

### Las etiquetas

Una misma imagen puede tener **varias etiquetas**, igual que una persona puede tener nombre y mote:

```bash
docker pull nginx:1.31-alpine
docker images --format 'table {{.Repository}}:{{.Tag}}\t{{.ID}}' | grep nginx
```

```text
nginx:1.31-alpine   7fc0fb4af7bf
nginx:alpine        7fc0fb4af7bf
```

El mismo identificador (`7fc0fb4af7bf`): `alpine` y `1.31-alpine` apuntan hoy a la **misma** imagen. Mañana, cuando salga nginx 1.32, `alpine` apuntará a la nueva y `1.31-alpine` seguirá en la 1.31.

| Etiqueta | Qué significa | ¿Para producción? |
|---|---|---|
| `latest` | «La última que se publicó» (no necesariamente la más estable) | **No**: cambia sin avisar |
| `11` | Última versión de la rama 11 | Con cuidado |
| `11.8` | Rama 11.8: recibe correcciones, no cambios grandes | **Sí**, lo habitual |
| `11.8.3` | Esa versión exacta | Sí, si quieres control total |
| `alpine`, `slim` | Variantes más pequeñas de la misma aplicación | Según el caso |

> [!IMPORTANT]
> **Nunca uses `latest` en algo que importe.** Si el `compose.yaml` de la web de la foguera dice `mariadb:latest`, el día que salga una versión mayor tu base de datos se actualizará sola al recrear el contenedor, quizá con cambios incompatibles. Fija la versión: `mariadb:11.8`.

> [!TIP]
> **Hazte la pregunta del año que viene.** Si dentro de un año vuelves a ejecutar esta orden, ¿tendrás lo mismo? Si la etiqueta es `latest`, no lo sabes.

---

## 2. Registros y Docker Hub

Un **registro** es un almacén de imágenes. Docker Hub es el público por defecto, pero hay otros:

| Registro | Dirección | Uso típico |
|---|---|---|
| Docker Hub | `docker.io` | Imágenes oficiales y de la comunidad |
| GitHub Container Registry | `ghcr.io` | Imágenes de proyectos que están en GitHub |
| Quay | `quay.io` | Proyectos de Red Hat y comunidad |
| Registro propio | `registro.foguera.test:5000` | Imágenes internas de una empresa (curso de especialización) |

### ¿De quién me fío?

En Docker Hub cualquiera puede publicar. Busca estas marcas:

| Marca | Qué garantiza |
|---|---|
| **Docker Official Image** | Mantenida por Docker y los autores del programa; revisada y actualizada. Son las de `library/` |
| **Verified Publisher** | La publica la empresa que hace el programa (por ejemplo, Bitnami, Grafana) |
| Ninguna marca | Cualquier persona. Mira cuándo se actualizó, cuántas descargas tiene y si enlaza al código del `Dockerfile` |

> [!CAUTION]
> Una imagen es **software que vas a ejecutar** en tu servidor. Una imagen desconocida puede llevar un minero de criptomonedas o una puerta trasera. Usa imágenes oficiales o verificadas siempre que existan.

---

## 3. Las capas: por qué Docker es rápido

Una imagen no es un único fichero: es una **pila de capas**, como las de una paella o una lasaña. Cada capa añade o cambia ficheros respecto a la de abajo.

```mermaid
flowchart BT
    L1["Capa 1 · sistema base Alpine (8 MB)"] --> L2["Capa 2 · nginx instalado (50 MB)"]
    L2 --> L3["Capa 3 · ficheros de configuración"]
    L3 --> L4["Capa 4 · script de arranque"]
    L4 --> RW["Capa del contenedor<br/>(lectura y escritura, temporal)"]
```

- Las capas de la imagen son de **solo lectura** y se **comparten**: si tienes diez imágenes basadas en Alpine, la capa de Alpine se guarda una sola vez.
- Cada contenedor añade encima **una capa propia de escritura**. Ahí van los cambios que haces dentro… y por eso desaparecen al borrarlo.
- Al descargar, solo se bajan las capas que no tienes: verás `Already exists` en las demás.

```bash
docker history nginx:alpine --format 'table {{.CreatedBy}}\t{{.Size}}' | head -8
```

```text
CREATED BY                                      SIZE
RUN /bin/sh -c set -x     && apkArch="$(cat …   52.4MB
ENV ACME_VERSION=0.4.2                          0B
ENV NJS_RELEASE=1                               0B
ENV NJS_VERSION=1.0.2                           0B
CMD ["nginx" "-g" "daemon off;"]                0B
STOPSIGNAL SIGQUIT                              0B
EXPOSE map[80/tcp:{}]                           0B
```

**Qué observar.** Cada línea es un paso del `Dockerfile` con el que se construyó (unidad 4). Los pasos que solo cambian la configuración (`ENV`, `CMD`, `EXPOSE`) ocupan 0 bytes; los que instalan programas (`RUN`), lo que pesa lo instalado.

{{< animacion titulo="Capas compartidas entre imágenes" alto="240" >}}
nodos:
  - {id: l1, x: 170, y: 200, t: "debian:bookworm-slim", sub: "74 MB", w: 230, h: 40, c: 4}
  - {id: l2, x: 170, y: 155, t: "PHP 8.4", sub: "60 MB", w: 230, h: 40, c: 3}
  - {id: l3, x: 170, y: 110, t: "Apache", sub: "20 MB", w: 230, h: 40, c: 2}
  - {id: l4, x: 170, y: 65, t: "Tu web", sub: "2 MB", w: 230, h: 40, c: 1}
  - {id: t1, x: 170, y: 22, t: "imagen mitienda:1.0", forma: texto, w: 200, h: 20}
  - {id: m1, x: 470, y: 200, t: "debian:bookworm-slim", sub: "ya descargada", w: 230, h: 40, c: 4}
  - {id: m2, x: 470, y: 155, t: "PHP 8.4", sub: "ya descargada", w: 230, h: 40, c: 3}
  - {id: m3, x: 470, y: 110, t: "Otra app", sub: "5 MB", w: 230, h: 40, c: 5}
  - {id: t2, x: 470, y: 65, t: "imagen otraapp:1.0", forma: texto, w: 200, h: 20}
  - {id: hub, x: 600, y: 22, t: "Docker Hub", forma: etiqueta, c: 3}
pasos:
  - texto: "Una imagen es una **pila de capas de solo lectura**. Cada instrucción del Dockerfile añade una."
    mostrar: [l1, l2, l3, l4, t1]
  - texto: "Descargas otra imagen que parte de la **misma base** y del **mismo PHP**."
    mostrar: [t2, hub]
  - texto: "Docker ve que esas capas ya las tiene (mismo identificador) y **no las vuelve a descargar ni a guardar**."
    mostrar: [m1, m2]
    resaltar: [m1, m2, l1, l2]
  - texto: "Solo baja la capa nueva: **5 MB en lugar de 140**. Por eso actualizar tu código es rápido: solo cambia la capa de arriba."
    mostrar: [m3]
    resaltar: [m3]
    viaje: [{de: hub, a: m3, t: "5 MB", c: 3}]
{{< /animacion >}}

---

## 4. Inspeccionar una imagen

Antes de usar una imagen conviene saber **qué hace al arrancar**, **qué puerto usa** y **con qué usuario** se ejecuta:

```bash
docker image inspect nginx:alpine \
  --format 'Arranque: {{.Config.Entrypoint}} {{.Config.Cmd}} · Puertos: {{.Config.ExposedPorts}} · Usuario: "{{.Config.User}}"'
docker image inspect nginx:alpine --format 'Creada: {{.Created}} · Arquitectura: {{.Architecture}} · Capas: {{len .RootFS.Layers}}'
```

```text
Arranque: [/docker-entrypoint.sh] [nginx -g daemon off;] · Puertos: map[80/tcp:{}] · Usuario: ""
Creada: 2026-11-23T20:09:45.086377252Z · Arquitectura: amd64 · Capas: 8
```

| Dato | Qué te dice |
|---|---|
| `Entrypoint` + `Cmd` | Lo que se ejecuta al arrancar: `/docker-entrypoint.sh nginx -g "daemon off;"` |
| `ExposedPorts` | El puerto en el que escucha la aplicación: el que pondrás a la derecha de `-p` |
| `User` vacío | Arranca como **root** (lo veremos en seguridad) |
| `Created` | Si una imagen lleva años sin actualizarse, desconfía |

---

## 5. Elegir variante: tamaño frente a comodidad

```bash
docker pull python:3.13-slim
docker pull python:3.13-alpine
docker images --format 'table {{.Repository}}:{{.Tag}}\t{{.Size}}' | grep python
```

```text
python:3.13-slim     178MB
python:3.13-alpine   70.5MB
```

| Variante | Base | Ventajas | Inconvenientes |
|---|---|---|---|
| (sin sufijo) | Debian completo | Trae de todo; lo más compatible | Grande |
| `slim` | Debian recortado | Compatible y bastante más pequeña | Faltan herramientas |
| `alpine` | Alpine Linux | Muy pequeña | Usa otra biblioteca de C (musl): a veces hay programas que no funcionan igual |

> [!TIP]
> Para empezar, `slim` es un buen término medio. Si la imagen va a descargarse muchas veces (en muchos servidores o en cada despliegue), cada MB cuenta.

---

## 6. Limpiar el disco

Las imágenes ocupan mucho y se acumulan. Primero **mira** y después **borra**:

```bash
docker system df
```

```text
TYPE            TOTAL     ACTIVE    SIZE      RECLAIMABLE
Images          8         0         1.918GB   1.905GB (99%)
Containers      0         0         0B        0B
Local Volumes   1         0         20B       20B (100%)
Build Cache     21        0         505.7MB   423.3MB
```

| Orden | Qué borra | Riesgo |
|---|---|---|
| `docker rmi nginx:1.31-alpine` | Esa etiqueta (la imagen, si no tiene más etiquetas ni contenedores) | Bajo |
| `docker image prune` | Imágenes sin nombre (`<none>`), restos de construcciones | Bajo |
| `docker image prune -a` | **Todas** las imágenes que no use ningún contenedor | Medio: habrá que volver a descargarlas |
| `docker builder prune` | La caché de construcción | Bajo: la próxima construcción tardará más |
| `docker system prune -a --volumes` | Todo lo que no esté en uso, **volúmenes incluidos** | **Alto**: puedes perder datos |

> [!CAUTION]
> Un volumen «sin usar» puede ser la base de datos de un servicio que simplemente está parado. Nunca añadas `--volumes` a un `prune` en un servidor sin saber qué hay dentro.

---

## 7. Errores típicos

| Mensaje | Causa | Solución |
|---|---|---|
| `manifest for nginx:1.99 not found` | Esa etiqueta no existe | Mira las etiquetas en la pestaña *Tags* de Docker Hub |
| `pull access denied ... repository does not exist or may require 'docker login'` | Nombre mal escrito o imagen privada | Revisa el nombre; si es privada, `docker login` |
| `toomanyrequests: You have reached your pull rate limit` | Docker Hub limita las descargas anónimas | Inicia sesión con una cuenta gratuita o usa una caché del centro |
| `conflict: unable to remove repository reference ... container ... is using its referenced image` | Hay un contenedor (aunque esté parado) creado con esa imagen | Borra antes el contenedor |
| `no matching manifest for linux/arm64` | La imagen no existe para tu arquitectura (por ejemplo, un Mac con chip Apple) | Busca otra imagen o usa `--platform linux/amd64` (más lento) |

## 8. Resumen en cinco líneas

1. Nombre completo: `registro/usuario/repositorio:etiqueta`; si omites partes, Docker usa Docker Hub, `library` y `latest`.
2. Fija siempre la versión (`mariadb:11.8`) y evita `latest`.
3. Usa imágenes oficiales o de editores verificados.
4. Una imagen es una pila de capas de solo lectura que se comparten; el contenedor añade una capa temporal de escritura.
5. Antes de limpiar, `docker system df`; y cuidado con `--volumes`.

## 9. Comprueba que lo has entendido

{{< quiz >}}
- q: "¿Qué imagen descarga `docker pull mariadb`?"
  options: ["La versión más estable", "`docker.io/library/mariadb:latest`", "La misma versión que tengas instalada en el sistema", "Ninguna: hay que indicar la versión"]
  answer: 1
  explain: "Sin etiqueta, Docker usa `latest`, que es la última publicada, no necesariamente la más adecuada."
- q: "`nginx:alpine` y `nginx:1.31-alpine` tienen el mismo ID. ¿Qué significa?"
  options: ["Que una es copia de la otra y ocupan el doble", "Que son dos nombres para la misma imagen", "Que hay un error en Docker", "Que una de ellas está corrupta"]
  answer: 1
  explain: "Las etiquetas son nombres. Hoy las dos apuntan a la misma imagen y solo se guarda una vez."
- q: "Tienes 5 imágenes basadas en Alpine. ¿Cuántas veces se guarda la capa de Alpine?"
  options: ["5", "1", "Ninguna, se descarga cada vez", "Depende del tamaño"]
  answer: 1
  explain: "Las capas se identifican por su contenido y se comparten entre imágenes."
- q: "¿Qué dato de `docker image inspect` te dice qué puerto poner a la derecha de `-p`?"
  options: ["`Cmd`", "`ExposedPorts`", "`Architecture`", "`RootFS`"]
  answer: 1
  explain: "`ExposedPorts` documenta en qué puerto escucha la aplicación dentro del contenedor."
- q: "¿Qué orden es peligrosa en un servidor con servicios parados?"
  options: ["`docker system df`", "`docker image prune`", "`docker system prune -a --volumes`", "`docker images`"]
  answer: 2
  explain: "Con `--volumes` borra los volúmenes que no use ningún contenedor en marcha, aunque guarden datos de un servicio parado."
{{< /quiz >}}

> [!NOTE]
> **En el curso de especialización.** [Despliegue · UD02 · 4. Imágenes, etiquetas y registros](https://lorenalresusta.github.io/Despliegue-Contenedores/ud02-motores-contenedores/ud02-teoria/#4-imágenes-etiquetas-y-registros) amplía los registros, incluido un registro privado con TLS y autenticación (práctica 2.6).

> [!TIP]
> **Ponte a prueba.** ¿Has terminado la unidad? Intenta ganar la medalla en el [juego](/ud03-imagenes/ud03-juego/): quiz, parejas y caza de errores.
