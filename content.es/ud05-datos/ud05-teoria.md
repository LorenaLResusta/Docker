---
title: "5 · Aprende"
weight: 1
bookToc: true
---

# 5 · Datos persistentes

## Lo que vas a aprender

- Por qué **se pierde** lo que guardas dentro de un contenedor.
- Usar **volúmenes** para que los datos sobrevivan.
- Usar **montajes de carpetas** para trabajar con tus ficheros desde el editor.
- Cuándo usar cada uno, y `tmpfs` para lo que no debe guardarse.
- Hacer una **copia de seguridad** de un volumen y restaurarla.

---

## 1. El problema

Recuerda las capas de la unidad 3: la imagen es de solo lectura y cada contenedor añade encima una capa de escritura **que se borra con él**.

```mermaid
flowchart BT
    I["Capas de la imagen<br/>(solo lectura)"] --> W["Capa del contenedor<br/>(escritura) ✗ se borra con docker rm"]
    V[("Volumen<br/>✓ fuera del contenedor")] -. montado en /var/lib/mysql .-> W
```

Si una base de datos guarda sus ficheros en la capa del contenedor, **al actualizar la imagen o recrear el contenedor se pierde toda la base de datos**. Por eso la regla de oro es:

> [!IMPORTANT]
> **Los contenedores son de usar y tirar; los datos, no.** Todo lo que tenga que sobrevivir (bases de datos, ficheros subidos, configuración que cambie) va **fuera** del contenedor: en un volumen o en una carpeta montada.

---

## 2. Tres formas de guardar datos

| Tipo | Sintaxis | Dónde están los datos | Para qué |
|---|---|---|---|
| **Volumen** | `-v datos:/ruta` | En una zona que gestiona Docker (`/var/lib/docker/volumes/`) | **Bases de datos** y datos de aplicaciones. Lo recomendado |
| **Montaje de carpeta** (*bind mount*) | `-v /ruta/del/equipo:/ruta` | En la carpeta que tú elijas | **Desarrollo** (editar código y verlo al momento) y ficheros de configuración |
| **tmpfs** | `--tmpfs /ruta` | En memoria RAM; desaparece al parar | Ficheros temporales o que no deben tocar el disco |

{{< ilustra id="ud05-tres-formas" alt="Un contenedor puede guardar datos en tres sitios: un volumen, en una zona que gestiona Docker; una carpeta de tu equipo; o tmpfs, en la memoria, que desaparece al parar." pie="Lo que cambia es dónde quedan los datos cuando el contenedor se va." >}}

Una comparación: el **volumen** es un trastero que te alquila la comunidad (lo gestionan ellos, tú solo sabes su número); la **carpeta montada** es tu propio armario que llevas a la casa; **tmpfs** es la mesa de la cocina: útil mientras cocinas, pero se recoge al terminar.

---

## 3. Volúmenes

```bash
docker volume create dades
docker run --rm -v dades:/dades alpine:3.22 sh -c 'echo "guardat $(date +%F)" > /dades/nota.txt'
docker run --rm -v dades:/dades alpine:3.22 cat /dades/nota.txt
docker volume ls
docker volume inspect dades --format '{{.Mountpoint}}'
```

```text
guardat 2026-12-04
DRIVER    VOLUME NAME
local     dades
/var/lib/docker/volumes/dades/_data
```

Dos contenedores distintos, uno detrás de otro, han visto el mismo fichero: el dato vive en el **volumen**, no en el contenedor.

> [!TIP]
> **Pruébalo con una base de datos de verdad.** Crea una tabla, borra el contenedor y crea otro con el mismo volumen:

```bash
docker run -d --name bd -e MARIADB_ROOT_PASSWORD=canvia-aco -v bd-foguera:/var/lib/mysql mariadb:11.8
sleep 15
docker exec bd mariadb -uroot -pcanvia-aco -e "CREATE DATABASE foguera; CREATE TABLE foguera.socis (nom VARCHAR(50)); INSERT INTO foguera.socis VALUES ('Maria');"
docker rm -f bd
docker run -d --name bd -e MARIADB_ROOT_PASSWORD=canvia-aco -v bd-foguera:/var/lib/mysql mariadb:11.8
sleep 10
docker exec bd mariadb -uroot -pcanvia-aco -e "SELECT * FROM foguera.socis;"
```

```text
+-------+
| nom   |
+-------+
| Maria |
+-------+
```

**Qué observar.** El contenedor es nuevo, pero María sigue ahí. Así se **actualiza** una base de datos en Docker: se borra el contenedor viejo y se crea uno con la imagen nueva **y el mismo volumen**.

> [!NOTE]
> Si una imagen declara un volumen (`VOLUME` en su Dockerfile, como `/var/lib/mysql` en MariaDB) y tú no le pones nombre, Docker crea un **volumen anónimo** con un nombre larguísimo. Los datos no se pierden, pero es muy fácil perderles la pista. Pon siempre nombre a tus volúmenes.

