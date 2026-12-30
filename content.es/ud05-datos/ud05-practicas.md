---
title: "5 · Practica"
weight: 2
bookToc: true
---

# 5 · Practica

---

## Ejercicio 5.1 · Una base de datos que no pierde nada

{{< practica num="5.1" tipo="Guiada" duracion="30 min" nivel="1" ra="IAW (UD03), GBD" entorno="docker-lab · mariadb:11.8" entrega="no" >}}

1. Arranca MariaDB con un volumen llamado `bd-foguera` y crea la tabla `socis` con dos filas.
2. Borra el contenedor **y la imagen**.
3. Vuelve a crear el contenedor (se descargará la imagen otra vez) con el mismo volumen.
4. Comprueba que las dos filas siguen ahí.
5. Ahora repite el paso 1 **sin volumen**, borra el contenedor y crea otro: ¿qué pasa?

{{< ilustra id="ud05-p-volumen" alt="Un contenedor con un volumen se borra y se crea otro nuevo con el mismo volumen: los datos siguen ahí." pie="Lo que se borra es el contenedor; el volumen se queda." >}}

{{% details "Solución" %}}
```bash
docker run -d --name bd -e MARIADB_ROOT_PASSWORD=canvia-aco -v bd-foguera:/var/lib/mysql mariadb:11.8
sleep 15
docker exec bd mariadb -uroot -pcanvia-aco -e "CREATE DATABASE IF NOT EXISTS foguera;
  CREATE TABLE foguera.socis (nom VARCHAR(50)); INSERT INTO foguera.socis VALUES ('Maria'), ('Pere');"
docker rm -f bd && docker rmi mariadb:11.8
docker run -d --name bd -e MARIADB_ROOT_PASSWORD=canvia-aco -v bd-foguera:/var/lib/mysql mariadb:11.8
sleep 15
docker exec bd mariadb -uroot -pcanvia-aco -e "SELECT * FROM foguera.socis;"
```

Las filas siguen: estaban en el volumen, no en el contenedor ni en la imagen.

Sin `-v`, la imagen crea un **volumen anónimo** para `/var/lib/mysql`. El contenedor nuevo crea **otro** anónimo, vacío: la base de datos «desaparece» (el volumen viejo sigue en `docker volume ls`, con un nombre ilegible). Por eso siempre se pone nombre.
{{% /details %}}

---

## Ejercicio 5.2 · Editar la web en caliente

{{< practica num="5.2" tipo="Guiada" duracion="20 min" nivel="1" ra="IAW (UD01, UD06)" entorno="docker-lab · nginx" entrega="no" >}}

1. Monta la carpeta `web-foguera` de la práctica 4.1 en un nginx, en solo lectura, en el puerto 8088.
2. Cambia el `index.html` con tu editor y recarga el navegador.
3. Intenta crear un fichero dentro del contenedor en esa carpeta. ¿Qué pasa?
4. Monta además tu propio fichero de configuración de nginx (`default.conf`) que añada la cabecera `X-Foguera: si`.

{{% details "Solución" %}}
```bash
cat > default.conf <<'EOF'
server {
    listen 80;
    root /usr/share/nginx/html;
    add_header X-Foguera "si" always;
}
EOF
docker run -d --name foguera -p 8088:80 \
  -v "$PWD/web-foguera":/usr/share/nginx/html:ro \
  -v "$PWD/default.conf":/etc/nginx/conf.d/default.conf:ro \
  nginx:1.31-alpine
curl -sI http://localhost:8088 | grep -i x-foguera
docker exec foguera touch /usr/share/nginx/html/prova     # Read-only file system
```

Montar **un solo fichero** de configuración es muy habitual: lo guardas en Git con el proyecto y el contenedor lo lee al arrancar. Si lo cambias, `docker restart foguera`.
{{% /details %}}

---

## Ejercicio 5.3 · Copia y restauración

{{< practica num="5.3" tipo="Guiada" duracion="40 min" nivel="2" ra="Mantenimiento (UD04), SAD (UD02)" entorno="docker-lab" entrega="no" >}}

1. Para el contenedor `bd` del ejercicio 5.1.
2. Copia el volumen `bd-foguera` a `~/copies/` con un nombre que lleve la fecha.
3. Borra el contenedor **y el volumen** (simula un desastre).
4. Restaura la copia en un volumen nuevo `bd-foguera` y arranca MariaDB con él.
5. Comprueba que María y Pere han vuelto.

{{% details "Solución" %}}
```bash
docker stop bd
mkdir -p ~/copies
docker run --rm -v bd-foguera:/dades:ro -v ~/copies:/copia alpine:3.22 \
  tar czf /copia/bd-foguera-$(date +%F).tgz -C /dades .
docker rm bd && docker volume rm bd-foguera                     # desastre
docker volume create bd-foguera
docker run --rm -v bd-foguera:/dades -v ~/copies:/copia:ro alpine:3.22 \
  tar xzf /copia/bd-foguera-$(date +%F).tgz -C /dades
docker run -d --name bd -e MARIADB_ROOT_PASSWORD=canvia-aco -v bd-foguera:/var/lib/mysql mariadb:11.8
sleep 15
docker exec bd mariadb -uroot -pcanvia-aco -e "SELECT * FROM foguera.socis;"
```

Esta es la prueba que hay que hacer siempre: **una copia que no se ha restaurado nunca no es una copia**.
{{% /details %}}

---

## Ejercicio 5.4 · Copia lógica con mariadb-dump

{{< practica num="5.4" tipo="Autónoma" duracion="20 min" nivel="2" ra="GBD (tema 6), Mantenimiento (UD04)" entorno="docker-lab" entrega="no" >}}

Con la base de datos **en marcha**, saca un volcado SQL de `foguera` a un fichero de tu equipo y restáuralo en otra base de datos `foguera_proves`.

{{% details "Solución" %}}
```bash
docker exec bd mariadb-dump -uroot -pcanvia-aco --single-transaction foguera > foguera.sql
head -20 foguera.sql
docker exec bd mariadb -uroot -pcanvia-aco -e "CREATE DATABASE foguera_proves"
docker exec -i bd mariadb -uroot -pcanvia-aco foguera_proves < foguera.sql
docker exec bd mariadb -uroot -pcanvia-aco -e "SELECT * FROM foguera_proves.socis"
```

Fíjate en el `-i` del último `exec`: hace falta para que el contenido de `foguera.sql` llegue a la entrada del cliente dentro del contenedor. Sin `-t`, porque no es una terminal.
{{% /details %}}

---

## Reto 5.5 · ¿Dónde están mis datos?

{{< practica num="5.5" tipo="Reto" duracion="30 min" nivel="2" ra="Mantenimiento" entorno="docker-lab" entrega="no" >}}

Sin mirar cómo los creaste, y solo con `docker inspect` y `docker volume`:

1. Lista los montajes de cada contenedor en marcha (tipo, origen y destino).
2. Encuentra los volúmenes que **no usa ningún contenedor**.
3. Averigua cuánto ocupa cada volumen.

{{% details "Solución" %}}
```bash
for c in $(docker ps --format '{{.Names}}'); do
  echo "== $c"
  docker inspect "$c" --format '{{range .Mounts}}{{.Type}}  {{.Name}}{{.Source}}  →  {{.Destination}}{{"\n"}}{{end}}'
done
docker volume ls --filter dangling=true
docker system df -v | sed -n '/Local Volumes/,/Build cache/p'
```

`dangling=true` muestra los volúmenes sin contenedor. **No** los borres sin mirar qué hay: pueden ser los datos de un servicio que está parado.
{{% /details %}}
