---
title: "4 · Aprende"
weight: 1
bookToc: true
---

# 4 · Crear imágenes con Dockerfile

## Lo que vas a aprender

- Escribir un **Dockerfile** y entender cada instrucción.
- **Construir** una imagen y ponerle nombre y versión.
- Aprovechar la **caché de capas** para que construir sea rápido.
- La diferencia entre `CMD` y `ENTRYPOINT`.
- Hacer imágenes **pequeñas** con construcción en **varias etapas**.
- **Publicar** tu imagen en un registro.

---

## 1. Qué es un Dockerfile

Un Dockerfile es una **receta**: una lista de pasos, en orden, para fabricar una imagen. Cada paso parte del resultado del anterior.

```mermaid
flowchart LR
    D["Dockerfile<br/>(la receta)"] -- docker build --> I[("Imagen<br/>(el plato preparado)")]
    I -- docker run --> C["Contenedor<br/>(la ración servida)"]
```

### Tu primer Dockerfile

Una pequeña aplicación en Python que saluda. Crea una carpeta `hola` con dos ficheros.

`app.py`:

```python
from http.server import BaseHTTPRequestHandler, HTTPServer
import os, socket

class Hola(BaseHTTPRequestHandler):
    def do_GET(self):
        missatge = os.environ.get("MISSATGE", "Hola")
        cos = f"{missatge} des del contenidor {socket.gethostname()}\n".encode()
        self.send_response(200)
        self.send_header("Content-Type", "text/plain; charset=utf-8")
        self.end_headers()
        self.wfile.write(cos)

HTTPServer(("0.0.0.0", 8000), Hola).serve_forever()
```

`Dockerfile`:

```dockerfile
FROM python:3.13-alpine
WORKDIR /app
COPY app.py .
ENV MISSATGE="Bon dia"
EXPOSE 8000
USER nobody
CMD ["python", "app.py"]
```

| Línea | Qué hace | En la receta |
|---|---|---|
| `FROM python:3.13-alpine` | Parte de una imagen que ya tiene Python | «Parte de una base de arroz ya preparada» |
| `WORKDIR /app` | Crea la carpeta `/app` y se coloca en ella | «Trabaja en esta cazuela» |
| `COPY app.py .` | Copia el fichero de tu carpeta a la imagen | «Añade tu ingrediente» |
| `ENV MISSATGE="Bon dia"` | Valor por defecto de una variable de entorno | «Punto de sal por defecto» |
| `EXPOSE 8000` | Documenta el puerto en el que escucha | Una etiqueta en el táper |
| `USER nobody` | A partir de aquí, se ejecuta sin privilegios | «Que lo sirva un camarero, no el jefe» |
| `CMD [...]` | La orden que se ejecuta al arrancar el contenedor | «Cómo se sirve» |

### Construir y ejecutar

```bash
cd hola
docker build -t hola:1.0 .
docker run -d --name hola -p 8000:8000 hola:1.0
curl http://localhost:8000
docker run -d --name hola2 -p 8001:8000 -e MISSATGE="Bona vesprada" hola:1.0
curl http://localhost:8001
```

```text
Bon dia des del contenidor 240341c0aef5
Bona vesprada des del contenidor b3f35387401e
```

- `-t hola:1.0` pone **nombre y etiqueta** a la imagen.
- El `.` final es el **contexto**: la carpeta cuyos ficheros puede usar `COPY`.
- La misma imagen da dos saludos distintos: `ENV` pone el valor por defecto y `-e` lo cambia al arrancar.

---

## 2. Las instrucciones que más usarás

| Instrucción | Para qué | Ejemplo |
|---|---|---|
| `FROM` | Imagen de partida (siempre la primera) | `FROM php:8.4-apache` |
| `RUN` | Ejecutar una orden **al construir** (instalar paquetes) | `RUN apt-get update && apt-get install -y curl` |
| `COPY` | Copiar ficheros de tu carpeta a la imagen | `COPY public/ /var/www/html/` |
| `WORKDIR` | Carpeta de trabajo para lo que viene después | `WORKDIR /app` |
| `ENV` | Variable de entorno con valor por defecto | `ENV TZ=Europe/Madrid` |
| `ARG` | Variable que solo existe **al construir** | `ARG VERSIO=1.0` |
| `EXPOSE` | Documentar el puerto | `EXPOSE 80` |
| `USER` | Usuario con el que se ejecuta lo siguiente | `USER www-data` |
| `CMD` | Orden por defecto al arrancar | `CMD ["apache2-foreground"]` |
| `ENTRYPOINT` | Programa fijo al arrancar (`CMD` pasa a ser sus argumentos) | `ENTRYPOINT ["/hola"]` |
| `HEALTHCHECK` | Prueba para saber si la aplicación responde | `HEALTHCHECK CMD curl -f http://localhost/ \|\| exit 1` |
| `LABEL` | Metadatos: autor, versión, descripción | `LABEL org.opencontainers.image.authors="Lorena"` |

