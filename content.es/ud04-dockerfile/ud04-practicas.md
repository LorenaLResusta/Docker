---
title: "4 · Practica"
weight: 2
bookToc: true
---

# 4 · Practica

---

## Ejercicio 4.1 · La web de la foguera dentro de la imagen

{{< practica num="4.1" tipo="Guiada" duracion="30 min" nivel="1" ra="IAW (UD01)" entorno="docker-lab · nginx" entrega="no" >}}

En la unidad 2 cambiabas la página con `exec` y se perdía al borrar el contenedor. Ahora métela en una imagen.

1. Crea una carpeta `web-foguera` con un `index.html` y un `estil.css` sencillos.
2. Escribe un `Dockerfile` basado en `nginx:1.31-alpine` que copie esos ficheros a `/usr/share/nginx/html/`.
3. Construye la imagen `foguera-web:1.0` y arráncala en el puerto 8088.
4. Borra el contenedor, crea otro: ¿sigue tu página?

{{% details "Solución" %}}
```bash
mkdir -p web-foguera && cd web-foguera
cat > index.html <<'EOF'
<!DOCTYPE html>
<html lang="ca"><head><meta charset="utf-8"><title>FogueraAlacant</title>
<link rel="stylesheet" href="estil.css"></head>
<body><h1>FogueraAlacant</h1><p>Web en obres. Ens veiem en la plantà!</p></body></html>
EOF
echo 'body{font-family:sans-serif;background:#fffaf0}h1{color:#b3121f}' > estil.css
cat > Dockerfile <<'EOF'
FROM nginx:1.31-alpine
COPY index.html estil.css /usr/share/nginx/html/
EOF
docker build -t foguera-web:1.0 .
docker run -d --name foguera -p 8088:80 foguera-web:1.0
curl -s http://localhost:8088 | grep h1
docker rm -f foguera && docker run -d --name foguera -p 8088:80 foguera-web:1.0
curl -s http://localhost:8088 | grep h1     # sigue: está en la imagen
```

La página está ahora **en la imagen**: cada contenedor nuevo la trae. Para cambiarla hay que construir una imagen nueva (`foguera-web:1.1`).
{{% /details %}}

---

## Ejercicio 4.2 · Mejora la imagen de Python

{{< practica num="4.2" tipo="Guiada" duracion="40 min" nivel="2" ra="Despliegue (UD02)" entorno="docker-lab · python" entrega="no" >}}

Parte de la aplicación `hola` de la teoría y añádele:

1. Un fichero `requirements.txt` con una dependencia (por ejemplo, `requests==2.32.3`) instalada **antes** de copiar el código.
2. Un `.dockerignore` que excluya `.env`, `.git` y `__pycache__`.
3. Una etiqueta `LABEL` con tu nombre y la versión.
4. Un `HEALTHCHECK` que compruebe cada 30 s que la aplicación responde.

Construye dos veces cambiando solo `app.py` y comprueba que la instalación de dependencias sale `CACHED`.

{{% details "Solución" %}}
```dockerfile
FROM python:3.13-alpine
LABEL org.opencontainers.image.authors="Lorena López" org.opencontainers.image.version="1.2"
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app.py .
ENV MISSATGE="Bon dia"
EXPOSE 8000
USER nobody
HEALTHCHECK --interval=30s --timeout=3s \
  CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:8000')" || exit 1
CMD ["python", "app.py"]
```

```bash
docker build -t hola:1.2 .
sed -i 's/Hola/Ei/' app.py
docker build --progress=plain -t hola:1.3 . 2>&1 | grep -A1 'pip install'
docker run -d --name hola -p 8000:8000 hola:1.3 && sleep 35 && docker ps --filter name=hola --format '{{.Status}}'
```

```text
#8 [4/5] RUN pip install --no-cache-dir -r requirements.txt
#8 CACHED
Up 35 seconds (healthy)
```

El `HEALTHCHECK` usa Python porque la imagen Alpine de Python no trae `curl`.
{{% /details %}}

---

