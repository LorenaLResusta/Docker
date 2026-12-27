---
title: "8 · Aprende"
weight: 1
bookToc: true
---

# 8 · Buenas prácticas y seguridad

## Lo que vas a aprender

- Por qué un contenedor **no es una frontera de seguridad absoluta**.
- Ejecutar como **usuario sin privilegios**, con sistema de ficheros de **solo lectura** y **sin capacidades** innecesarias.
- Manejar **secretos** sin dejarlos a la vista.
- Poner **límites** de memoria y CPU.
- Elegir imágenes **pequeñas y fijadas**, y **analizar sus vulnerabilidades**.
- Mantener los contenedores **actualizados** y **depurar** cuando algo falla.

---

## 1. La idea de partida

Un contenedor aísla, pero **comparte el núcleo** con el equipo. Si un atacante consigue el control de un proceso que se ejecuta como **root** dentro del contenedor, y además hay un fallo en el núcleo o una configuración descuidada (un montaje de `/`, el socket de Docker), puede saltar al equipo.

```mermaid
flowchart TB
    A["Atacante entra por un fallo<br/>de la aplicación web"] --> R{"¿Con qué usuario<br/>se ejecuta?"}
    R -- root --> M["Puede instalar herramientas,<br/>leer todo el contenedor,<br/>aprovechar montajes peligrosos"]
    R -- usuario sin privilegios --> L["Muy limitado:<br/>no instala, no escribe<br/>fuera de su carpeta"]
```

> [!IMPORTANT]
> El principio es el mismo que en Seguridad y Alta Disponibilidad: **mínimo privilegio** y **defensa en profundidad**. Cada medida de esta unidad cierra una puerta; ninguna por sí sola es suficiente.

---

## 2. No ser root

```bash
docker run --rm alpine:3.22 id
docker run --rm --user 1000:1000 alpine:3.22 id
```

```text
uid=0(root) gid=0(root) groups=0(root),1(bin),2(daemon),...
uid=1000 gid=1000 groups=1000
```

| Dónde | Cómo |
|---|---|
| En el Dockerfile (lo mejor) | `USER nobody` o crear un usuario: `RUN adduser -D app` y `USER app` |
| Al arrancar | `docker run --user 1000:1000 ...` |
| En Compose | `user: "1000:1000"` |

> [!WARNING]
> Muchas imágenes oficiales **arrancan como root** y después el programa cambia a otro usuario (nginx, Apache, MariaDB lo hacen). No siempre puedes forzar `--user` sin romperlas: lee su documentación. Para **tus** imágenes, pon siempre `USER`.

> [!CAUTION]
> Nunca montes el socket de Docker (`-v /var/run/docker.sock:/var/run/docker.sock`) en un contenedor que no sea de total confianza: quien controle ese contenedor controla **todo** Docker y, por tanto, el equipo.

{{< animacion titulo="Por qué no ejecutar como root dentro del contenedor" alto="220" >}}
nodos:
  - {id: atk, x: 70, y: 110, t: "Atacante", forma: pc, w: 110, h: 60, c: 6}
  - {id: app, x: 260, y: 110, t: "app vulnerable", sub: "usuario: root", w: 150, h: 60, c: 1}
  - {id: host, x: 500, y: 110, t: "Anfitrión", sub: "carpeta montada /datos", forma: cilindro, w: 190, h: 70, c: 4}
pasos:
  - texto: "Tu aplicación tiene un fallo que permite ejecutar órdenes. Pasa más a menudo de lo que parece."
    mostrar: [app, atk]
  - texto: "El atacante entra en el contenedor. Si el proceso es **root**, él también es root ahí dentro."
    resaltar: [app]
    viaje: [{de: atk, a: app, t: "exploit", c: 6}]
  - texto: "Con una carpeta del anfitrión montada o una mala configuración, root dentro puede **escribir fuera**: el daño salta al servidor."
    mostrar: [host]
    resaltar: [host]
    viaje: [{de: app, a: host, t: "rm -rf", c: 6}]
  - texto: "Con `USER app` en el Dockerfile, el proceso es un usuario sin privilegios: el mismo fallo **se queda en mucho menos**."
    cambiar: {app: {sub: "usuario: app (UID 1000)"}, host: {sub: "permiso denegado"}}
    resaltar: [app]
{{< /animacion >}}