{{< animacion titulo="Los datos sobreviven al contenedor si están en un volumen" alto="220" >}}
nodos:
  - {id: c1, x: 160, y: 80, t: "mariadb", sub: "contenedor v1", w: 150, h: 60, c: 1}
  - {id: vol, x: 330, y: 180, t: "volumen datos-bd", sub: "/var/lib/mysql", forma: cilindro, w: 190, h: 60, c: 3}
  - {id: c2, x: 500, y: 80, t: "mariadb", sub: "contenedor v2", w: 150, h: 60, c: 2}
  - {id: cap, x: 160, y: 20, t: "capa escribible: se borra con el contenedor", forma: texto, w: 300, h: 20}
flechas:
  - {id: f1, de: c1, a: vol, sin: true, discont: true}
  - {id: f2, de: c2, a: vol, sin: true, discont: true}
pasos:
  - texto: "`docker run -v datos-bd:/var/lib/mysql mariadb`: la carpeta de datos del contenedor se guarda en un **volumen** gestionado por Docker."
    mostrar: [c1, vol, f1]
  - texto: "Creas tablas e insertas filas. Los datos se escriben en el volumen, **fuera** del contenedor."
    resaltar: [vol]
    viaje: [{de: c1, a: vol, t: "INSERT", c: 1}]
  - texto: "Borras el contenedor (`docker rm -f`). Su capa escribible desaparece… pero el **volumen sigue ahí**."
    mostrar: [cap]
    ocultar: [c1, f1]
    resaltar: [vol]
  - texto: "Creas un contenedor nuevo (por ejemplo, con una versión más moderna) con el mismo volumen: **los datos siguen ahí**."
    mostrar: [c2, f2]
    ocultar: [cap]
    resaltar: [c2]
    viaje: [{de: vol, a: c2, t: "tus tablas", c: 3}]
{{< /animacion >}}

> [!TIP]
> **Haz la prueba del borrado el primer día**, cuando aún no hay nada que perder. Guarda un dato, borra el contenedor, créalo de nuevo y busca el dato. Si no está, el volumen está mal montado.

---

## 4. Montajes de carpetas

Montas una carpeta de tu equipo dentro del contenedor. Lo que cambias en un lado se ve en el otro **al instante**:

```bash
mkdir -p web && echo '<h1>Des de la meua carpeta</h1>' > web/index.html
docker run -d --name w2 -p 8081:80 -v "$PWD/web":/usr/share/nginx/html:ro nginx:alpine
curl -s http://localhost:8081
echo '<h1>Canviat en calent</h1>' > web/index.html
curl -s http://localhost:8081
```

```text
<h1>Des de la meua carpeta</h1>
<h1>Canviat en calent</h1>
```

**Qué observar.**

- La ruta del equipo tiene que ser **absoluta**; `"$PWD/web"` la construye a partir de la carpeta actual.
- `:ro` (*read only*) monta en **solo lectura**: nginx solo tiene que leer la web. Si el contenedor intenta escribir: `Read-only file system`.
- Es perfecto para desarrollar: editas con VS Code y recargas el navegador, sin construir imágenes.

> [!WARNING]
> **Permisos.** Los ficheros creados desde el contenedor tendrán el número de usuario del contenedor (a menudo `0`, root). Si después no los puedes editar desde tu usuario, es por eso. Y si la carpeta del equipo no existe, Docker la crea… como root.

> [!CAUTION]
> Montar carpetas del sistema (`-v /:/host`, `-v /etc:/etc`) da al contenedor acceso a todo el equipo. Monta solo la carpeta que necesitas, y en solo lectura si es posible.

---

## 5. ¿Volumen o carpeta?

| Situación | Elige | Por qué |
|---|---|---|
| Datos de MariaDB, PostgreSQL, Nextcloud | **Volumen** | Docker gestiona permisos y ubicación; funciona igual en todos los sistemas |
| Código que estás programando | **Carpeta** | Lo editas desde tu equipo y se ve al instante |
| Un fichero de configuración (`nginx.conf`) | **Carpeta** (un solo fichero, `:ro`) | Lo versionas en Git junto al proyecto |
| Ficheros subidos por usuarios (`uploads`) | **Volumen** | Son datos, no código |
| Una caché o ficheros temporales | **tmpfs** | Rápido y no deja rastro |

---

## 6. Copias de seguridad de un volumen

Un volumen es una carpeta, pero no hace falta buscarla en `/var/lib/docker`: se monta en un contenedor auxiliar junto con una carpeta del equipo, y se empaqueta con `tar`.

```bash
mkdir -p ~/copies
docker run --rm -v bd-foguera:/dades:ro -v ~/copies:/copia alpine:3.22 \
  tar czf /copia/bd-foguera-$(date +%F).tgz -C /dades .
ls -lh ~/copies
```

```text
-rw-r--r-- 1 root root 2.2M Dec  4 21:23 bd-foguera-2026-12-04.tgz
```

Restaurar en un volumen nuevo:

```bash
docker volume create bd-restaurada
docker run --rm -v bd-restaurada:/dades -v ~/copies:/copia:ro alpine:3.22 \
  tar xzf /copia/bd-foguera-2026-12-04.tgz -C /dades
```

