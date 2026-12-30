---
title: "1 · Aprende"
weight: 1
bookToc: true
---

# 1 · Qué es Docker

## Lo que vas a aprender

- Qué problema resuelve Docker y por qué se usa en todas partes.
- La diferencia entre una **máquina virtual** y un **contenedor**.
- La diferencia entre una **imagen** y un **contenedor** (la más importante del curso).
- Qué piezas forman Docker y qué pasa cuando escribes `docker run`.
- Arrancar tu primer contenedor y entender cada línea de lo que sale.

---

## 1. El problema: «en mi ordenador funciona»

La comisión de una foguera quiere una web con WordPress. Para que funcione hacen falta Apache, PHP 8.4 con varias extensiones y MariaDB, con versiones que encajen entre sí. Tú lo instalas en tu portátil y funciona. Lo instalas en el servidor y… falla: allí hay PHP 8.2, falta una extensión y MariaDB es otra versión.

{{< ilustra id="ud01-problema" alt="Una aplicación que funciona en el portátil de Ana, con PHP 8.4, falla en el de Luis, con PHP 7, y en el servidor, sin la biblioteca. Dentro de un contenedor viaja con todo lo que necesita y funciona igual en los tres." pie="El contenedor lleva dentro lo que la aplicación necesita." >}}

Docker resuelve esto **empaquetando la aplicación junto con todo lo que necesita** (programas, bibliotecas, configuración) en una **imagen**. Esa imagen se ejecuta igual en tu portátil, en el servidor del instituto o en la nube.

> [!IMPORTANT]
> **La idea clave.** Con Docker no instalas la aplicación en el sistema: ejecutas una **imagen** que ya la trae instalada. El sistema solo necesita tener Docker.

### Una comparación: los contenedores del puerto de Alicante

Antes de los contenedores de mercancías, cargar un barco era un caos: sacos, cajas, barriles, cada uno con su forma. Desde que todo viaja en **contenedores de tamaño estándar**, a la grúa le da igual si dentro hay naranjas o turrón: los mueve igual, los apila igual y caben en cualquier barco, tren o camión.

| Puerto | Docker |
|---|---|
| Contenedor estándar | Contenedor Docker |
| Lo que va dentro (naranjas, turrón) | Tu aplicación (WordPress, una API, una base de datos) |
| La grúa, el barco, el camión | Docker Engine en cualquier servidor |
| El plano para fabricar contenedores iguales | La **imagen** |

---

## 2. Máquina virtual frente a contenedor

Ya conoces las máquinas virtuales (VirtualBox, Proxmox): cada una lleva **su propio sistema operativo completo**. Un contenedor, en cambio, **comparte el núcleo (kernel) del sistema** y solo lleva la aplicación y sus bibliotecas.

```mermaid
flowchart TB
    subgraph VM["Máquinas virtuales"]
      direction TB
      H1[Hardware] --> HV[Hipervisor]
      HV --> G1["SO invitado completo<br/>+ WordPress"]
      HV --> G2["SO invitado completo<br/>+ MariaDB"]
    end
    subgraph CT["Contenedores"]
      direction TB
      H2[Hardware] --> OS["Sistema operativo<br/>(un solo núcleo Linux)"]
      OS --> D[Docker Engine]
      D --> C1["WordPress<br/>+ bibliotecas"]
      D --> C2["MariaDB<br/>+ bibliotecas"]
    end
```

| | Máquina virtual | Contenedor |
|---|---|---|
| Qué lleva dentro | Un sistema operativo entero | Solo la aplicación y sus bibliotecas |
| Tamaño típico | Varios GB | De unos pocos MB a unos cientos |
| Tiempo de arranque | Minutos | Segundos o menos |
| Aislamiento | Muy fuerte (hardware virtual) | Fuerte, pero comparte el núcleo |
| Puede ejecutar otro SO (Windows dentro de Linux) | Sí | No: un contenedor Linux necesita un núcleo Linux |
| Uso típico | Servidores completos, sistemas distintos | Aplicaciones y servicios |

> [!NOTE]
> No compiten: lo habitual es tener **máquinas virtuales con Docker dentro**. Es justo lo que harás en este curso con `docker-lab`.

