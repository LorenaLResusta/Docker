---
title: "Glosario"
weight: 50
---

# Glosario

| Término | En una línea |
|---|---|
| **Contenedor** | Un proceso aislado que cree tener su propio sistema (ficheros, red, procesos), pero comparte el núcleo con el equipo |
| **Imagen** | La plantilla de solo lectura a partir de la que se crean contenedores: ficheros + instrucciones de arranque |
| **Capa** | Cada uno de los «pisos» de una imagen; se comparten entre imágenes y se guardan en caché |
| **Etiqueta** (*tag*) | El nombre de la versión de una imagen: `nginx:1.31`, `mariadb:11.8`, `alpine:latest` |
| **Registro** | Servidor que almacena imágenes: Docker Hub, GitHub Container Registry, uno propio |
| **Dockerfile** | El fichero de texto con los pasos para construir una imagen |
| **Volumen** | Almacenamiento gestionado por Docker que sobrevive cuando se borra el contenedor |
| **Montaje de carpeta** (*bind mount*) | Una carpeta del equipo que aparece dentro del contenedor |
| **Publicar un puerto** | Hacer que un puerto del contenedor sea accesible desde un puerto del equipo (`-p 8080:80`) |
| **Red** (*network*) | Una red virtual; en las redes creadas por ti los contenedores se encuentran por su nombre |
| **Docker Engine** | El servicio (`dockerd`) que crea y ejecuta los contenedores |
| **Docker Compose** | La herramienta que levanta varios contenedores relacionados a partir de un `compose.yaml` |
| **Servicio** (Compose) | Cada pieza de un `compose.yaml`: `web`, `db`… |
| **Variable de entorno** | Un ajuste que se pasa al contenedor al arrancar (`-e CLAVE=valor`) sin cambiar la imagen |
| **Punto de entrada** (*entrypoint*) | El programa que se ejecuta al arrancar el contenedor |
| ***Healthcheck*** | Una prueba periódica que dice si el servicio funciona de verdad, no solo si el proceso existe |
| **Multi-etapa** | `Dockerfile` con varias etapas: una para compilar y otra, pequeña, solo con el resultado |
| **OCI** | El estándar abierto de imágenes y contenedores: lo que construye Docker lo ejecutan Podman o Kubernetes |
| **Orquestador** | El sistema que reparte y vigila contenedores en varios servidores: Kubernetes |
