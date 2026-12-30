---
title: "7 · Aprende"
weight: 1
bookToc: true
---

# 7 · Docker Compose

## Lo que vas a aprender

- Describir una aplicación de **varias piezas** en un fichero `compose.yaml`.
- Leer y escribir **servicios**, **volúmenes**, **redes** y **variables**.
- Sacar las contraseñas del fichero con **`.env`**.
- Hacer que la web **espere** a que la base de datos esté lista (*healthcheck*).
- Las órdenes de Compose para el día a día.
- **Construir** tu propia imagen desde Compose.

---

## 1. De diez órdenes a un fichero

En la práctica 6.1 montaste WordPress a mano: una red, un volumen, dos `docker run` larguísimos con siete variables. Para repetirlo en otro equipo tendrías que copiar todas esas órdenes sin equivocarte.

**Docker Compose** describe todo eso en un fichero, `compose.yaml`, y lo levanta con una orden:

```mermaid
flowchart LR
    F["compose.yaml<br/>(qué quiero)"] -- docker compose up -d --> R["Red del proyecto<br/>+ volúmenes<br/>+ contenedores"]
```

Es la diferencia entre dar las indicaciones de palabra cada vez o dejar la receta escrita: cualquiera la sigue igual, se guarda en Git y se mejora con el tiempo.

{{< animacion titulo="docker compose up: un fichero, todo el entorno" alto="230" >}}
nodos:
  - {id: yml, x: 90, y: 115, t: "compose.yaml", sub: "2 servicios", w: 140, h: 70, c: 5}
  - {id: net, x: 400, y: 30, t: "red wordpress_default", forma: etiqueta, c: 3}
  - {id: vol, x: 400, y: 200, t: "volumen db-datos", forma: cilindro, w: 160, h: 46, c: 3}
  - {id: wp, x: 310, y: 115, t: "wordpress", sub: ":8080 → 80", w: 130, h: 56, c: 1}
  - {id: db, x: 500, y: 115, t: "mariadb", sub: "solo red interna", w: 130, h: 56, c: 2}
flechas:
  - {id: f1, de: wp, a: db}
  - {id: f2, de: db, a: vol, sin: true, discont: true}
pasos:
  - texto: "Todo el entorno está descrito en un fichero: servicios, puertos, variables, volúmenes y redes."
    mostrar: [yml]
  - texto: "`docker compose up -d` crea primero la **red** del proyecto y los **volúmenes**."
    mostrar: [net, vol]
    resaltar: [net, vol]
  - texto: "Arranca `mariadb` y después `wordpress` (por `depends_on`), ya conectados a la red."
    mostrar: [db, wp, f2]
    viaje: [{de: yml, a: db, t: "db", c: 2}, {de: yml, a: wp, t: "wordpress", c: 1, tras: 500}]
  - texto: "WordPress encuentra la base de datos por su nombre de servicio, `db`. Con `docker compose down` se para y se borra todo, **menos el volumen**."
    mostrar: [f1]
    resaltar: [f1]
    viaje: [{de: wp, a: db, t: "db:3306", c: 3}]
{{< /animacion >}}

---

## 2. Tu primer `compose.yaml`: WordPress y MariaDB

Crea una carpeta `wp-foguera` y dentro `compose.yaml`:

```yaml
services:
  db:
    image: mariadb:11.8
    environment:
      MARIADB_DATABASE: wordpress
      MARIADB_USER: wp
      MARIADB_PASSWORD: canvia-aco
      MARIADB_RANDOM_ROOT_PASSWORD: "1"
    volumes:
      - dades:/var/lib/mysql
    healthcheck:
      test: ["CMD", "healthcheck.sh", "--connect", "--innodb_initialized"]
      interval: 5s
      retries: 20

  web:
    image: wordpress:6-php8.4-apache
    depends_on:
      db:
        condition: service_healthy
    environment:
      WORDPRESS_DB_HOST: db
      WORDPRESS_DB_NAME: wordpress
      WORDPRESS_DB_USER: wp
      WORDPRESS_DB_PASSWORD: canvia-aco
    ports:
      - "8080:80"

volumes:
  dades:
```

```bash
docker compose up -d
docker compose ps
```

```text
 Container wp-foguera-db-1 Started
 Container wp-foguera-db-1 Waiting
 Container wp-foguera-db-1 Healthy
 Container wp-foguera-web-1 Started
SERVICE   STATUS                   PORTS
db        Up 5 seconds (healthy)   3306/tcp
web       Up Less than a second    0.0.0.0:8080->80/tcp
```

Abre `http://docker-lab:8080`: el instalador de WordPress.

{{< ilustra id="ud07-compose" alt="Un fichero compose.yaml con dos servicios, web y db, y un volumen. Al ejecutar docker compose up se crean los dos contenedores, una red que los une y el volumen de la base de datos." pie="Cada parte del fichero se convierte en una pieza." >}}