> [!IMPORTANT]
> **`RUN` se ejecuta al construir; `CMD` al arrancar.** `RUN apt-get install` deja el programa instalado dentro de la imagen. `CMD` no hace nada al construir: solo dice qué arrancar cuando alguien haga `docker run`.

### `CMD` frente a `ENTRYPOINT`

| | `CMD ["python", "app.py"]` | `ENTRYPOINT ["python", "app.py"]` |
|---|---|---|
| `docker run img` | Ejecuta `python app.py` | Ejecuta `python app.py` |
| `docker run img sh` | Ejecuta `sh` (**sustituye** a `CMD`) | Ejecuta `python app.py sh` (se **añade** como argumento) |
| Uso típico | Imágenes de aplicaciones: fácil entrar con `sh` | Imágenes que son «un programa»: `docker run mi-herramienta --version` |

{{< ilustra id="ud04-cmd-entrypoint" alt="CMD es la orden por defecto: si se escribe otra al arrancar, la sustituye. ENTRYPOINT es fijo: lo que se escribe al arrancar se añade detrás como argumento." pie="Al escribir algo tras el nombre de la imagen, CMD se cambia y ENTRYPOINT se queda." >}}

> [!TIP]
> Escribe siempre `CMD` y `ENTRYPOINT` en **formato JSON** (`["programa", "arg"]`). En formato texto (`CMD python app.py`) se ejecutan a través de `sh` y el programa no recibe bien las señales para pararse: `docker stop` tardará 10 segundos y lo acabará matando.

---

## 3. La caché de capas: construir rápido

Cada instrucción crea una capa. Al volver a construir, Docker **reutiliza** las capas que no han cambiado (`CACHED`) y rehace a partir de la primera que cambia.

Cambia una palabra de `app.py` y vuelve a construir:

```bash
docker build --progress=plain -t hola:1.1 . 2>&1 | grep -E '^#[0-9]+ (\[|CACHED)'
```

```text
#5 [1/3] FROM docker.io/library/python:3.13-alpine@sha256:9ef1a5...
#6 [2/3] WORKDIR /app
#6 CACHED
#7 [3/3] COPY app.py .
```

`WORKDIR` sale de la caché; `COPY app.py` se rehace porque el fichero ha cambiado. Todo lo que hubiera **después** también se rehace.

> [!IMPORTANT]
> **Ordena de lo que menos cambia a lo que más cambia.** Primero instalar dependencias (cambian poco), después copiar tu código (cambia cada día). Si copias el código antes de instalar, cada cambio de una coma reinstala todo.

```dockerfile
# ❌ Lento: cualquier cambio en el código reinstala las dependencias
COPY . .
RUN pip install -r requirements.txt

# ✅ Rápido: las dependencias solo se reinstalan si cambia requirements.txt
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
```

{{< ilustra id="ud04-cache" alt="Dos órdenes para el mismo Dockerfile. Si se copia todo el código antes de instalar dependencias, cambiar una línea obliga a instalarlas otra vez. Si primero se copia la lista de dependencias y se instala, al cambiar el código solo se rehace la última capa." pie="Se rehace desde la primera capa que cambia: lo que cambia mucho, al final." >}}

### `.dockerignore`

Igual que `.gitignore`: lo que no debe entrar en el contexto ni en la imagen.

```text
.git
.env
*.log
node_modules
__pycache__
```

> [!CAUTION]
> Sin `.dockerignore`, un `COPY . .` mete en la imagen tu `.env` con contraseñas o la carpeta `.git` con todo el historial. Cualquiera que tenga la imagen podrá leerlos.

