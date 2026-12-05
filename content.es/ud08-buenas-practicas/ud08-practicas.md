---
title: "8 · Practica"
weight: 2
bookToc: true
---

# 8 · Practica

---

## Ejercicio 8.1 · Endurecer la web de la foguera

{{< practica num="8.1" tipo="Guiada" duracion="40 min" nivel="2" ra="Despliegue (UD05), SAD (UD04)" entorno="docker-lab · nginx" entrega="no" >}}

Toma la imagen `foguera-web:1.0` de la práctica 4.1 y arráncala con Compose con: solo lectura, sin capacidades, `no-new-privileges`, límite de 64 MB y 0,5 CPU. Ve abriendo **solo** lo que pida nginx según los errores de los registros.

{{% details "Solución" %}}
```yaml
services:
  web:
    image: foguera-web:1.0
    ports:
      - "8088:8080"
    read_only: true
    tmpfs:
      - /var/cache/nginx
      - /var/run
      - /tmp
    cap_drop: [ALL]
    security_opt:
      - no-new-privileges:true
    deploy:
      resources:
        limits:
          memory: 64M
          cpus: "0.5"
    restart: unless-stopped
```

Con `cap_drop: [ALL]`, nginx no puede abrir el puerto 80 (los puertos por debajo de 1024 requieren una capacidad) ni cambiar de usuario. Dos soluciones: usar la imagen `nginxinc/nginx-unprivileged` (escucha en el 8080 y no es root), o devolver solo las capacidades necesarias con `cap_add: [CHOWN, SETUID, SETGID, NET_BIND_SERVICE]`. Por eso el ejemplo publica el `8080` del contenedor: cambia la base de tu `Dockerfile` a `nginxinc/nginx-unprivileged:1.31-alpine`.
{{% /details %}}

---

## Ejercicio 8.2 · Contraseñas como secretos

{{< practica num="8.2" tipo="Guiada" duracion="30 min" nivel="2" ra="IAW, Despliegue (UD05)" entorno="docker-lab · mariadb · wordpress" entrega="no" >}}

Cambia el proyecto de WordPress de la unidad 7 para que las contraseñas vayan en **secretos** en lugar de variables. Comprueba con `docker inspect` que ya no aparecen.

{{% details "Solución" %}}
```bash
mkdir -p secrets && openssl rand -base64 24 > secrets/bd_password.txt && chmod 600 secrets/bd_password.txt
echo "secrets/" >> .gitignore
```

```yaml
services:
  db:
    image: mariadb:11.8
    environment:
      MARIADB_DATABASE: wordpress
      MARIADB_USER: wp
      MARIADB_PASSWORD_FILE: /run/secrets/bd_password
      MARIADB_RANDOM_ROOT_PASSWORD: "1"
    secrets: [bd_password]
    volumes: [dades:/var/lib/mysql]
  web:
    image: wordpress:6-php8.4-apache
    environment:
      WORDPRESS_DB_HOST: db
      WORDPRESS_DB_NAME: wordpress
      WORDPRESS_DB_USER: wp
      WORDPRESS_DB_PASSWORD_FILE: /run/secrets/bd_password
    secrets: [bd_password]
    ports: ["8080:80"]
secrets:
  bd_password:
    file: ./secrets/bd_password.txt
volumes:
  dades:
```

```bash
docker compose up -d
docker inspect $(docker compose ps -q web) --format '{{range .Config.Env}}{{println .}}{{end}}' | grep -i pass
```

Si el volumen `dades` ya existía con otra contraseña, la base de datos no la aceptará: las variables de MariaDB solo se aplican al crear la base de datos. En pruebas, `docker compose down -v` y vuelve a empezar.
{{% /details %}}

---

## Ejercicio 8.3 · Provoca y diagnostica

{{< practica num="8.3" tipo="Guiada" duracion="30 min" nivel="2" ra="Mantenimiento (UD03)" entorno="docker-lab" entrega="no" >}}

Provoca estos tres fallos y diagnostícalos siguiendo la tabla de la sección 8 de la teoría. Anota el código de salida y la línea del registro que lo explica:

1. `docker run --name f1 --memory 32m python:3.13-alpine python -c "x = bytearray(100*1024*1024)"`
2. `docker run --name f2 alpine:3.22 /bin/noexiste`
3. `docker run --name f3 -e MARIADB_USER=wp mariadb:11.8`

{{% details "Solución" %}}
```bash
for c in f1 f2 f3; do
  docker inspect "$c" --format '{{.Name}} → salida {{.State.ExitCode}} · OOMKilled {{.State.OOMKilled}}'
  docker logs --tail 2 "$c" 2>&1
done
docker rm f1 f2 f3
```

| Contenedor | Salida | Diagnóstico |
|---|---|---|
| `f1` | 137 · `OOMKilled true` | Superó los 32 MB |
| `f2` | 127 | `exec: "/bin/noexiste": no such file or directory`: el programa no existe |
| `f3` | 1 | El registro de MariaDB pide la contraseña de root |
{{% /details %}}

---

## Ejercicio 8.4 · Análisis de vulnerabilidades

{{< practica num="8.4" tipo="Autónoma" duracion="30 min" nivel="2" ra="SAD, Despliegue (UD05)" entorno="docker-lab · trivy" entrega="no" >}}

Analiza con Trivy (o Docker Scout) estas imágenes y compara el número de vulnerabilidades HIGH y CRITICAL: `python:3.13`, `python:3.13-slim`, `python:3.13-alpine` y tu `hola-go:1.0`. ¿Qué conclusión sacas?

{{% details "Solución orientativa" %}}
```bash
for i in python:3.13 python:3.13-slim python:3.13-alpine hola-go:1.0; do
  echo "== $i"
  docker run --rm -v /var/run/docker.sock:/var/run/docker.sock aquasec/trivy:latest \
    image --quiet --severity HIGH,CRITICAL "$i" | grep -E '^Total'
done
```

Las cifras cambian cada semana, pero la tendencia es siempre la misma: la imagen completa acumula muchas más vulnerabilidades que la `slim`, la `alpine` menos aún y la imagen `scratch` con un binario, prácticamente ninguna. **Menos cosas dentro, menos que corregir.**

> Aquí se monta el socket de Docker en Trivy para que pueda leer tus imágenes locales. Es un uso aceptable porque Trivy es una herramienta de confianza que ejecutas tú y se borra al terminar (`--rm`). Es exactamente el tipo de excepción que hay que saber justificar.
{{% /details %}}

---

## Reto 8.5 · Auditoría de un `compose.yaml`

{{< practica num="8.5" tipo="Reto" duracion="30 min" nivel="3" ra="Todas" entorno="—" entrega="no" >}}

Revisa el `compose.yaml` de Nextcloud del proyecto de IAW ([descárgalo](https://lorenalresusta.github.io/IAW/guia/proyecto-foguera/)) con la lista de comprobación de la sección 9 de la teoría. ¿Qué cumple? ¿Qué mejorarías?

{{% details "Pistas" %}}
- Versiones fijadas (`mariadb:11.8`, `nextcloud:31-apache`), pero `collabora/code:latest` no.
- Contraseñas en `.env` con `${VAR:?}`: bien; se podrían pasar a secretos (`MYSQL_PASSWORD_FILE`, `NEXTCLOUD_ADMIN_PASSWORD_FILE`).
- Puertos publicados en `127.0.0.1`: bien.
- Sin límites de memoria (Collabora puede consumir mucho).
- Sin `healthcheck` en la base de datos ni `condition: service_healthy`.
- Collabora necesita `cap_add: [MKNOD]`: es una excepción documentada, no un descuido.
{{% /details %}}