---

## 3. Solo lectura y sin capacidades

Root en Linux se divide en **capacidades** (cambiar propietarios, abrir puertos bajos, administrar la red…). Docker da a los contenedores un conjunto reducido, pero se puede reducir más:

```bash
docker run --rm --read-only alpine:3.22 touch /x
docker run --rm --cap-drop ALL alpine:3.22 chown nobody /tmp
```

```text
touch: /x: Read-only file system
chown: /tmp: Operation not permitted
```

En Compose, un servicio «endurecido»:

```yaml
services:
  web:
    image: foguera-web:1.0
    user: "101:101"
    read_only: true
    tmpfs:
      - /tmp
      - /var/cache/nginx
      - /var/run
    cap_drop: [ALL]
    security_opt:
      - no-new-privileges:true
```

| Opción | Qué evita |
|---|---|
| `read_only: true` | Que un atacante modifique la aplicación o deje programas dentro |
| `tmpfs` | Da sitio en memoria a lo que la aplicación **sí** necesita escribir |
| `cap_drop: [ALL]` | Que use privilegios de root que la aplicación no necesita |
| `no-new-privileges` | Que un programa gane privilegios con `sudo` o binarios *setuid* |

> [!TIP]
> Empieza con todo cerrado y abre lo mínimo: si la aplicación falla con `Read-only file system` en `/var/cache/nginx`, esa ruta va a `tmpfs`. Los registros te dicen qué necesita.

---

## 4. Secretos

| Forma | ¿Segura? | Por qué |
|---|---|---|
| En el `Dockerfile` (`ENV PASSWORD=...`) | **No** | Queda en la imagen para siempre: `docker history` la enseña |
| En el `compose.yaml` | **No** | Se sube a Git |
| Variables en `.env` fuera de Git | Aceptable | Pero se ven con `docker inspect` |
| **Secretos de Compose** (ficheros montados en `/run/secrets/`) | Mejor | No aparecen en `inspect` ni en las variables |

```yaml
services:
  db:
    image: mariadb:11.8
    environment:
      MARIADB_PASSWORD_FILE: /run/secrets/bd_password
      MARIADB_RANDOM_ROOT_PASSWORD: "1"
    secrets:
      - bd_password

secrets:
  bd_password:
    file: ./secrets/bd_password.txt
```

Muchas imágenes oficiales aceptan la variante `_FILE` de sus variables (`MARIADB_PASSWORD_FILE`, `WORDPRESS_DB_PASSWORD_FILE`): leen la contraseña del fichero en lugar de la variable.

```bash
docker inspect $(docker compose ps -q db) --format '{{range .Config.Env}}{{println .}}{{end}}' | grep -i pass
```

```text
MARIADB_PASSWORD_FILE=/run/secrets/bd_password
```

La contraseña no aparece: solo la ruta del fichero.

---

## 5. Límites de recursos

Un contenedor sin límites puede quedarse con **toda** la memoria del servidor y tumbar a los demás. Se limita así:

```bash
docker run -d --name lim --memory 64m --cpus 0.5 nginx:alpine
docker stats --no-stream lim --format 'table {{.Name}}\t{{.CPUPerc}}\t{{.MemUsage}}'
```

```text
NAME      CPU %     MEM USAGE / LIMIT
lim       0.00%     3.594MiB / 64MiB
```

¿Y si se pasa? El núcleo lo **mata**:

```bash
docker run --rm --memory 32m python:3.13-alpine python -c "x = bytearray(100*1024*1024)"
echo "código de salida: $?"
```

```text
código de salida: 137
```

El código **137** (128 + 9, la señal `KILL`) es la firma de un contenedor matado por falta de memoria. `docker inspect` lo confirma con `OOMKilled: true`.

En Compose:

```yaml
    deploy:
      resources:
        limits:
          memory: 512M
          cpus: "1.0"
```

---

## 6. Imágenes pequeñas, fijadas y revisadas

