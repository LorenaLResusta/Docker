---
title: "Docker desde cero"
weight: 1
bookToc: true
---

# Docker desde cero

Un curso **práctico y progresivo** para aprender Docker sin conocimientos previos de contenedores. Está pensado para que, al terminarlo, puedas seguir sin atascarte las asignaturas que usan contenedores: **Implantación de aplicaciones web** (2.º ASIR), **Despliegue** y **Mantenimiento** de contenedores (curso de especialización), y las prácticas de bases de datos y seguridad que levantan servicios con Docker.

| | |
|---|---|
| **Para quién** | Alumnado de ASIR, DAM, DAW y cursos de especialización, y profesorado que quiera ponerse al día |
| **Qué necesitas saber** | Manejarte un poco en la terminal de Linux: moverte por carpetas, editar un fichero, usar `sudo` |
| **Duración orientativa** | 30 – 40 horas, a tu ritmo |
| **Entorno** | Una máquina Debian 13 (virtual o real) con Docker Engine. También vale Docker Desktop en Windows o macOS |
| **Hilo del curso** | La web y la aplicación de una foguera de Alicante, que vas *dockerizando* poco a poco |

> [!TIP]
> **Cómo aprovechar el curso.** Lee una sección, **escribe tú las órdenes** (no las copies sin mirar) y compara tu salida con la del curso. Cuando algo no salga igual, para y averigua por qué: es la mejor forma de aprender. Al final de cada unidad hay ejercicios con la **solución escondida**: inténtalo antes de abrirla.

## El camino

```mermaid
flowchart LR
    A["1 · Qué es Docker<br/>e instalación"] --> B["2 · Trabajar con<br/>contenedores"]
    B --> C["3 · Imágenes<br/>y registros"]
    C --> D["4 · Crear imágenes:<br/>Dockerfile"]
    D --> E["5 · Datos:<br/>volúmenes"]
    E --> F["6 · Redes"]
    F --> G["7 · Docker Compose"]
    G --> H["8 · Buenas prácticas<br/>y seguridad"]
    H --> I["9 · Proyecto final"]
```

## Unidades

<div class="sad-cards">
  <div class="sad-card"><span class="sad-card-ra">3 h</span><h3>1 · Qué es Docker</h3><p>El problema que resuelve, contenedor frente a máquina virtual, imagen frente a contenedor, instalación y tu primer contenedor.</p><div class="sad-card-links"><a href="ud01-que-es-docker/ud01-teoria/">Aprende</a> · <a href="ud01-que-es-docker/ud01-practicas/">Practica</a> · <a href="ud01-que-es-docker/ud01-juego/">Juego</a></div></div>
  <div class="sad-card"><span class="sad-card-ra">4 h</span><h3>2 · Trabajar con contenedores</h3><p>Arrancar, parar, ver registros, entrar dentro, publicar puertos, variables de entorno y el ciclo de vida completo.</p><div class="sad-card-links"><a href="ud02-contenedores/ud02-teoria/">Aprende</a> · <a href="ud02-contenedores/ud02-practicas/">Practica</a> · <a href="ud02-contenedores/ud02-juego/">Juego</a></div></div>
  <div class="sad-card"><span class="sad-card-ra">3 h</span><h3>3 · Imágenes y registros</h3><p>Nombres y etiquetas, Docker Hub, capas, inspeccionar una imagen, limpiar el disco.</p><div class="sad-card-links"><a href="ud03-imagenes/ud03-teoria/">Aprende</a> · <a href="ud03-imagenes/ud03-practicas/">Practica</a> · <a href="ud03-imagenes/ud03-juego/">Juego</a></div></div>
  <div class="sad-card"><span class="sad-card-ra">5 h</span><h3>4 · Crear imágenes con Dockerfile</h3><p>Instrucciones una a una, caché de capas, <code>.dockerignore</code>, construcción en varias etapas y publicar tu imagen.</p><div class="sad-card-links"><a href="ud04-dockerfile/ud04-teoria/">Aprende</a> · <a href="ud04-dockerfile/ud04-practicas/">Practica</a> · <a href="ud04-dockerfile/ud04-juego/">Juego</a></div></div>
  <div class="sad-card"><span class="sad-card-ra">4 h</span><h3>5 · Datos persistentes</h3><p>Por qué se pierden los datos, volúmenes, montajes de carpetas, copias de seguridad de un volumen.</p><div class="sad-card-links"><a href="ud05-datos/ud05-teoria/">Aprende</a> · <a href="ud05-datos/ud05-practicas/">Practica</a> · <a href="ud05-datos/ud05-juego/">Juego</a></div></div>
  <div class="sad-card"><span class="sad-card-ra">3 h</span><h3>6 · Redes</h3><p>Cómo se hablan los contenedores, redes propias con DNS, puertos publicados y aislamiento.</p><div class="sad-card-links"><a href="ud06-redes/ud06-teoria/">Aprende</a> · <a href="ud06-redes/ud06-practicas/">Practica</a> · <a href="ud06-redes/ud06-juego/">Juego</a></div></div>
  <div class="sad-card"><span class="sad-card-ra">6 h</span><h3>7 · Docker Compose</h3><p>Varias piezas en un fichero: servicios, volúmenes, redes, variables, dependencias y salud. WordPress con MariaDB.</p><div class="sad-card-links"><a href="ud07-compose/ud07-teoria/">Aprende</a> · <a href="ud07-compose/ud07-practicas/">Practica</a> · <a href="ud07-compose/ud07-juego/">Juego</a></div></div>
  <div class="sad-card"><span class="sad-card-ra">4 h</span><h3>8 · Buenas prácticas y seguridad</h3><p>Usuario sin privilegios, secretos, límites, imágenes pequeñas, vulnerabilidades, actualizaciones y depuración.</p><div class="sad-card-links"><a href="ud08-buenas-practicas/ud08-teoria/">Aprende</a> · <a href="ud08-buenas-practicas/ud08-practicas/">Practica</a> · <a href="ud08-buenas-practicas/ud08-juego/">Juego</a></div></div>
  <div class="sad-card"><span class="sad-card-ra">6 h</span><h3>9 · Proyecto final</h3><p>Dockeriza una aplicación PHP con MariaDB, Adminer y un proxy con HTTPS, con copias y documentación.</p><div class="sad-card-links"><a href="ud09-proyecto/">Empezar</a></div></div>
</div>

## Tu progreso

Cada unidad tiene un **juego** con tres retos: quiz, parejas y caza de errores. Complétalos para ganar su medalla y subir de nivel. Las marcas se guardan solo en este navegador.

{{< progreso >}}

## Material de consulta

- [Cómo usar el curso](/guia/como-usar/) · [Preparar el entorno](/guia/entorno/)
- [Para qué te sirve en cada asignatura](/guia/asignaturas/)
- [Chuleta de órdenes](/guia/chuleta/) · [Glosario](/guia/glosario/)
- Después de este curso: [Kubernetes desde cero](https://lorenalresusta.github.io/Kubernetes/)

## Convenciones

> [!NOTE]
> Las órdenes se escriben **sin el símbolo del sistema** (`$`) para que puedas copiarlas. La salida, cuando se muestra, va en un bloque aparte. Tu salida no será idéntica (cambian identificadores, fechas y versiones), pero sí parecida.

> [!WARNING]
> Las cajas de **Atención** avisan de errores típicos. Las de **Peligro** (en rojo) avisan de órdenes que borran cosas: léelas dos veces.