{{< animacion titulo="Máquina virtual frente a contenedor" alto="250" >}}
nodos:
  - {id: hw1, x: 165, y: 225, t: "Hardware", w: 290, h: 30, c: 4}
  - {id: hv, x: 165, y: 187, t: "Hipervisor", w: 290, h: 30, c: 4}
  - {id: so1, x: 90, y: 140, t: "SO invitado", sub: "1-2 GB", w: 140, h: 44, c: 6}
  - {id: so2, x: 240, y: 140, t: "SO invitado", sub: "1-2 GB", w: 140, h: 44, c: 6}
  - {id: a1, x: 90, y: 88, t: "App A", w: 140, h: 40, c: 1}
  - {id: a2, x: 240, y: 88, t: "App B", w: 140, h: 40, c: 1}
  - {id: t1, x: 165, y: 30, t: "Máquinas virtuales", forma: texto, w: 200, h: 22}
  - {id: hw2, x: 475, y: 225, t: "Hardware", w: 290, h: 30, c: 4}
  - {id: so3, x: 475, y: 187, t: "Linux del anfitrión (un solo núcleo)", w: 290, h: 30, c: 6}
  - {id: dk, x: 475, y: 149, t: "Docker", w: 290, h: 30, c: 3}
  - {id: b1, x: 380, y: 100, t: "App A", sub: "+ librerías", w: 90, h: 46, c: 1}
  - {id: b2, x: 475, y: 100, t: "App B", sub: "+ librerías", w: 90, h: 46, c: 1}
  - {id: b3, x: 570, y: 100, t: "App C", sub: "+ librerías", w: 90, h: 46, c: 1}
  - {id: t2, x: 475, y: 30, t: "Contenedores", forma: texto, w: 200, h: 22}
pasos:
  - texto: "Con **máquinas virtuales**, el hipervisor simula ordenadores completos sobre el hardware."
    mostrar: [hw1, hv, t1]
  - texto: "Cada máquina virtual arranca **su propio sistema operativo**: gigas de disco y RAM, y un minuto de arranque."
    mostrar: [so1, so2, a1, a2]
    resaltar: [so1, so2]
  - texto: "Con **contenedores**, todos comparten **el núcleo del anfitrión**. Docker solo aísla procesos."
    mostrar: [hw2, so3, dk, t2]
    resaltar: [so3]
  - texto: "Cada contenedor lleva solo la aplicación y sus librerías: **megas** y arranque **en segundos**. En el mismo equipo caben muchos más."
    mostrar: [b1, b2, b3]
    resaltar: [b1, b2, b3]
{{< /animacion >}}

---

## 3. Imagen y contenedor: la diferencia que hay que tener clara

| | **Imagen** | **Contenedor** |
|---|---|---|
| Qué es | Una plantilla de solo lectura | Una copia en marcha de esa plantilla |
| Comparación | La receta de la paella | Cada paella que cocinas con esa receta |
| Comparación (informática) | Un programa instalado | El programa abierto en ejecución |
| Cuántos | Una imagen `nginx` | Tantos contenedores `nginx` como quieras |
| ¿Cambia? | Nunca | Sí: puede escribir ficheros, pero esos cambios se pierden al borrarlo |

```mermaid
flowchart LR
    I[("Imagen<br/>nginx:alpine")] -- docker run --> C1["Contenedor<br/>web1"]
    I -- docker run --> C2["Contenedor<br/>web2"]
    I -- docker run --> C3["Contenedor<br/>web3"]
```

> [!IMPORTANT]
> Si te quedas con una sola idea de esta unidad: **las imágenes no cambian; los contenedores son temporales**. Todo lo que guardes dentro de un contenedor desaparece cuando lo borras. Por eso existen los volúmenes (unidad 5).

> [!TIP]
> **Para no confundirlas:** la imagen se construye y se descarga; el contenedor se arranca, se para y se borra. Si el verbo es «arrancar», hablas de un contenedor.

---

## 4. Las piezas de Docker