| Práctica | Por qué |
|---|---|
| Imagen base mínima (`alpine`, `slim`, `distroless`, `scratch`) | Menos programas = menos vulnerabilidades y menos herramientas para un atacante |
| Versión fijada (`mariadb:11.8`, mejor aún con *digest* `@sha256:...`) | Sabes exactamente qué ejecutas; nada cambia sin que lo decidas |
| Multi-etapa | Sin compiladores en producción |
| `.dockerignore` | Sin `.env`, `.git` ni basura en la imagen |
| Imágenes oficiales o verificadas | Origen de confianza |
| **Analizar** antes de usar | Saber qué vulnerabilidades conocidas lleva |

### Analizar vulnerabilidades

Herramientas que comparan los paquetes de la imagen con bases de datos de fallos conocidos (CVE):

```bash
docker run --rm aquasec/trivy:latest image --severity HIGH,CRITICAL python:3.13-slim
docker scout cves python:3.13-slim          # si tienes Docker Scout
```

Un resultado típico (resumido) tiene este aspecto:

```text
python:3.13-slim (debian 13)
Total: 3 (HIGH: 3, CRITICAL: 0)

│ Library  │ Vulnerability  │ Severity │ Installed Version │ Fixed Version │
│ libexpat1│ CVE-2026-XXXXX │ HIGH     │ 2.7.1-1           │ 2.7.1-2       │
```

**Cómo leerlo.** Si hay *Fixed Version*, el fallo ya está corregido: basta con usar una imagen más reciente (`docker pull` y reconstruir). Si no la hay, hay que valorar si ese paquete se usa y si el riesgo es aceptable.

---

## 7. Mantener actualizado

```mermaid
flowchart LR
    A["Sale una corrección<br/>de seguridad"] --> B["docker compose pull"] --> C["Copia de seguridad<br/>de los volúmenes"] --> D["docker compose up -d<br/>(recrea lo que cambió)"] --> E["Comprobar y<br/>docker image prune"]
```

- Las imágenes **no se actualizan solas**: un contenedor sigue con la imagen con la que se creó hasta que lo recreas.
- Con etiquetas como `11.8` o `1.31-alpine`, `pull` trae las **correcciones** de esa rama sin cambios grandes.
- Para tus propias imágenes, **reconstruye** periódicamente (`--pull` para coger la base más reciente): `docker compose build --pull`.

---

## 8. Depurar un contenedor que falla

| Paso | Orden | Busca |
|---|---|---|
| 1. ¿Está en marcha? | `docker compose ps` / `docker ps -a` | `Exited (1)`, `Restarting`, `unhealthy` |
| 2. ¿Qué dice? | `docker compose logs --tail 50 servicio` | La última línea de error |
| 3. ¿Por qué se paró? | `docker inspect c --format '{{.State.ExitCode}} {{.State.OOMKilled}} {{.State.Error}}'` | Código de salida, falta de memoria |
| 4. ¿Qué ve por dentro? | `docker compose exec servicio sh` | Ficheros, variables (`env`), conectividad |
| 5. Si no tiene shell | `docker run --rm -it --network container:c alpine:3.22 sh` | Probar la red «desde su lado» |
| 6. Si no arranca ni un segundo | `docker run --rm -it --entrypoint sh imagen` | Arrancar la imagen con una shell en lugar de la aplicación |

| Código de salida | Significado habitual |
|---|---|
| `0` | Terminó bien (si era un servicio, ¿por qué terminó?) |
| `1` | Error de la aplicación: mira los registros |
| `126` / `127` | No puede ejecutar el programa / no lo encuentra (ruta o `CMD` mal escritos) |
| `137` | Matado (`KILL`): falta de memoria o `docker kill` |
| `143` | Terminado con `TERM`: un `docker stop` normal |

> [!TIP]
> **Lee la última línea y también la primera.** El error que se ve al final muchas veces es consecuencia de otro que salió antes. Busca el primero de los registros.

---

## 9. Lista de comprobación final

