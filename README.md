# Docker desde cero

Curso práctico y progresivo de **Docker** para aprender sin conocimientos previos de contenedores y poder seguir las asignaturas que los usan: Implantación de aplicaciones web (2.º ASIR) y los cursos de especialización de Despliegue y Mantenimiento de contenedores. Sitio estático con [Hugo](https://gohugo.io/) y el tema [hugo-book](https://github.com/alex-shpak/hugo-book), con la misma estructura que el resto de repositorios de apuntes.

Publicado en GitHub Pages: <https://lorenalresusta.github.io/Docker/> · Continúa con [Kubernetes desde cero](https://lorenalresusta.github.io/Kubernetes/).

## Estructura

```text
content.es/
├── _index.md                    portada y camino del curso
├── guia/                        cómo usar el curso, entorno, asignaturas, chuleta y glosario
├── ud01-que-es-docker/          _index · ud01-teoria (Aprende) · ud01-practicas (Practica)
├── ud02-contenedores/
├── ud03-imagenes/
├── ud04-dockerfile/
├── ud05-datos/
├── ud06-redes/
├── ud07-compose/
├── ud08-buenas-practicas/
└── ud09-proyecto/               proyecto final
layouts/_shortcodes/             practica, quiz, descarga, figura, sw
```

Cada página **Aprende** tiene: objetivos, explicación con comparaciones y diagramas, cajas *Pruébalo* con la salida real, errores típicos, resumen en cinco líneas, test autocorregible y enlace al apartado del curso de especialización que continúa. Cada página **Practica** tiene ejercicios de dificultad creciente con la **solución desplegable** (`{{% details %}}`).

Las salidas de las órdenes se han obtenido con Docker Engine 29 y Docker Compose 5.

## Uso local

```bash
git submodule update --init --recursive
hugo server -D            # http://localhost:1313/Docker/
```

Hace falta **Hugo extended ≥ 0.158**. La GitHub Action publica el sitio al hacer `push` a `main` (*Settings → Pages → Source: GitHub Actions*).
