---
title: "6 · Practica"
weight: 2
bookToc: true
---

# 6 · Practica

---

## Ejercicio 6.1 · WordPress y MariaDB a mano

{{< practica num="6.1" tipo="Guiada" duracion="40 min" nivel="2" ra="IAW (UD04)" entorno="docker-lab · wordpress · mariadb" entrega="no" >}}

Antes de usar Compose, móntalo a mano para entender qué hace por ti:

1. Crea una red `foguera-web` y un volumen `foguera-bd`.
2. Arranca MariaDB llamado `db` en esa red, con el volumen, una base de datos `wordpress` y un usuario `wp`. **Sin** publicar puertos.
3. Arranca WordPress (`wordpress:6-php8.4-apache`) en la misma red, publicado en el 8080, apuntando a `db`.
4. Completa el instalador en el navegador.

{{% details "Solución" %}}
```bash
docker network create foguera-web
docker volume create foguera-bd
docker run -d --name db --network foguera-web -v foguera-bd:/var/lib/mysql \
  -e MARIADB_DATABASE=wordpress -e MARIADB_USER=wp -e MARIADB_PASSWORD=canvia-aco \
  -e MARIADB_RANDOM_ROOT_PASSWORD=1 mariadb:11.8
docker run -d --name wp --network foguera-web -p 8080:80 \
  -e WORDPRESS_DB_HOST=db -e WORDPRESS_DB_NAME=wordpress \
  -e WORDPRESS_DB_USER=wp -e WORDPRESS_DB_PASSWORD=canvia-aco \
  wordpress:6-php8.4-apache
curl -s -o /dev/null -w '%{http_code} %{redirect_url}\n' http://localhost:8080
```

```text
302 http://localhost:8080/wp-admin/install.php
```

Cuenta las opciones que has escrito: red, volumen, siete variables, nombres, puerto… En la unidad 7 todo esto cabe en un fichero.
{{% /details %}}

---

## Ejercicio 6.2 · ¿Quién ve a quién?

{{< practica num="6.2" tipo="Guiada" duracion="20 min" nivel="1" ra="SAD (UD06), Despliegue (UD04)" entorno="docker-lab" entrega="no" >}}

Con lo del ejercicio 6.1 en marcha, comprueba desde un contenedor auxiliar:

1. En la red `foguera-web`: ¿resuelve `db`? ¿Llega al puerto 3306?
2. En la red por defecto: ¿resuelve `db`?
3. Desde tu equipo: ¿llega al 3306? ¿Y al 8080?

{{% details "Solución" %}}
```bash
docker run --rm --network foguera-web alpine:3.22 sh -c 'getent hosts db; nc -zv -w 2 db 3306'
docker run --rm alpine:3.22 sh -c 'getent hosts db || echo "no resuelve"'
nc -zv -w 2 localhost 3306      # falla: no está publicado
nc -zv -w 2 localhost 8080      # funciona
```

Solo la red del proyecto ve la base de datos. Desde fuera solo se llega a la web.
{{% /details %}}

---

## Ejercicio 6.3 · Separar la base de datos

{{< practica num="6.3" tipo="Autónoma" duracion="40 min" nivel="2" ra="SAD (UD06), IAW" entorno="docker-lab" entrega="no" >}}

Monta esta arquitectura con dos redes:

- `proxy` (nginx, publicado en el 8090) en la red `front`.
- `wp` (WordPress) en `front` **y** en `back`.
- `db` (MariaDB) solo en `back`.

El nginx debe reenviar las peticiones a `wp` (pista: un `default.conf` con `proxy_pass http://wp;` montado en solo lectura). Comprueba que `proxy` **no** puede resolver `db`.

{{% details "Solución" %}}
```bash
docker network create front && docker network create back
docker run -d --name db --network back -v foguera-bd2:/var/lib/mysql \
  -e MARIADB_DATABASE=wordpress -e MARIADB_USER=wp -e MARIADB_PASSWORD=canvia-aco \
  -e MARIADB_RANDOM_ROOT_PASSWORD=1 mariadb:11.8
docker run -d --name wp --network back \
  -e WORDPRESS_DB_HOST=db -e WORDPRESS_DB_NAME=wordpress \
  -e WORDPRESS_DB_USER=wp -e WORDPRESS_DB_PASSWORD=canvia-aco wordpress:6-php8.4-apache
docker network connect front wp
cat > proxy.conf <<'EOF'
server {
    listen 80;
    location / {
        proxy_pass http://wp;
        proxy_set_header Host $host:8090;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
EOF
docker run -d --name proxy --network front -p 8090:80 \
  -v "$PWD/proxy.conf":/etc/nginx/conf.d/default.conf:ro nginx:1.31-alpine
curl -s -o /dev/null -w '%{http_code}\n' http://localhost:8090
docker exec proxy sh -c 'getent hosts db || echo "db: no visible desde el proxy"'
```

Es la misma idea que el proxy inverso de IAW (Apache delante de WordPress) y que la DMZ de SAD.
{{% /details %}}

---

## Reto 6.4 · Contenedor sin red

{{< practica num="6.4" tipo="Reto" duracion="15 min" nivel="1" ra="Despliegue (UD05)" entorno="docker-lab" entrega="no" >}}

Arranca un contenedor con `--network none` y demuestra que no puede salir a Internet ni ver a nadie. ¿Para qué podría servir algo así?

{{% details "Solución" %}}
```bash
docker run --rm --network none alpine:3.22 sh -c 'ip addr | grep -E "^[0-9]|inet "; wget -qO- -T 3 http://example.com || echo "sin red"'
```

Solo tiene la interfaz `lo`. Sirve para procesar ficheros que no son de confianza (convertir un documento, analizar un fichero sospechoso) sin que el proceso pueda enviar nada fuera.
{{% /details %}}

### Limpieza de la unidad

```bash
docker rm -f db wp proxy
docker network rm foguera-web front back
docker volume rm foguera-bd foguera-bd2     # ⚠️ borra los datos de prueba
```