- [ ] Imagen oficial o verificada, versión fijada, base mínima.
- [ ] Sin secretos en la imagen ni en Git (`.dockerignore`, `.env`, secretos).
- [ ] La aplicación no se ejecuta como root (`USER`).
- [ ] Solo lectura y `cap_drop: [ALL]` donde sea posible.
- [ ] Límites de memoria y CPU.
- [ ] Solo se publican los puertos necesarios; los de administración, en `127.0.0.1`.
- [ ] `restart: unless-stopped` y `healthcheck`.
- [ ] Datos en volúmenes con nombre, con copia de seguridad **probada**.
- [ ] Imagen analizada y plan para actualizarla.

## 10. Resumen en cinco líneas

1. Un contenedor comparte el núcleo: mínimo privilegio y defensa en profundidad.
2. Sin root, solo lectura, sin capacidades y `no-new-privileges`.
3. Los secretos nunca en la imagen ni en Git; mejor en ficheros (`_FILE`, secretos de Compose).
4. Límites de memoria y CPU; el código 137 delata la falta de memoria.
5. Imágenes mínimas, fijadas, analizadas y actualizadas con `pull` y recreando.

## 11. Comprueba que lo has entendido

{{< quiz >}}
- q: "Pones `ENV DB_PASSWORD=secreto` en el Dockerfile y luego lo borras en una línea posterior. ¿Está a salvo?"
  options: ["Sí, la última línea manda", "No: queda en una capa de la imagen y se ve con `docker history` o `inspect`", "Sí, si la imagen es privada", "Solo si usas multi-etapa"]
  answer: 1
  explain: "Cada instrucción es una capa que se conserva. Los secretos no se ponen nunca en el Dockerfile."
- q: "Un contenedor aparece con código de salida 137. ¿Qué miras?"
  options: ["El fichero `.env`", "Si se quedó sin memoria (`OOMKilled`) o alguien lo mató", "El puerto publicado", "La versión de Docker"]
  answer: 1
  explain: "137 = señal KILL. Lo más habitual es superar el límite de memoria."
- q: "¿Qué consigue `read_only: true` en un servicio?"
  options: ["Que no se pueda leer la web", "Que el sistema de ficheros del contenedor no se pueda modificar", "Que los volúmenes sean de solo lectura", "Que el contenedor no tenga red"]
  answer: 1
  explain: "Un atacante no podrá cambiar la aplicación ni dejar programas. Lo que haya que escribir va a `tmpfs` o a volúmenes."
- q: "El análisis de la imagen muestra un fallo HIGH con *Fixed Version*. ¿Qué haces?"
  options: ["Nada, es inevitable", "Descargar una versión más reciente de la imagen (o reconstruir con `--pull`) y recrear el contenedor", "Borrar el paquete a mano dentro del contenedor", "Cambiar de puerto"]
  answer: 1
  explain: "Ya existe la corrección: basta con usar una imagen que la incluya. Los cambios a mano dentro del contenedor se perderían."
- q: "¿Por qué es peligroso montar `/var/run/docker.sock` en un contenedor?"
  options: ["Porque ocupa mucho", "Porque quien controle ese contenedor puede controlar Docker y todo el equipo", "Porque ralentiza Docker", "Porque solo funciona como root"]
  answer: 1
  explain: "Con el socket se pueden crear contenedores con cualquier montaje del sistema: es como dar la contraseña de root."
{{< /quiz >}}

> [!NOTE]
> **En el curso de especialización.** [Despliegue · UD05 · 3. Endurecimiento de contenedores](https://lorenalresusta.github.io/Despliegue-Contenedores/ud05-seguridad-monitorizacion/ud05-teoria/#3-endurecimiento-de-contenedores) y [7. Gestión de secretos](https://lorenalresusta.github.io/Despliegue-Contenedores/ud05-seguridad-monitorizacion/ud05-teoria/#7-gestión-de-secretos); para las actualizaciones, [Mantenimiento · UD04 · 8. Actualizar sin perder datos](https://lorenalresusta.github.io/Mantenimiento-Contenedores/ud04-backup-actualizaciones/ud04-teoria/#8-actualizar-sin-perder-datos).

> [!TIP]
> **Ponte a prueba.** ¿Has terminado la unidad? Intenta ganar la medalla en el [juego](/ud08-buenas-practicas/ud08-juego/): quiz, parejas y caza de errores.
