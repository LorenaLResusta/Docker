---
title: "1 · Practica"
weight: 2
bookToc: true
---

# 1 · Practica

Haz los ejercicios en orden. Antes de abrir la solución, compruébalo tú con la lista.

---

## Ejercicio 1.1 · Comprueba tu instalación

{{< practica num="1.1" tipo="Guiada" duracion="20 min" nivel="1" ra="Todas las asignaturas con Docker" entorno="docker-lab · Docker Engine" entrega="no" >}}

1. Muestra la versión del cliente y del servidor de Docker y la de Docker Compose.
2. Comprueba que el servicio arranca solo al encender la máquina.
3. Ejecuta `hello-world` dos veces. ¿Qué cambia la segunda vez?
4. Ejecuta `docker info` y localiza: número de contenedores, número de imágenes y la carpeta donde Docker guarda sus datos.

**Comprobación**

- [ ] Sabes qué versión de Docker tienes.
- [ ] Sabes explicar por qué la segunda ejecución de `hello-world` no descarga nada.

{{% details "Solución" %}}
```bash
docker version --format 'Cliente {{.Client.Version}} · Servidor {{.Server.Version}}'
docker compose version
systemctl is-enabled docker        # enabled
docker run --rm hello-world        # la segunda vez no aparece «Pulling…»
docker info | grep -E 'Containers:|Images:|Docker Root Dir'
```

```text
 Containers: 0
 Images: 1
 Docker Root Dir: /var/lib/docker
```

La segunda vez la imagen ya está en `/var/lib/docker`, así que Docker no la descarga: solo crea un contenedor nuevo a partir de ella.
{{% /details %}}

---

## Ejercicio 1.2 · Un contenedor por dentro

{{< practica num="1.2" tipo="Guiada" duracion="30 min" nivel="1" ra="Despliegue (UD01)" entorno="docker-lab · alpine" entrega="no" >}}

Abre una terminal **dentro** de un contenedor Alpine y explóralo:

```bash
docker run --rm -it alpine:3.22 sh
```

Dentro, averigua:

1. Qué sistema operativo dice ser (`/etc/os-release`).
2. Qué procesos ve (`ps`).
3. Qué nombre de equipo tiene (`hostname`) y qué IP (`ip addr`).
4. Cuánto ocupa todo su sistema de ficheros (`du -sh / 2>/dev/null`).
5. Crea un fichero `/tmp/hola.txt`, sal con `exit` y vuelve a entrar con la misma orden. ¿Sigue el fichero?

{{% details "Solución" %}}
- Dice ser **Alpine Linux**, aunque el equipo sea Debian: los ficheros son los de la imagen.
- Solo ve `sh` (PID 1) y el propio `ps`: tiene su propio espacio de procesos.
- Tiene un nombre aleatorio (el identificador del contenedor) y una IP del tipo `172.17.0.x`.
- Todo el sistema ocupa unos **8 MB**: no hay núcleo ni servicios, solo lo mínimo.
- El fichero **no está**: con `--rm` el primer contenedor se borró al salir y el segundo es un contenedor nuevo, creado desde la imagen original.
{{% /details %}}

---

## Ejercicio 1.3 · ¿Contenedor o máquina virtual?

{{< practica num="1.3" tipo="Autónoma" duracion="40 min" nivel="2" ra="Despliegue (UD01)" entorno="docker-lab · VirtualBox" entrega="no" >}}

Mide y compara, en una tabla:

| | Máquina virtual Debian | Contenedor `debian:13` |
|---|---|---|
| Tiempo hasta tener una terminal | | |
| Espacio en disco | | |
| Memoria usada en reposo | | |
| Núcleo que ve (`uname -r`) | | |

Pistas: `time docker run --rm debian:13 true`, `docker images debian`, `docker stats`, `uname -r` dentro y fuera.

{{% details "Solución orientativa" %}}
| | Máquina virtual Debian | Contenedor `debian:13` |
|---|---|---|
| Tiempo hasta tener una terminal | 20 – 40 s | Menos de 1 s (la primera vez, más la descarga) |
| Espacio en disco | 2 – 4 GB | Unos 120 MB |
| Memoria usada en reposo | 200 – 400 MB | Menos de 1 MB (solo el proceso) |
| Núcleo (`uname -r`) | El suyo propio | **El mismo que el equipo** |

La última fila es la clave: el contenedor no tiene núcleo propio.
{{% /details %}}

---

## Reto 1.4 · Explícaselo a alguien

{{< practica num="1.4" tipo="Reto" duracion="20 min" nivel="1" ra="Todas" entorno="—" entrega="no" >}}

Escribe en cinco frases, para alguien de la junta de la foguera que no sabe informática, qué es Docker y por qué la web de la comisión se instalará con él. Usa una comparación propia (no la de los contenedores del puerto).

{{% details "Un ejemplo" %}}
«Docker es como un táper con la comida ya hecha. En lugar de cocinar la receta en cada casa, con ingredientes distintos y cocinas distintas, se prepara una vez, se cierra en el táper y en cualquier casa solo hay que calentarlo. La web de la foguera irá en "tápers": uno para la web y otro para la base de datos. Si mañana cambiamos de servidor, nos llevamos los tápers y funciona igual. Y si uno se estropea, se tira y se calienta otro igual en segundos.»
{{% /details %}}