### Qué ha hecho Compose por ti

| Lo que hacías a mano (unidad 6) | En Compose |
|---|---|
| `docker network create ...` | Crea la red `wp-foguera_default` automáticamente |
| `docker volume create ...` | La sección `volumes:` del final |
| `--name db` | El nombre del servicio (`db`) es también su **nombre en la red** |
| `-e CLAVE=valor` | `environment:` |
| `-p 8080:80` | `ports:` |
| Esperar a mano a que MariaDB arranque | `depends_on` + `healthcheck` |

> [!IMPORTANT]
> **El nombre del servicio es el nombre del equipo** en la red del proyecto. Por eso `WORDPRESS_DB_HOST: db` funciona: `db` es el servicio de MariaDB.

---

## 3. Leer YAML sin miedo

YAML es un formato de texto donde **la sangría manda**:

```yaml
services:            # clave principal
  web:               # 2 espacios: un servicio
    image: nginx     # 4 espacios: una propiedad del servicio
    ports:           # una lista…
      - "8080:80"    # …cada elemento empieza con guion
    environment:     # un diccionario…
      TZ: Europe/Madrid   # …clave: valor
```

| Regla | Ejemplo de error |
|---|---|
| **Espacios, nunca tabuladores** | `found character '\t' that cannot start any token` |
| La sangría tiene que ser coherente | `mapping values are not allowed in this context` |
| Los puertos, **entre comillas** (`"8080:80"`) | Sin comillas, algunos valores como `22:22` se leen como números en base 60 |
| `"1"`, `"true"` entre comillas cuando la imagen espera texto | `MARIADB_RANDOM_ROOT_PASSWORD: 1` puede dar error de tipo |

> [!TIP]
> `docker compose config` lee tu fichero, lo valida y te lo enseña **tal como lo entiende Compose**. Si hay un error de sangría, te dice la línea. Úsalo antes de cada `up`.

---

## 4. Las órdenes del día a día

| Orden | Qué hace |
|---|---|
| `docker compose up -d` | Crea y arranca lo que falte; si cambiaste el fichero, recrea solo los servicios afectados |
| `docker compose ps` | Estado de los servicios del proyecto |
| `docker compose logs -f web` | Registros de un servicio (sin nombre: de todos) |
| `docker compose exec db mariadb -u wp -p` | Ejecutar algo dentro de un servicio |
| `docker compose stop` / `start` | Parar / arrancar sin borrar |
| `docker compose restart web` | Reiniciar un servicio |
| `docker compose down` | Parar y **borrar** contenedores y red. **Los volúmenes se quedan** |
| `docker compose down -v` | Igual, **y borra los volúmenes** ⚠️ |
| `docker compose pull` | Descargar versiones nuevas de las imágenes |
| `docker compose config` | Validar y mostrar el fichero final |

Todas se ejecutan **en la carpeta del `compose.yaml`**. El nombre de la carpeta es el **nombre del proyecto** y aparece delante de todo: `wp-foguera-db-1`, `wp-foguera_dades`, `wp-foguera_default`.

> [!CAUTION]
> `docker compose down -v` borra la base de datos. Para «empezar de cero» en pruebas está bien; en la web real de la foguera, es perder todo el contenido.

> [!WARNING]
> **Error típico:** probar los cambios con `restart`. Reinicia el mismo contenedor, así que no lee lo nuevo del `compose.yaml`. Usa otra vez `docker compose up -d`.

---

## 5. Sacar las contraseñas del fichero: `.env`

El `compose.yaml` se sube a Git. Las contraseñas, **no**. Compose lee automáticamente un fichero `.env` de la misma carpeta y sustituye `${VARIABLE}`:

`.env` (no se sube nunca):

```bash
DB_PASSWORD=una-contrasenya-llarga-i-aleatoria
```

`compose.yaml`:

```yaml
services:
  db:
    environment:
      MARIADB_PASSWORD: ${DB_PASSWORD}
  web:
    environment:
      WORDPRESS_DB_PASSWORD: ${DB_PASSWORD:?Falta DB_PASSWORD en .env}
```

| Sintaxis | Si la variable no existe |
|---|---|
| `${DB_PASSWORD}` | Se queda vacía (con un aviso) |
| `${DB_PASSWORD:-por-defecto}` | Usa el valor por defecto |
| `${DB_PASSWORD:?mensaje}` | **Para** con ese mensaje de error |

```bash
mv .env .env.bak && docker compose config; mv .env.bak .env
```

```text
error while interpolating services.web.environment.DB_PASSWORD: required variable DB_PASSWORD is missing a value: Falta DB_PASSWORD en .env
```

Y en `.gitignore`:

```text
.env
```

