---
title: "7 · Practica"
weight: 2
bookToc: true
---

# 7 · Practica

---

## Ejercicio 7.1 · De `docker run` a Compose

{{< practica num="7.1" tipo="Guiada" duracion="30 min" nivel="1" ra="IAW (UD04)" entorno="docker-lab · Compose" entrega="no" >}}

Convierte las órdenes del ejercicio 6.1 (WordPress + MariaDB a mano) en un `compose.yaml` con las contraseñas en `.env`. Levántalo, instala WordPress, haz `down` y `up` y comprueba que tu sitio sigue instalado.

{{% details "Solución" %}}
Es el fichero de la sección 2 de la teoría, cambiando las contraseñas por `${DB_PASSWORD}` y creando:

```bash
printf 'DB_PASSWORD=%s\n' "$(openssl rand -base64 18)" > .env
echo .env > .gitignore
docker compose config --quiet && docker compose up -d
docker compose down && docker compose up -d
```

El sitio sigue instalado porque la base de datos está en el volumen `dades`. Fíjate en que **los ficheros** de WordPress (plugins, imágenes subidas) no tienen volumen en este ejemplo: se perderían. Añade otro volumen `web:/var/www/html` al servicio `web` para conservarlos, como en el `compose.yaml` del proyecto de IAW.
{{% /details %}}

---

## Ejercicio 7.2 · El contador de visitas

{{< practica num="7.2" tipo="Guiada" duracion="40 min" nivel="2" ra="IAW (UD02, UD03)" entorno="docker-lab · php · mariadb" entrega="no" >}}

Monta el proyecto `socis` de la sección 7 de la teoría y:

1. Comprueba el contador con `curl`.
2. Entra en la base de datos con `docker compose exec` y consulta la tabla `visites`.
3. Haz `down` y `up`: ¿por qué número va?
4. Cambia el mensaje de `index.php` a valenciano y haz que se vea.

{{% details "Solución" %}}
```bash
docker compose up -d --build
curl -s http://localhost:8080
docker compose exec db sh -c 'mariadb -ufoguera -p"$MARIADB_PASSWORD" foguera -e "SELECT * FROM visites"'
docker compose down && docker compose up -d && sleep 10 && curl -s http://localhost:8080
sed -i 's/Visita número/Visita número (en valencià: visita)/' public/index.php
docker compose up -d --build
```

En el `exec` se usa `$MARIADB_PASSWORD` **del contenedor** (por eso va entre comillas simples): así la contraseña no se escribe en tu terminal ni queda en el historial.
{{% /details %}}

---

## Ejercicio 7.3 · Adminer solo cuando lo pidas

{{< practica num="7.3" tipo="Autónoma" duracion="20 min" nivel="2" ra="IAW (UD01), GBD" entorno="docker-lab · adminer" entrega="no" >}}

Añade al proyecto `socis` un servicio `adminer` (imagen `adminer`) que:

- Solo arranque si se pide, con un perfil `herramientas`.
- Esté publicado en el puerto 8081 **solo** para el propio equipo.

Entra con un túnel SSH desde tu equipo (`ssh -L 8081:127.0.0.1:8081 docker-lab`) y consulta la tabla `visites`.

{{% details "Solución" %}}
```yaml
  adminer:
    image: adminer:5
    profiles: ["herramientas"]
    ports:
      - "127.0.0.1:8081:8080"
    depends_on: [db]
```

```bash
docker compose up -d                              # adminer no arranca
docker compose --profile herramientas up -d       # ahora sí
docker compose --profile herramientas ps
```

En Adminer: servidor `db`, usuario `foguera`, la contraseña del `.env`, base de datos `foguera`. Cuando termines, `docker compose --profile herramientas stop adminer`.
{{% /details %}}

---

## Ejercicio 7.4 · Encuentra los errores

{{< practica num="7.4" tipo="Autónoma" duracion="30 min" nivel="2" ra="Despliegue (práctica 2.9)" entorno="docker-lab" entrega="no" >}}

Este fichero tiene **seis** errores. Encuéntralos con `docker compose config`, los registros y lo aprendido.

```yaml
services:
  web:
    image: wordpress:latest
    ports:
      - 8080:80
    environment:
      WORDPRESS_DB_HOST: localhost
      WORDPRESS_DB_PASSWORD: secreto123
    depends_on:
      - bd
  db:
   image: mariadb:11.8
   environment:
     MARIADB_ROOT_PASSWORD: secreto123
   ports:
     - "3306:3306"
```

{{% details "Solución" %}}
| Error | Corrección |
|---|---|
| `depends_on: bd` cuando el servicio se llama `db` | `depends_on: [db]` (mejor con `condition: service_healthy`) |
| `WORDPRESS_DB_HOST: localhost`: dentro del contenedor web, `localhost` es él mismo | `WORDPRESS_DB_HOST: db` |
| `wordpress:latest` | Versión fijada: `wordpress:6-php8.4-apache` |
| Contraseña escrita en el fichero | `${DB_PASSWORD}` y `.env` |
| MariaDB publicado en el 3306 a toda la red | Quitar `ports` de `db` |
| Sin volumen para `/var/lib/mysql` | `volumes: - dades:/var/lib/mysql` y la sección `volumes:` |
| (extra) Usa la cuenta root y no crea base de datos ni usuario | `MARIADB_DATABASE`, `MARIADB_USER`, `MARIADB_PASSWORD` |
| (extra) `8080:80` sin comillas | `"8080:80"` |
{{% /details %}}

---

## Ejercicio 7.5 · Actualizar sin perder datos

{{< practica num="7.5" tipo="Guiada" duracion="20 min" nivel="2" ra="Mantenimiento (UD04)" entorno="docker-lab" entrega="no" >}}

En el proyecto de WordPress, simula una actualización de MariaDB: haz una copia lógica, cambia la etiqueta de la imagen a una versión de corrección distinta (por ejemplo `11.8.3` → `11.8`), descarga y recrea **solo** ese servicio. Comprueba que el sitio sigue.

{{% details "Solución" %}}
```bash
docker compose exec db sh -c 'mariadb-dump -u root -p"$MARIADB_ROOT_PASSWORD" --all-databases' > copia-antes.sql   # o con el usuario wp
sed -i 's/mariadb:11.8.3/mariadb:11.8/' compose.yaml
docker compose pull db
docker compose up -d db
docker compose ps
```

Compose detecta que cambió la imagen de `db` y **recrea solo ese contenedor**, con el mismo volumen. Si fuera un salto de versión mayor, se leerían antes las notas de la versión.
{{% /details %}}

---

## Reto 7.6 · Tu propio proyecto en un repositorio

{{< practica num="7.6" tipo="Reto" duracion="45 min" nivel="2" ra="Todas" entorno="docker-lab · Git" entrega="no" >}}

Organiza el proyecto `socis` como lo entregarías en una asignatura: repositorio Git con `compose.yaml`, `Dockerfile`, `public/`, `.env.ejemplo`, `.gitignore`, `.dockerignore` y un `README.md` que diga cómo arrancarlo en tres órdenes. Clónalo en otra carpeta y comprueba que, siguiendo solo el `README.md`, funciona.

{{% details "Pistas" %}}
- El `README.md` debería caber en: requisitos (Docker y Compose), `cp .env.ejemplo .env` y editar, `docker compose up -d --build`, URL.
- Comprueba con `git status` que `.env` no aparece.
- La prueba de clonarlo en otra carpeta es la misma que hará quien corrija.
{{% /details %}}