```mermaid
flowchart LR
    V[("Volumen<br/>bd-foguera")] -- ":ro" --> A["Contenedor auxiliar<br/>alpine + tar"]
    A --> C[/"~/copies/<br/>bd-foguera-2026-12-04.tgz"/]
    C --> B["Otro auxiliar<br/>tar xzf"] --> N[("Volumen<br/>bd-restaurada")]
```

> [!WARNING]
> Copiar los ficheros de una base de datos **mientras funciona** puede dar una copia inconsistente. Para bases de datos, lo correcto es **parar** el contenedor antes de copiar el volumen, o hacer una copia lógica con la herramienta del gestor (`mariadb-dump`), que es lo que verás en Mantenimiento.

---

## 7. Errores típicos

| Síntoma | Causa | Solución |
|---|---|---|
| Los datos «desaparecen» al recrear el contenedor | No había volumen, o el nombre del volumen es distinto | `docker inspect contenedor` → `Mounts` |
| Tu web montada sale con `403 Forbidden` | Los ficheros no son legibles por el usuario del contenedor | Permisos de lectura (`chmod -R a+r web`) |
| `invalid mount config ... bind source path does not exist` (con `--mount`) | La carpeta del equipo no existe | Créala antes |
| Tu carpeta montada aparece vacía dentro | Ruta relativa (`-v web:/...`): Docker la ha tomado como **nombre de volumen** | Usa una ruta absoluta: `-v "$PWD/web":/...` |
| `Read-only file system` | Montaste con `:ro` y la aplicación necesita escribir ahí | Monta en escritura solo la subcarpeta necesaria |
| `docker volume rm`: `volume is in use` | Algún contenedor (aunque esté parado) lo usa | Borra antes el contenedor |

## 8. Resumen en cinco líneas

1. La capa de escritura de un contenedor desaparece con él: los datos van fuera.
2. **Volúmenes** (`-v nombre:/ruta`) para datos; **carpetas** (`-v /ruta/absoluta:/ruta`) para código y configuración.
3. `:ro` monta en solo lectura: úsalo siempre que el contenedor no tenga que escribir.
4. Actualizar un servicio = contenedor nuevo con la imagen nueva **y el mismo volumen**.
5. Copia de un volumen: contenedor auxiliar + `tar`; las bases de datos, paradas o con su herramienta de copia.

## 9. Comprueba que lo has entendido

{{< quiz >}}
- q: "Actualizas MariaDB borrando el contenedor y creando otro con la imagen nueva. ¿Qué hace falta para no perder los datos?"
  options: ["Hacer `docker commit` antes", "Que el contenedor nuevo use el mismo volumen", "Usar `docker stop` en lugar de `rm`", "Nada, Docker guarda los datos solo"]
  answer: 1
  explain: "Los datos están en el volumen. Mientras montes el mismo volumen en `/var/lib/mysql`, el contenedor nuevo los encuentra."
- q: "Estás programando la web y quieres ver los cambios al guardar el fichero. ¿Qué usas?"
  options: ["Un volumen", "Una carpeta montada", "tmpfs", "Construir una imagen cada vez"]
  answer: 1
  explain: "La carpeta montada hace que el contenedor vea tus ficheros al instante."
- q: "Escribes `-v web:/usr/share/nginx/html` y dentro la carpeta sale vacía. ¿Por qué?"
  options: ["nginx no lee carpetas montadas", "`web` sin ruta absoluta es el nombre de un volumen, no tu carpeta", "Falta `:ro`", "Hay que reiniciar Docker"]
  answer: 1
  explain: "Si no empieza por `/` (o `./` en Compose), Docker lo interpreta como un volumen con ese nombre, que está vacío."
- q: "¿Qué significa `:ro` al final de un montaje?"
  options: ["Que se monta como root", "Que es de solo lectura dentro del contenedor", "Que se borra al parar", "Que se copia en vez de montarse"]
  answer: 1
  explain: "*Read only*: el contenedor puede leer pero no modificar. Es una buena medida de seguridad."
- q: "¿Cuál es la forma más segura de copiar el volumen de una base de datos?"
  options: ["Copiarlo con el contenedor en marcha", "Pararlo antes, o usar la herramienta de copia del gestor", "Hacer `docker commit`", "Copiar la imagen"]
  answer: 1
  explain: "Con la base de datos funcionando, los ficheros pueden estar a medio escribir. Parada, o con `mariadb-dump`, la copia es coherente."
{{< /quiz >}}

> [!NOTE]
> **En el curso de especialización.** [Despliegue · UD04 · 5. Almacenamiento en Docker](https://lorenalresusta.github.io/Despliegue-Contenedores/ud04-redes-almacenamiento/ud04-teoria/#5-almacenamiento-en-docker) y, para las copias, [Mantenimiento · UD04 · 2.1 Copia lógica frente a copia de volumen](https://lorenalresusta.github.io/Mantenimiento-Contenedores/ud04-backup-actualizaciones/ud04-teoria/#21-copia-lógica-frente-a-copia-de-volumen).

> [!TIP]
> **Ponte a prueba.** ¿Has terminado la unidad? Intenta ganar la medalla en el [juego](/ud05-datos/ud05-juego/): quiz, parejas y caza de errores.
