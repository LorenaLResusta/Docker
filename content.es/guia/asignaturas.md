---
title: "Para qué te sirve"
weight: 30
---

# Para qué te sirve en cada asignatura

| Asignatura | Para qué usa Docker | Unidades del curso que necesitas |
|---|---|---|
| [Implantación de aplicaciones web](https://lorenalresusta.github.io/IAW/) (2.º ASIR) | WordPress, Joomla y Nextcloud con Docker Compose detrás de Apache; pilas de pruebas LAMP | 1 – 7 (sobre todo 5 y 7) |
| [Despliegue de contenedores](https://lorenalresusta.github.io/Despliegue-Contenedores/) (especialización) | Es el tema central: motores, imágenes, redes, almacenamiento, seguridad y después Kubernetes | Todo el curso y después [Kubernetes desde cero](https://lorenalresusta.github.io/Kubernetes/) |
| [Mantenimiento de contenedores](https://lorenalresusta.github.io/Mantenimiento-Contenedores/) (especialización) | Copias de volúmenes, actualizaciones de imágenes, registros y monitorización | 5, 7, 8 y Kubernetes |
| [Gestión de bases de datos](https://lorenalresusta.github.io/GBD/) (1.º ASIR) | Oracle Database en un contenedor como entorno de prácticas | 1, 2, 5 |
| [Seguridad y alta disponibilidad](https://lorenalresusta.github.io/Seguridad-y-Alta-Disponibilidad/) (2.º ASIR) | Servicios de prueba para cortafuegos, proxy y alta disponibilidad | 2, 6, 8 |
| [Administración de bases de datos en la nube](https://lorenalresusta.github.io/BBDD-Nube/) (especialización) | Servicios de almacenamiento y bases de datos locales que imitan a los de la nube | 2, 5, 7 |

```mermaid
flowchart LR
    C["Curso de Docker"] --> IAW["IAW<br/>WordPress, Nextcloud"]
    C --> GBD["GBD<br/>Oracle en un contenedor"]
    C --> SAD["SAD<br/>servicios de prueba"]
    C --> K["Curso de Kubernetes"]
    K --> DES["Despliegue<br/>de contenedores"]
    K --> MAN["Mantenimiento<br/>de contenedores"]
```

> [!TIP]
> Si solo tienes una semana antes de empezar IAW, haz las unidades **1, 2, 5 y 7**: con eso entenderás cualquier `compose.yaml` de las prácticas.
