---
title: "Chuleta de órdenes"
weight: 40
bookToc: true
---

# Chuleta de órdenes

Todas las órdenes del curso, agrupadas. Entre `< >` lo que tienes que cambiar.

## Contenedores

| Orden | Qué hace |
|---|---|
| `docker run <imagen>` | Crea y arranca un contenedor |
| `docker run -d --name <nombre> -p 8080:80 <imagen>` | En segundo plano, con nombre, publicando el puerto 80 del contenedor en el 8080 del equipo |
| `docker run --rm -it <imagen> sh` | Contenedor interactivo que se borra al salir |
| `docker run -e CLAVE=valor <imagen>` | Con una variable de entorno |
| `docker ps` / `docker ps -a` | Contenedores en marcha / todos |
| `docker logs -f <nombre>` | Ver los registros (y seguirlos) |
| `docker exec -it <nombre> sh` | Abrir una terminal dentro de un contenedor en marcha |
| `docker stop` / `start` / `restart <nombre>` | Parar / arrancar / reiniciar |
| `docker rm <nombre>` · `docker rm -f <nombre>` | Borrar (parado) · borrar aunque esté en marcha |
| `docker inspect <nombre>` | Toda la información en JSON |
| `docker stats` | Consumo de CPU y memoria en directo |
| `docker cp <origen> <destino>` | Copiar ficheros entre el equipo y un contenedor |

## Imágenes

| Orden | Qué hace |
|---|---|
| `docker pull <imagen>:<etiqueta>` | Descargar |
| `docker images` | Listar |
| `docker build -t <nombre>:<etiqueta> .` | Construir desde el `Dockerfile` de la carpeta |
| `docker history <imagen>` | Ver las capas |
| `docker tag <imagen> <usuario>/<imagen>:<etiqueta>` | Poner otro nombre |
| `docker push <usuario>/<imagen>:<etiqueta>` | Subir a un registro |
| `docker rmi <imagen>` | Borrar una imagen |

## Datos y redes

| Orden | Qué hace |
|---|---|
| `docker volume create` / `ls` / `rm <volumen>` | Gestionar volúmenes |
| `-v <volumen>:/ruta` | Montar un volumen |
| `-v "$PWD/carpeta":/ruta:ro` | Montar una carpeta del equipo (solo lectura) |
| `docker network create <red>` | Crear una red con DNS interno |
| `--network <red>` | Conectar un contenedor a una red |

## Docker Compose

| Orden | Qué hace |
|---|---|
| `docker compose up -d` | Crear y arrancar todo lo del `compose.yaml` |
| `docker compose ps` | Estado de los servicios |
| `docker compose logs -f <servicio>` | Registros |
| `docker compose exec <servicio> sh` | Terminal dentro de un servicio |
| `docker compose down` | Parar y borrar contenedores y redes (los volúmenes se quedan) |
| `docker compose down -v` | Igual, **borrando también los volúmenes** |
| `docker compose pull && docker compose up -d` | Actualizar las imágenes |
| `docker compose config` | Ver el fichero final, con las variables sustituidas |

## Limpieza

| Orden | Qué borra |
|---|---|
| `docker container prune` | Contenedores parados |
| `docker image prune` | Imágenes sin nombre |
| `docker system df` | No borra: dice cuánto ocupa cada cosa |
| `docker system prune` | Contenedores parados, redes sin usar e imágenes sin nombre |
| `docker system prune -a --volumes` | **Todo** lo que no esté en uso, volúmenes incluidos ⚠️ |