{{< animacion titulo="La caché de capas: el orden importa" alto="240" >}}
nodos:
  - {id: i1, x: 200, y: 40, t: "FROM php:8.4-apache", w: 280, h: 34, c: 4}
  - {id: i2, x: 200, y: 85, t: "COPY composer.json .", w: 280, h: 34, c: 3}
  - {id: i3, x: 200, y: 130, t: "RUN composer install", w: 280, h: 34, c: 3}
  - {id: i4, x: 200, y: 175, t: "COPY . .", w: 280, h: 34, c: 1}
  - {id: s1, x: 470, y: 40, t: "en caché", forma: etiqueta, c: 2}
  - {id: s2, x: 470, y: 85, t: "en caché", forma: etiqueta, c: 2}
  - {id: s3, x: 470, y: 130, t: "en caché", forma: etiqueta, c: 2}
  - {id: s4, x: 470, y: 175, t: "se reconstruye", forma: etiqueta, c: 6}
  - {id: tot, x: 200, y: 220, t: "", forma: texto, w: 360, h: 20}
pasos:
  - texto: "Primera construcción: Docker ejecuta las cuatro instrucciones y guarda cada resultado como una capa."
    mostrar: [i1, i2, i3, i4, tot]
    cambiar: {tot: "Tiempo: 95 s"}
  - texto: "Cambias una línea de tu código PHP y vuelves a construir. Docker comprueba cada instrucción **de arriba abajo**."
    resaltar: [i4]
  - texto: "Las tres primeras no han cambiado: las reutiliza **de la caché**. `composer install`, la lenta, no se repite."
    mostrar: [s1, s2, s3]
    resaltar: [s1, s2, s3]
  - texto: "Solo se rehace la capa del código (y todas las de debajo). Por eso: **lo que cambia poco, arriba; tu código, al final**."
    mostrar: [s4]
    cambiar: {tot: "Tiempo: 3 s"}
    resaltar: [s4]
{{< /animacion >}}

> [!TIP]
> **Construye dos veces seguidas.** La segunda debería salir casi toda en `CACHED`. Después cambia una coma del código y repite: verás desde qué línea se rehace todo.

---

## 4. Imágenes de verdad: una aplicación PHP

La aplicación de socios de la foguera (la de IAW) necesita PHP con la extensión para MariaDB:

```dockerfile
FROM php:8.4-apache
RUN docker-php-ext-install pdo_mysql
COPY public/ /var/www/html/
```

`docker-php-ext-install` es un script que traen las imágenes oficiales de PHP para compilar extensiones. La pondremos a funcionar con su base de datos en la unidad 7.

### Buenas costumbres con `RUN`

```dockerfile
# ✅ Una sola capa, sin dejar la lista de paquetes descargada
RUN apt-get update \
 && apt-get install -y --no-install-recommends curl unzip \
 && rm -rf /var/lib/apt/lists/*
```

- `apt-get update` y `install` en el **mismo** `RUN`: si van separados, la caché puede reutilizar un `update` viejo.
- `--no-install-recommends` y borrar `/var/lib/apt/lists` reducen el tamaño.

---

## 5. Construcción en varias etapas (multi-stage)

Para compilar un programa hacen falta compiladores y bibliotecas que **no** necesitas para ejecutarlo. La solución: una etapa para compilar y otra, mínima, solo con el resultado.

```dockerfile
# Etapa 1: compilar
FROM golang:1.25-alpine AS compila
WORKDIR /src
COPY main.go .
RUN CGO_ENABLED=0 go build -o /hola main.go

# Etapa 2: solo el binario
FROM scratch
COPY --from=compila /hola /hola
EXPOSE 8000
USER 65534
ENTRYPOINT ["/hola"]
```

```bash
docker build -t hola-go:1.0 .
docker images --format 'table {{.Repository}}:{{.Tag}}\t{{.Size}}' | grep hola
```

```text
hola-go:1.0   12.6MB
hola:1.0      69.9MB
```

```mermaid
flowchart LR
    A["Etapa compila<br/>golang:1.25-alpine<br/>(más de 250 MB)"] -- "COPY --from=compila<br/>solo /hola" --> B["Imagen final<br/>FROM scratch<br/>12.6 MB"]
```

**Qué observar.** `scratch` es una imagen **vacía**: ni shell, ni `ls`, ni nada. La imagen final solo contiene el programa. Si intentas `docker exec -it ... sh` te dirá `executable file not found`. Menos cosas dentro = menos tamaño y **menos superficie de ataque**.

---

## 6. Publicar tu imagen

Para usarla en otro equipo, se sube a un registro. Con Docker Hub (cuenta gratuita):

```bash
docker login
docker tag hola:1.0 TU_USUARIO/hola:1.0
docker push TU_USUARIO/hola:1.0
```

Desde cualquier otro equipo con Docker:

```bash
docker run -d -p 8000:8000 TU_USUARIO/hola:1.0
```

> [!WARNING]
> Las imágenes públicas las puede descargar **cualquiera**. Antes de hacer `push`, asegúrate de que no llevan contraseñas, claves ni datos personales (`docker history` y `.dockerignore`).

