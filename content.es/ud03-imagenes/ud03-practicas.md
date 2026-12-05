---
title: "3 · Practica"
weight: 2
bookToc: true
---

# 3 · Practica

---

## Ejercicio 3.1 · Elegir imágenes para la foguera

{{< practica num="3.1" tipo="Guiada" duracion="30 min" nivel="1" ra="IAW (UD04, UD07)" entorno="Docker Hub en el navegador" entrega="no" >}}

La web de la comisión necesitará WordPress, MariaDB y, más adelante, Nextcloud. Busca en Docker Hub y rellena:

| Necesidad | Imagen | ¿Oficial o verificada? | Etiqueta que usarías | Por qué esa etiqueta |
|---|---|---|---|---|
| WordPress con PHP 8.4 | | | | |
| MariaDB | | | | |
| Nextcloud | | | | |
| Un nginx pequeño | | | | |

{{% details "Solución orientativa" %}}
| Necesidad | Imagen | ¿Oficial? | Etiqueta | Por qué |
|---|---|---|---|---|
| WordPress con PHP 8.4 | `wordpress` | Oficial | `6-php8.4-apache` | Rama 6, PHP 8.4, con Apache incluido |
| MariaDB | `mariadb` | Oficial | `11.8` | Versión de soporte largo (LTS); recibe correcciones sin cambios grandes |
| Nextcloud | `nextcloud` | Oficial | `31-apache` | Versión mayor fijada: Nextcloud no permite saltarse versiones |
| Un nginx pequeño | `nginx` | Oficial | `1.31-alpine` | Rama fijada y variante pequeña |

Las versiones cambian con el tiempo: lo importante es el **criterio** (oficial, versión fijada, variante adecuada).
{{% /details %}}

---

## Ejercicio 3.2 · ¿Cuánto pesa cada variante?

{{< practica num="3.2" tipo="Guiada" duracion="20 min" nivel="1" ra="Despliegue" entorno="docker-lab" entrega="no" >}}

Descarga `debian:13`, `debian:13-slim`, `alpine:3.22` y `busybox`, y ordénalas por tamaño en una tabla. Después ejecuta `ls /bin | wc -l` en cada una para ver cuántos programas trae.

{{% details "Solución" %}}
```bash
for i in debian:13 debian:13-slim alpine:3.22 busybox; do docker pull -q "$i"; done
docker images --format 'table {{.Repository}}:{{.Tag}}\t{{.Size}}' | grep -E 'debian|alpine|busybox'
for i in debian:13 debian:13-slim alpine:3.22 busybox; do
  printf '%-16s %s programas\n' "$i" "$(docker run --rm "$i" sh -c 'ls /bin | wc -l')"
done
```

Debian ronda los 120 MB, la variante `slim` algo menos, Alpine unos 8 MB y BusyBox unos 4 MB. Cuantas menos cosas trae una imagen, menos ocupa y **menos fallos de seguridad puede tener**, pero también menos herramientas para depurar.
{{% /details %}}

---

## Ejercicio 3.3 · Detective de imágenes

{{< practica num="3.3" tipo="Autónoma" duracion="30 min" nivel="2" ra="Despliegue (UD02)" entorno="docker-lab" entrega="no" >}}

Sin arrancar ningún contenedor, averigua de las imágenes `mariadb:11.8` y `wordpress:6-php8.4-apache`:

1. Qué programa se ejecuta al arrancar.
2. En qué puerto escuchan.
3. Con qué usuario arrancan.
4. Cuántas capas tienen y cuál es la más pesada.
5. Qué **volúmenes** declaran (`.Config.Volumes`). ¿Qué crees que se guarda ahí?

{{% details "Solución" %}}
```bash
for i in mariadb:11.8 wordpress:6-php8.4-apache; do
  docker image inspect "$i" --format '{{.RepoTags}} · {{.Config.Entrypoint}} {{.Config.Cmd}} · {{.Config.ExposedPorts}} · usuario "{{.Config.User}}" · {{len .RootFS.Layers}} capas · volúmenes {{.Config.Volumes}}'
  docker history "$i" --format '{{.Size}}\t{{.CreatedBy}}' | sort -h | tail -1 | cut -c1-80
done
```

- MariaDB arranca `docker-entrypoint.sh mariadbd`, escucha en el **3306** y declara el volumen `/var/lib/mysql`: **ahí están los datos**.
- WordPress arranca `docker-entrypoint.sh apache2-foreground`, escucha en el **80** y declara `/var/www/html`: el código de WordPress, los temas, los plugins y las subidas.
- Las dos arrancan como root y después el propio programa cambia a un usuario sin privilegios.

Los volúmenes declarados son la pista de **qué hay que conservar**. Lo usarás en la unidad 5.
{{% /details %}}

---

## Ejercicio 3.4 · Limpieza con cabeza

{{< practica num="3.4" tipo="Guiada" duracion="15 min" nivel="1" ra="Mantenimiento (UD04)" entorno="docker-lab" entrega="no" >}}

1. Mira cuánto ocupa Docker en tu equipo.
2. Borra solo las imágenes de Debian y BusyBox del ejercicio 3.2.
3. Borra la caché de construcción.
4. Vuelve a mirar cuánto has recuperado.

{{% details "Solución" %}}
```bash
docker system df
docker rmi debian:13 debian:13-slim busybox
docker builder prune -f
docker system df
```

No se ha usado `prune -a` ni `--volumes`: se borra solo lo que sabes que sobra.
{{% /details %}}

---

## Reto 3.5 · La misma imagen, dos nombres

{{< practica num="3.5" tipo="Reto" duracion="20 min" nivel="2" ra="Despliegue" entorno="docker-lab" entrega="no" >}}

Pon a la imagen `nginx:1.31-alpine` un segundo nombre `foguera/web:proves` con `docker tag`. Comprueba que no ocupa el doble. Borra el nombre original: ¿sigue existiendo la imagen? ¿Cuándo se borra de verdad?

{{% details "Solución" %}}
```bash
docker tag nginx:1.31-alpine foguera/web:proves
docker images --format 'table {{.Repository}}:{{.Tag}}\t{{.ID}}\t{{.Size}}' | grep -E 'nginx|foguera'
docker rmi nginx:1.31-alpine        # «Untagged»: solo quita la etiqueta
docker images foguera/web           # la imagen sigue
docker rmi foguera/web:proves       # ahora sí «Deleted» (si nginx:alpine no apunta también a ella)
```

Una imagen se borra de verdad cuando no le queda **ninguna** etiqueta y ningún contenedor la usa.
{{% /details %}}