## Ejercicio 4.3 · La aplicación de socios en PHP

{{< practica num="4.3" tipo="Guiada" duracion="30 min" nivel="2" ra="IAW (UD02, UD03)" entorno="docker-lab · php:8.4-apache" entrega="no" >}}

1. Crea una imagen `socis:1.0` a partir de `php:8.4-apache` con la extensión `pdo_mysql` y un `public/index.php` que muestre `phpinfo()`.
2. Arráncala y comprueba en la página que aparece **pdo_mysql**.
3. Comprueba la versión de PHP desde la terminal sin abrir el navegador.

{{% details "Solución" %}}
```bash
mkdir -p socis/public && cd socis
echo '<?php phpinfo();' > public/index.php
cat > Dockerfile <<'EOF'
FROM php:8.4-apache
RUN docker-php-ext-install pdo_mysql
COPY public/ /var/www/html/
EOF
docker build -t socis:1.0 .
docker run -d --name socis -p 8090:80 socis:1.0
curl -s http://localhost:8090 | grep -o 'pdo_mysql' | head -1
docker exec socis php -v | head -1
docker exec socis php -m | grep -i pdo
```

Recuerda quitar `phpinfo()` antes de publicar nada: enseña demasiada información del servidor (lo viste en IAW).
{{% /details %}}

---

## Ejercicio 4.4 · A dieta

{{< practica num="4.4" tipo="Autónoma" duracion="40 min" nivel="2" ra="Despliegue, Mantenimiento" entorno="docker-lab" entrega="no" >}}

Este Dockerfile funciona, pero hace una imagen enorme y lenta de construir. Encuentra **cinco** problemas y corrígelos. Compara el tamaño antes y después.

```dockerfile
FROM python:3.13
COPY . /app
WORKDIR /app
RUN apt-get update
RUN apt-get install -y curl vim git
RUN pip install -r requirements.txt
CMD python app.py
```

{{% details "Solución" %}}
| Problema | Arreglo |
|---|---|
| Imagen base completa (más de 1 GB) | `python:3.13-slim` o `-alpine` |
| `COPY . /app` antes de instalar: cada cambio reinstala todo | Copiar primero `requirements.txt` |
| `apt-get update` en un `RUN` aparte | En el mismo `RUN` que el `install`, y borrar las listas |
| `vim` y `git` no hacen falta para ejecutar | Quitarlos |
| `CMD` en formato texto | Formato JSON |
| (extra) Se ejecuta como root | `USER nobody` |
| (extra) Sin `.dockerignore` | Añadirlo |

```dockerfile
FROM python:3.13-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app.py .
USER nobody
CMD ["python", "app.py"]
```

La diferencia suele ser de más de 1 GB a menos de 200 MB.
{{% /details %}}

---

## Reto 4.5 · Un binario en una imagen vacía

{{< practica num="4.5" tipo="Reto" duracion="45 min" nivel="3" ra="Despliegue (UD05)" entorno="docker-lab · golang" entrega="no" >}}

Reproduce el ejemplo de varias etapas de la teoría con Go y responde:

1. ¿Cuánto ocupa la imagen final? ¿Y la de la etapa de compilación?
2. ¿Puedes entrar con `docker exec -it ... sh`? ¿Por qué?
3. Si un atacante consiguiera ejecutar órdenes dentro de ese contenedor, ¿qué herramientas tendría a mano?
4. ¿Cómo depurarías un contenedor así si fallara? (Pista: `docker debug` o un contenedor auxiliar que comparta su red).

{{% details "Solución" %}}
1. La final, unos **12 MB**; la de compilación, **más de 250 MB**.
2. No: `scratch` no tiene shell (`exec: "sh": executable file not found`).
3. Ninguna: no hay shell, ni `wget`, ni gestor de paquetes. Es una de las razones para usar imágenes mínimas.
4. Con los registros (`docker logs`) y con otro contenedor que comparta su red: `docker run --rm -it --network container:NOMBRE alpine:3.22 sh` y desde ahí `wget -qO- http://localhost:8000`.
{{% /details %}}