> [!TIP]
> Sube al repositorio un `.env.ejemplo` con los nombres de las variables y valores de mentira. Quien clone el proyecto lo copia a `.env` y pone los suyos.

---

## 6. Esperar a que la base de datos esté lista

`depends_on` sin más solo garantiza que el contenedor de la base de datos **se ha creado**, no que MariaDB acepte conexiones (tarda unos segundos en arrancar). La web arrancaría antes y fallaría.

```mermaid
sequenceDiagram
    participant C as Compose
    participant D as db (MariaDB)
    participant W as web
    C->>D: arranca
    loop cada 5 s
      C->>D: healthcheck.sh --connect
      D-->>C: todavía no / ya sí
    end
    Note over D: healthy
    C->>W: arranca (condition: service_healthy)
```

Por eso el servicio `db` tiene un `healthcheck` (la imagen oficial de MariaDB trae el script `healthcheck.sh`) y `web` espera a `condition: service_healthy`.

---

## 7. Construir tu imagen desde Compose

Si el servicio es **tu** aplicación, en lugar de `image:` se pone `build:` con la carpeta del `Dockerfile`. Es la aplicación de socios de IAW:

```text
socis/
├── compose.yaml
├── .env
├── Dockerfile
└── public/
    └── index.php
```

`Dockerfile`:

```dockerfile
FROM php:8.4-apache
RUN docker-php-ext-install pdo_mysql
COPY public/ /var/www/html/
```

`public/index.php`, un contador de visitas guardado en MariaDB:

```php
<?php
$dsn = sprintf('mysql:host=%s;dbname=%s;charset=utf8mb4', getenv('DB_HOST'), getenv('DB_NAME'));
try {
    $pdo = new PDO($dsn, getenv('DB_USER'), getenv('DB_PASSWORD'), [PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION]);
    $pdo->exec('CREATE TABLE IF NOT EXISTS visites (id INT AUTO_INCREMENT PRIMARY KEY, quan TIMESTAMP DEFAULT CURRENT_TIMESTAMP)');
    $pdo->exec('INSERT INTO visites () VALUES ()');
    $n = $pdo->query('SELECT COUNT(*) FROM visites')->fetchColumn();
    echo "Visita número $n a la web de la foguera (servidor " . gethostname() . ")\n";
} catch (PDOException $e) {
    http_response_code(500);
    echo "No hay conexión con la base de datos\n";
    error_log($e->getMessage());
}
```

`compose.yaml`:

```yaml
services:
  web:
    build: .
    ports:
      - "8080:80"
    environment:
      DB_HOST: db
      DB_NAME: foguera
      DB_USER: foguera
      DB_PASSWORD: ${DB_PASSWORD:?Falta DB_PASSWORD en .env}
    depends_on:
      db:
        condition: service_healthy
    restart: unless-stopped

  db:
    image: mariadb:11.8
    environment:
      MARIADB_DATABASE: foguera
      MARIADB_USER: foguera
      MARIADB_PASSWORD: ${DB_PASSWORD}
      MARIADB_RANDOM_ROOT_PASSWORD: "1"
    volumes:
      - dades:/var/lib/mysql
    healthcheck:
      test: ["CMD", "healthcheck.sh", "--connect", "--innodb_initialized"]
      interval: 5s
      timeout: 3s
      retries: 10
    restart: unless-stopped

volumes:
  dades:
```

> [!TIP]
> **Pruébalo**, y mira bien el último número:

```bash
docker compose up -d --build
for i in 1 2 3; do curl -s http://localhost:8080; done
docker compose down          # borra contenedores y red, NO el volumen
docker compose up -d
sleep 10; curl -s http://localhost:8080
```

```text
Visita número 1 a la web de la foguera (servidor 67edb0c77a24)
Visita número 2 a la web de la foguera (servidor 67edb0c77a24)
Visita número 3 a la web de la foguera (servidor 67edb0c77a24)
Visita número 4 a la web de la foguera (servidor b775923e84a4)
```

**Qué observar.** El nombre del servidor ha cambiado (contenedores **nuevos**), pero la cuenta sigue en 4: los datos estaban en el **volumen**. Esta es, resumida, toda la idea de las unidades 5, 6 y 7.

---

## 8. Más opciones útiles

| Opción | Para qué | Ejemplo |
|---|---|---|
| `restart: unless-stopped` | Que se levante solo al reiniciar el servidor | En todos los servicios «de verdad» |
| `env_file: - web.env` | Cargar muchas variables desde un fichero | Configuración larga de una aplicación |
| `ports: - "127.0.0.1:8080:80"` | Publicar solo para el propio equipo | Detrás de un Apache que hace de proxy (IAW) |
| `volumes: - ./conf/nginx.conf:/etc/nginx/conf.d/default.conf:ro` | Montar un fichero de la carpeta del proyecto | Configuración en Git |
| `profiles: ["herramientas"]` | Servicios que solo arrancan si se piden | Adminer: `docker compose --profile herramientas up -d` |
| `deploy.resources.limits` | Límite de CPU y memoria | Unidad 8 |
| `networks:` | Varias redes, como en la unidad 6 | Separar `front` y `back` |