---

## 7. Errores típicos

| Mensaje | Causa | Solución |
|---|---|---|
| `COPY failed: file not found in build context` | El fichero no está en la carpeta del contexto, o lo excluye `.dockerignore` | Construye desde la carpeta correcta (`.` del final) |
| `failed to solve: ... "/bin/sh -c apt-get install ...": exit code: 100` | Falta `apt-get update` en el mismo `RUN`, o el paquete no existe | `apt-get update && apt-get install -y ...` |
| `/bin/sh: apt-get: not found` | La imagen base es Alpine | En Alpine se usa `apk add --no-cache paquete` |
| `docker stop` tarda 10 s | `CMD` en formato texto: el programa no recibe la señal | Formato JSON: `CMD ["programa"]` |
| `permission denied` al arrancar | `USER` sin permisos sobre los ficheros copiados | `COPY --chown=usuario:grupo ...` |
| La imagen pesa muchísimo | Herramientas de compilación, cachés de paquetes o `COPY . .` con basura | Multi-etapa, limpiar en el mismo `RUN`, `.dockerignore` |

## 8. Resumen en cinco líneas

1. El Dockerfile es la receta: `FROM`, `RUN`, `COPY`, `ENV`, `EXPOSE`, `USER` y `CMD` cubren casi todo.
2. `docker build -t nombre:versión .` construye; el punto es el contexto.
3. La caché reutiliza capas: lo que menos cambia, arriba.
4. Multi-etapa: compilar en una imagen grande y copiar solo el resultado a una pequeña.
5. `docker tag` + `docker push` publican la imagen; nunca con secretos dentro.

## 9. Comprueba que lo has entendido

{{< quiz >}}
- q: "¿Cuándo se ejecuta un `RUN apt-get install -y curl`?"
  options: ["Cada vez que arranca un contenedor", "Al construir la imagen", "Al descargar la imagen", "Al hacer `docker exec`"]
  answer: 1
  explain: "`RUN` se ejecuta en `docker build` y su resultado queda guardado en una capa de la imagen."
- q: "Cambias una línea de tu código y la construcción vuelve a instalar todas las dependencias. ¿Qué está mal?"
  options: ["La caché está estropeada", "Copias el código antes de instalar las dependencias", "Falta `EXPOSE`", "Usas `CMD` en lugar de `ENTRYPOINT`"]
  answer: 1
  explain: "Al cambiar el código cambia esa capa y todas las de después. Copia primero el fichero de dependencias, instala, y copia el código al final."
- q: "Con `CMD [\"python\", \"app.py\"]`, ¿qué hace `docker run img sh`?"
  options: ["Ejecuta `python app.py sh`", "Ejecuta `sh` en lugar de la aplicación", "Da un error", "Ejecuta las dos cosas"]
  answer: 1
  explain: "Lo que pones después de la imagen sustituye a `CMD`. Con `ENTRYPOINT` se añadiría como argumento."
- q: "¿Para qué sirve la construcción en varias etapas?"
  options: ["Para construir más deprisa", "Para que la imagen final no lleve las herramientas de compilación", "Para tener varias versiones de la imagen", "Para usar varios `CMD`"]
  answer: 1
  explain: "Se compila en una etapa grande y solo se copia el resultado a una imagen mínima: menos tamaño y menos superficie de ataque."
- q: "¿Qué evita un `.dockerignore` con `.env`?"
  options: ["Que la imagen pese más", "Que tus contraseñas acaben dentro de la imagen", "Que Docker lea las variables", "Que el contenedor arranque"]
  answer: 1
  explain: "Sin él, un `COPY . .` copiaría el `.env` a la imagen y cualquiera con la imagen podría leerlo."
{{< /quiz >}}

> [!NOTE]
> **En el curso de especialización.** [Despliegue · UD02 · 5. Construir imágenes](https://lorenalresusta.github.io/Despliegue-Contenedores/ud02-motores-contenedores/ud02-teoria/#5-construir-imágenes-dockerfile) y la práctica [2.4 Mi primer Dockerfile](https://lorenalresusta.github.io/Despliegue-Contenedores/ud02-motores-contenedores/ud02-practicas/#práctica-24--mi-primer-dockerfile) parten de aquí.

> [!TIP]
> **Ponte a prueba.** ¿Has terminado la unidad? Intenta ganar la medalla en el [juego](/ud04-dockerfile/ud04-juego/): quiz, parejas y caza de errores.