```mermaid
flowchart LR
    U["Tú<br/>docker run nginx"] --> CLI["Cliente docker<br/>(la orden)"]
    CLI -- API --> E["Docker Engine<br/>(dockerd)"]
    E --> R[("Registro<br/>Docker Hub")]
    E --> CT["containerd y runc<br/>crean el contenedor"]
```

| Pieza | Qué hace |
|---|---|
| **Cliente** (`docker`) | La orden que escribes. Solo envía peticiones |
| **Docker Engine** (`dockerd`) | El servicio que hace el trabajo: descarga imágenes, crea redes, arranca contenedores |
| **Registro** | El «almacén» de imágenes en Internet. El público por defecto es **Docker Hub** |
| **containerd y runc** | Las piezas de bajo nivel que crean el contenedor con las funciones de aislamiento del núcleo Linux |

¿Cómo aísla el núcleo a un contenedor? Con dos mecanismos de Linux:

- **Namespaces**: cada contenedor ve **sus propios** procesos, red, nombre de equipo y ficheros. Es como unas anteojeras.
- **Cgroups**: limitan **cuánta** CPU y memoria puede usar. Es como un contador de la luz con límite.

No necesitas dominarlos para usar Docker, pero sí saber que existen: en el curso de especialización se estudian a fondo.

---

## 5. Tu primer contenedor

> [!TIP]
> **Pruébalo.** Si aún no tienes Docker, sigue antes [Preparar el entorno](/guia/entorno/).

```bash
docker run --rm hello-world
```

```text
Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world
4f55086f7dd0: Pull complete
Digest: sha256:1e4c05b897a751332ce85c7e9449da2d93514ea2dea6dbb0e2753c9e949b2bfa
Status: Downloaded newer image for hello-world:latest

Hello from Docker!
This message shows that your installation appears to be working correctly.
...
```

Qué ha pasado, paso a paso:

| Línea | Qué significa |
|---|---|
| `Unable to find image 'hello-world:latest' locally` | Docker busca la imagen en tu equipo y no la tiene |
| `Pulling from library/hello-world` | La descarga de Docker Hub (`library` son las imágenes oficiales) |
| `Pull complete` | Ha descargado la capa (las imágenes se descargan por capas, unidad 3) |
| `Digest: sha256:…` | La «huella» única de esa imagen exacta |
| `Hello from Docker!` | Lo que imprime el programa **dentro** del contenedor |

`--rm` le dice a Docker que **borre el contenedor al terminar**. Si lo vuelves a ejecutar, ya no descarga nada: la imagen está en tu equipo.

### Un contenedor con un sistema Linux mínimo

```bash
docker run --rm alpine:3.22 echo "Hola desde un contenedor"
docker run --rm alpine:3.22 sh -c 'cat /etc/os-release | head -2; hostname; ps'
```

```text
Hola desde un contenedor
NAME="Alpine Linux"
ID=alpine
2dc4f3eb89cf
PID   USER     TIME  COMMAND
    1 root      0:00 ps
```

**Qué observar:**

- Tu equipo es Debian, pero **dentro** del contenedor el sistema dice ser Alpine Linux: el contenedor trae sus propios ficheros.
- El nombre del equipo es un identificador raro: cada contenedor tiene el suyo.
- `ps` solo ve **un proceso**, con el número 1: el contenedor no ve los procesos de tu equipo. Eso son los *namespaces* en acción.

### Un servidor web en tres segundos

```bash
docker run -d --name web -p 8080:80 nginx:alpine
curl -I http://localhost:8080
```

```text
HTTP/1.1 200 OK
Server: nginx/1.31.10
```

Abre `http://localhost:8080` (o `http://IP-de-docker-lab:8080` desde tu equipo) en el navegador: verás «Welcome to nginx!». Tienes un servidor web funcionando sin haber instalado nginx en el sistema. Lo explicaremos opción por opción en la unidad 2. Para borrarlo:

```bash
docker rm -f web
```

---

## 6. Errores típicos