---

## 9. Errores típicos

| Mensaje | Causa | Solución |
|---|---|---|
| `yaml: line 7: mapping values are not allowed in this context` | Sangría incorrecta o falta un espacio tras `:` | `docker compose config` y revisa esa línea |
| `no configuration file provided: not found` | No estás en la carpeta del `compose.yaml` | `cd` a la carpeta, o `-f ruta/compose.yaml` |
| `required variable ... is missing a value` | Falta el `.env` o la variable | Crea el `.env` |
| La web da error de base de datos los primeros segundos | Sin `healthcheck` o sin `condition: service_healthy` | Añádelos |
| Cambias la contraseña en `.env` y MariaDB no la acepta | La base de datos ya se creó con la anterior; las variables `MARIADB_*` solo se usan **la primera vez** | Cámbiala con SQL, o `down -v` si son datos de prueba |
| Cambias el código y no se ve | La imagen no se ha reconstruido | `docker compose up -d --build` |

## 10. Resumen en cinco líneas

1. `compose.yaml` describe servicios, volúmenes y redes; `docker compose up -d` lo levanta todo.
2. Cada servicio se encuentra por su **nombre** en la red del proyecto.
3. Las contraseñas van en `.env`, fuera de Git; `${VAR:?mensaje}` obliga a definirlas.
4. `healthcheck` + `condition: service_healthy` hacen que la web espere a la base de datos.
5. `down` conserva los volúmenes; `down -v` los borra.

## 11. Comprueba que lo has entendido

{{< quiz >}}
- q: "En el `compose.yaml`, la web usa `DB_HOST: db`. ¿Qué es `db`?"
  options: ["Un nombre que hay que poner en /etc/hosts", "El nombre del servicio de la base de datos en el mismo fichero", "Una variable de entorno", "La IP de la base de datos"]
  answer: 1
  explain: "Compose crea una red para el proyecto en la que cada servicio se resuelve por su nombre."
- q: "¿Qué pasa con los datos de MariaDB al hacer `docker compose down`?"
  options: ["Se borran", "Se conservan en el volumen", "Se copian a la carpeta", "Se guardan en la imagen"]
  answer: 1
  explain: "`down` borra contenedores y red. Los volúmenes solo se borran con `down -v`."
- q: "¿Para qué sirve `condition: service_healthy` en `depends_on`?"
  options: ["Para reiniciar la base de datos si falla", "Para que la web no arranque hasta que la base de datos acepte conexiones", "Para comprobar que la web funciona", "Para limitar la memoria"]
  answer: 1
  explain: "Sin ella, Compose solo espera a que el contenedor exista; con ella, espera a que su healthcheck diga que está sano."
- q: "¿Dónde pones la contraseña de la base de datos?"
  options: ["En el `compose.yaml`, que se sube a Git", "En un `.env` junto al `compose.yaml`, fuera de Git", "En el Dockerfile", "En el nombre del servicio"]
  answer: 1
  explain: "El `.env` lo lee Compose automáticamente y se excluye con `.gitignore`."
- q: "Cambias `public/index.php` de tu servicio con `build: .` y no ves el cambio. ¿Qué haces?"
  options: ["`docker compose restart`", "`docker compose up -d --build`", "`docker compose down -v`", "Borrar el volumen"]
  answer: 1
  explain: "El código está dentro de la imagen: hay que reconstruirla. `restart` solo reinicia el contenedor con la imagen vieja."
{{< /quiz >}}

> [!NOTE]
> **En las asignaturas.** IAW usa Compose para [WordPress (práctica 4.2)](https://lorenalresusta.github.io/IAW/ud04-implantacion-cms/ud04-practicas/#práctica-42--wordpress-con-docker-compose-y-wp-cli) y [Nextcloud (práctica 7.1)](https://lorenalresusta.github.io/IAW/ud07-ofimatica-web/ud07-practicas/#práctica-71--nextcloud-tras-el-proxy). En el curso de especialización, [Despliegue · UD02 · 6. Docker Compose](https://lorenalresusta.github.io/Despliegue-Contenedores/ud02-motores-contenedores/ud02-teoria/#6-docker-compose) y la práctica [2.8 MiTienda con Docker Compose](https://lorenalresusta.github.io/Despliegue-Contenedores/ud02-motores-contenedores/ud02-practicas/#práctica-28--mitienda-con-docker-compose).

> [!TIP]
> **Ponte a prueba.** ¿Has terminado la unidad? Intenta ganar la medalla en el [juego](/ud07-compose/ud07-juego/): quiz, parejas y caza de errores.
