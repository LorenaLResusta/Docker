---
title: "2 · Practica"
weight: 2
bookToc: true
---

# 2 · Practica

---

## Ejercicio 2.1 · La web de la foguera en nginx

{{< practica num="2.1" tipo="Guiada" duracion="30 min" nivel="1" ra="IAW (UD01), SAD" entorno="docker-lab · nginx:alpine" entrega="no" >}}

1. Arranca un nginx en segundo plano, llamado `foguera`, accesible en el puerto **8088** del equipo y que se reinicie solo si se cae.
2. Ábrelo en el navegador de tu equipo.
3. Cambia la página de inicio por una que diga «FogueraAlacant · Web en obras».
4. Mira en los registros la línea de tu visita.

**Comprobación**

- [ ] `curl -s http://localhost:8088` muestra tu mensaje.
- [ ] En `docker logs foguera` aparece la petición `GET /` con la IP de tu equipo.

{{% details "Solución" %}}
```bash
docker run -d --name foguera -p 8088:80 --restart unless-stopped nginx:alpine
docker exec foguera sh -c 'echo "<h1>FogueraAlacant · Web en obras</h1>" > /usr/share/nginx/html/index.html'
curl -s http://localhost:8088
docker logs --tail 3 foguera
```

```text
<h1>FogueraAlacant · Web en obras</h1>
192.168.56.1 - - [04/Dec/2026:21:30:12 +0000] "GET / HTTP/1.1" 200 39 "-" "Mozilla/5.0 ..."
```

Recuerda: el cambio de la página se perderá si borras el contenedor. En la unidad 5 aprenderás a hacerlo bien, con una carpeta montada.
{{% /details %}}

---

## Ejercicio 2.2 · El saludo configurable

{{< practica num="2.2" tipo="Guiada" duracion="20 min" nivel="1" ra="IAW, Despliegue" entorno="docker-lab · alpine" entrega="no" >}}

Con **una sola orden** y la imagen `alpine:3.22`, haz que un contenedor imprima:

```text
Bon dia, Laia! Falten 202 dies per a la cremà.
```

donde el nombre y los días vengan de dos variables de entorno, `NOM` y `DIES`. Después cambia los valores sin cambiar la orden de dentro.

{{% details "Solución" %}}
```bash
docker run --rm -e NOM=Laia -e DIES=202 alpine:3.22 \
  sh -c 'echo "Bon dia, $NOM! Falten $DIES dies per a la cremà."'
docker run --rm -e NOM=Pere -e DIES=15 alpine:3.22 \
  sh -c 'echo "Bon dia, $NOM! Falten $DIES dies per a la cremà."'
```

Las comillas **simples** son importantes: así es el `sh` de dentro del contenedor quien sustituye `$NOM`, y no tu terminal antes de llamar a Docker.
{{% /details %}}

---

## Ejercicio 2.3 · Una base de datos que no arranca

{{< practica num="2.3" tipo="Guiada" duracion="30 min" nivel="2" ra="IAW (UD03), GBD" entorno="docker-lab · mariadb:11.8" entrega="no" >}}

1. Ejecuta `docker run -d --name bd mariadb:11.8`. Espera unos segundos y mira su estado.
2. Averigua por qué no funciona **sin buscar en Internet**, solo con las órdenes de esta unidad.
3. Arréglalo y conéctate con el cliente de dentro: `docker exec -it bd mariadb -u root -p`.
4. Crea una base de datos `foguera` y comprueba que existe.

{{% details "Solución" %}}
```bash
docker run -d --name bd mariadb:11.8
docker ps -a --filter name=bd --format '{{.Status}}'     # Exited (1)
docker logs bd | tail -3
```

```text
[ERROR] [Entrypoint]: Database is uninitialized and password option is not specified
	You need to specify one of MARIADB_ROOT_PASSWORD, MARIADB_ROOT_PASSWORD_HASH, MARIADB_ALLOW_EMPTY_ROOT_PASSWORD and MARIADB_RANDOM_ROOT_PASSWORD
```

```bash
docker rm bd
docker run -d --name bd -e MARIADB_ROOT_PASSWORD=canvia-aco mariadb:11.8
docker exec -it bd mariadb -u root -p -e "CREATE DATABASE foguera; SHOW DATABASES;"
```

El registro dice exactamente qué falta. Es lo que pasa casi siempre: **lee los registros antes de nada**.
{{% /details %}}

---

## Ejercicio 2.4 · ¿Quién consume más?

{{< practica num="2.4" tipo="Autónoma" duracion="20 min" nivel="1" ra="Mantenimiento (UD01)" entorno="docker-lab" entrega="no" >}}

Con los contenedores `foguera` y `bd` en marcha:

1. Muestra en una tabla el nombre, la CPU y la memoria de cada uno.
2. Averigua la IP interna de cada uno con `docker inspect` y un `--format`.
3. Lista los procesos de `bd` vistos desde el equipo.

{{% details "Solución" %}}
```bash
docker stats --no-stream --format 'table {{.Name}}\t{{.CPUPerc}}\t{{.MemUsage}}'
for c in foguera bd; do
  docker inspect "$c" --format '{{.Name}} {{.NetworkSettings.Networks.bridge.IPAddress}}'
done
docker top bd
```

MariaDB usa bastante más memoria que nginx (decenas de MB frente a unos pocos), porque reserva memoria para su caché de datos.
{{% /details %}}

---

## Ejercicio 2.5 · Limpieza

{{< practica num="2.5" tipo="Guiada" duracion="10 min" nivel="1" ra="Todas" entorno="docker-lab" entrega="no" >}}

Deja el equipo sin contenedores, pero sin borrar las imágenes descargadas. Después comprueba que no queda ninguno, ni en marcha ni parado.

{{% details "Solución" %}}
```bash
docker rm -f foguera bd
docker container prune -f        # borra todos los contenedores parados
docker ps -a                      # vacío
docker images                     # las imágenes siguen ahí
```

> `docker rm -f $(docker ps -aq)` borra **todos** los contenedores de golpe. Útil en tu máquina de prácticas; peligrosa en un servidor con otros servicios.
{{% /details %}}

---

## Reto 2.6 · Tres webs, tres puertos

{{< practica num="2.6" tipo="Reto" duracion="30 min" nivel="2" ra="Despliegue" entorno="docker-lab" entrega="no" >}}

Con un bucle de la terminal (`for`), arranca tres contenedores nginx llamados `web1`, `web2` y `web3`, en los puertos 8081, 8082 y 8083, cada uno con una página que diga su propio nombre. Comprueba los tres con otro bucle y bórralos con un tercero.

{{% details "Solución" %}}
```bash
for i in 1 2 3; do
  docker run -d --name web$i -p 808$i:80 nginx:alpine
  docker exec web$i sh -c "echo 'Soc web$i' > /usr/share/nginx/html/index.html"
done
for i in 1 2 3; do curl -s http://localhost:808$i; done
for i in 1 2 3; do docker rm -f web$i; done
```

```text
Soc web1
Soc web2
Soc web3
```

Aquí las comillas del `exec` son **dobles** a propósito: queremos que tu terminal sustituya `$i` antes de enviar la orden.
{{% /details %}}