| Mensaje | Causa | Solución |
|---|---|---|
| `permission denied while trying to connect to the Docker daemon socket` | Tu usuario no está en el grupo `docker`, o no has vuelto a iniciar sesión | `sudo usermod -aG docker $USER` y cerrar sesión |
| `Cannot connect to the Docker daemon at unix:///var/run/docker.sock. Is the docker daemon running?` | El servicio está parado | `sudo systemctl start docker` |
| `Unable to find image ... pull access denied` | Nombre de imagen mal escrito o imagen privada | Revisa el nombre: `ngnix` ≠ `nginx` |
| `Bind for 0.0.0.0:8080 failed: port is already allocated` | Ya hay otro contenedor (o programa) usando el puerto 8080 | Usa otro (`-p 8081:80`) o borra el otro contenedor |
| `Conflict. The container name "/web" is already in use` | Ya existe un contenedor con ese nombre, aunque esté parado | `docker rm -f web` y repite |

## 7. Resumen en cinco líneas

1. Docker empaqueta una aplicación con todo lo que necesita para que funcione igual en cualquier sitio.
2. Un contenedor comparte el núcleo del sistema; una máquina virtual lleva su propio sistema operativo.
3. La **imagen** es la plantilla que no cambia; el **contenedor** es una copia en marcha, temporal.
4. El cliente `docker` habla con **Docker Engine**, que descarga imágenes de un **registro** y crea los contenedores.
5. `docker run imagen` descarga la imagen si hace falta y arranca un contenedor.

## 8. Comprueba que lo has entendido

{{< quiz >}}
- q: "¿Qué es una imagen de Docker?"
  options: ["Un contenedor que está parado", "Una plantilla de solo lectura a partir de la que se crean contenedores", "Una captura de pantalla de un contenedor", "Una máquina virtual comprimida"]
  answer: 1
  explain: "La imagen es la plantilla (la receta). Cada contenedor es una copia en marcha (cada paella)."
- q: "Borras un contenedor en el que habías creado un fichero. ¿Qué pasa con el fichero?"
  options: ["Se guarda en la imagen", "Se pierde", "Se copia a tu carpeta personal", "Docker pregunta si quieres conservarlo"]
  answer: 1
  explain: "Los cambios dentro de un contenedor viven en una capa temporal que desaparece con él. Para conservar datos se usan volúmenes (unidad 5)."
- q: "¿Por qué un contenedor arranca mucho más rápido que una máquina virtual?"
  options: ["Porque usa menos memoria RAM", "Porque no arranca un sistema operativo: usa el núcleo del equipo", "Porque está comprimido", "Porque Docker es más moderno"]
  answer: 1
  explain: "Un contenedor es un proceso aislado; no hay que arrancar ningún núcleo ni sistema operativo invitado."
- q: "Dentro de un contenedor Alpine ejecutas `ps` y solo ves un proceso. ¿Por qué?"
  options: ["Porque Alpine no tiene procesos", "Porque el contenedor tiene su propio espacio de procesos (namespace)", "Porque `ps` no funciona en contenedores", "Porque Docker oculta los procesos de root"]
  answer: 1
  explain: "Los namespaces hacen que el contenedor vea solo sus propios procesos, como si fuera un sistema aparte."
- q: "¿Qué hace la opción `--rm` en `docker run --rm hello-world`?"
  options: ["Borra la imagen al terminar", "Borra el contenedor al terminar", "Reinicia el contenedor si falla", "Ejecuta el contenedor como root"]
  answer: 1
  explain: "`--rm` borra el contenedor cuando termina. La imagen se queda en el equipo para la próxima vez."
{{< /quiz >}}

> [!NOTE]
> **En el curso de especialización.** Los mecanismos de esta unidad (namespaces, cgroups, sistemas de ficheros en capas, OCI) se estudian a fondo en [Despliegue · UD01 Virtualización ligera](https://lorenalresusta.github.io/Despliegue-Contenedores/ud01-virtualizacion-ligera/ud01-teoria/), con la práctica [1.1 Máquina virtual frente a contenedor](https://lorenalresusta.github.io/Despliegue-Contenedores/ud01-virtualizacion-ligera/ud01-practicas/#práctica-11--máquina-virtual-frente-a-contenedor).

> [!TIP]
> **Ponte a prueba.** ¿Has terminado la unidad? Intenta ganar la medalla en el [juego](/ud01-que-es-docker/ud01-juego/): quiz, parejas y caza de errores.
