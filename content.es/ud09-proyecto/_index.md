---
title: "9 · Proyecto final"
weight: 90
bookToc: true
---

# 9 · Proyecto final: la foguera en contenedores

Es el momento de juntarlo todo. Vas a dejar la aplicación de socios de la foguera (PHP + MariaDB) lista para que cualquiera la arranque con una orden, de forma segura y con copias de seguridad. Es, en pequeño, lo que harás en IAW y en los cursos de especialización.

**Tiempo orientativo:** 6 horas. **Lo que necesitas:** las unidades 1 a 8.

## Lo que tienes que construir

```mermaid
flowchart LR
    U((Navegador)) -- "https :8443" --> P["proxy<br/>nginx con TLS"]
    subgraph front ["red front"]
      P --> W["web<br/>tu imagen PHP 8.4"]
    end
    subgraph back ["red back"]
      W2["web"] --> D[("db<br/>MariaDB 11.8")]
      AD["adminer<br/>(perfil herramientas)"] --> D
    end
    W -. mismo servicio .- W2
    D --- V[("volumen<br/>dades")]
    B["copia.sh<br/>(cron)"] -. mariadb-dump .-> D
```

| Pieza | Requisitos |
|---|---|
| **web** | Imagen propia (`Dockerfile`) basada en `php:8.4-apache` con `pdo_mysql`; aplicación con el contador de visitas de la unidad 7 y una página que liste socios de una tabla `socis`; usuario sin privilegios si es posible; `healthcheck` |
| **db** | `mariadb:11.8`, volumen con nombre, contraseñas como **secretos**, sin puertos publicados, solo en la red `back`, `healthcheck` |
| **proxy** | nginx con HTTPS (certificado de `mkcert` o autofirmado) en el 8443, que reenvía a `web`; cabeceras de seguridad; solo lectura |
| **adminer** | Solo con el perfil `herramientas`, publicado en `127.0.0.1` |
| **Redes** | `front` (proxy y web) y `back` (web, db y adminer) |
| **Límites** | Memoria y CPU en todos los servicios |
| **Copias** | Script `copia.sh` que hace un `mariadb-dump` con fecha y borra las de más de 7 días, programado con `cron`; restauración probada |
| **Repositorio** | `compose.yaml`, `Dockerfile`, `.dockerignore`, `.gitignore`, `.env.ejemplo`, carpeta `secrets/` fuera de Git, `README.md` |

## Pasos sugeridos

{{% steps %}}

1. **Empieza por lo que ya funciona**: copia el proyecto `socis` de la unidad 7 a una carpeta nueva y crea el repositorio Git.
2. **Datos**: añade la tabla `socis` (puedes cargar el `esquema.sql` del [proyecto de IAW](https://lorenalresusta.github.io/IAW/guia/proyecto-foguera/) montándolo en `/docker-entrypoint-initdb.d/` del servicio `db`) y una página `socis.php` que la liste.
3. **Redes**: separa `front` y `back` y comprueba que el proxy no ve la base de datos.
4. **Proxy con HTTPS**: genera el certificado, escribe el `default.conf` de nginx y móntalo en solo lectura.
5. **Secretos y endurecimiento**: pasa las contraseñas a secretos; añade `read_only`, `cap_drop`, `no-new-privileges` y límites donde se pueda, abriendo solo lo necesario.
6. **Copias**: escribe `copia.sh`, programa el `cron` y **restaura** una copia en una base de datos de prueba.
7. **Documenta**: `README.md` con arranque en tres órdenes, arquitectura (puedes copiar el diagrama), dónde están los datos, cómo se hace y se restaura una copia.
8. **Prueba de fuego**: clona tu repositorio en otra carpeta (o en otra máquina) y arráncalo siguiendo solo el `README.md`.

{{% /steps %}}

## Ayudas

{{% details "Cargar datos iniciales en MariaDB" %}}
La imagen oficial ejecuta los `.sql` de `/docker-entrypoint-initdb.d/` **solo la primera vez**, cuando el volumen está vacío:

```yaml
  db:
    volumes:
      - dades:/var/lib/mysql
      - ./sql/esquema.sql:/docker-entrypoint-initdb.d/01-esquema.sql:ro
```

Si cambias el `.sql` y no ves los cambios, es porque el volumen ya existía.
{{% /details %}}

{{% details "Configuración de nginx con HTTPS" %}}
```nginx
server {
    listen 8443 ssl;
    ssl_certificate     /etc/nginx/certs/foguera.pem;
    ssl_certificate_key /etc/nginx/certs/foguera-key.pem;
    add_header Strict-Transport-Security "max-age=31536000" always;
    add_header X-Content-Type-Options "nosniff" always;

    location / {
        proxy_pass http://web;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-Proto https;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

Con la imagen `nginxinc/nginx-unprivileged` se puede escuchar en el 8443 sin ser root. Monta `default.conf` y la carpeta `certs/` en solo lectura.
{{% /details %}}

{{% details "Script de copia" %}}
```bash
#!/usr/bin/env bash
set -euo pipefail
cd "$(dirname "$0")"
DESTI=./copies; mkdir -p "$DESTI"
docker compose exec -T db sh -c \
  'mariadb-dump -u foguera -p"$(cat /run/secrets/bd_password)" --single-transaction foguera' \
  | gzip > "$DESTI/foguera-$(date +%F_%H%M).sql.gz"
find "$DESTI" -name 'foguera-*.sql.gz' -mtime +7 -delete
```

`cron`: `15 3 * * * /home/USUARIO/foguera-docker/copia.sh >> /home/USUARIO/foguera-docker/copies/copia.log 2>&1`
{{% /details %}}

## Lista de comprobación

- [ ] `git clone` + `cp .env.ejemplo .env` + crear secretos + `docker compose up -d --build` y funciona.
- [ ] `https://docker-lab:8443` muestra el contador y la lista de socios.
- [ ] `docker compose ps`: todo `healthy`.
- [ ] Desde el contenedor `proxy` no se resuelve `db`.
- [ ] `docker inspect` no muestra ninguna contraseña.
- [ ] El puerto de MariaDB no está publicado; Adminer solo en `127.0.0.1` y con el perfil.
- [ ] `docker compose down && docker compose up -d` y los datos siguen.
- [ ] Hay al menos una copia en `copies/` y has restaurado una.
- [ ] `git status` no muestra `.env` ni `secrets/`.

## Y después

- En **IAW** montarás WordPress y Nextcloud con Compose detrás de Apache: ya sabes todo lo necesario.
- En **Despliegue de contenedores** empieza con Podman, redes avanzadas y registros privados, y después pasa a Kubernetes. Si quieres ir con ventaja: [Kubernetes desde cero](https://lorenalresusta.github.io/Kubernetes/), que parte justo de este proyecto.
- En **Mantenimiento de contenedores**, la monitorización, los registros centralizados y las copias de este proyecto se hacen a escala de un clúster.
