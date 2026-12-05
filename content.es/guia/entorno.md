---
title: "Preparar el entorno"
weight: 20
bookToc: true
---

# Preparar el entorno

Necesitas **un ordenador donde puedas ser administrador** y unos 20 GB libres. Hay tres caminos; el recomendado para el curso es el primero, porque es lo que encontrarás en los servidores y en las asignaturas.

| Opción | Para quién | Ventajas | Inconvenientes |
|---|---|---|---|
| **Debian 13 en una máquina virtual** (VirtualBox, Proxmox) | Recomendada | Igual que un servidor real; si algo se rompe, restauras una instantánea | Hay que crear la máquina virtual |
| Docker Desktop en Windows o macOS | Si no puedes usar una máquina virtual | Instalación con un clic | Funciona dentro de una máquina virtual oculta; algunas rutas y redes se comportan distinto |
| Linux nativo (Debian, Ubuntu…) | Si ya usas Linux | Sin capas intermedias | Si rompes algo, lo rompes en tu equipo |

## Opción recomendada: Debian 13 en una máquina virtual

| Parámetro | Valor |
|---|---|
| Sistema | Debian 13 «trixie», instalación mínima con servidor SSH |
| Recursos | 2 CPU · 4 GB de RAM · disco de 30 GB |
| Red | NAT (y, si quieres entrar desde tu equipo, un segundo adaptador «solo anfitrión») |
| Nombre | `docker-lab` |

### Instalar Docker Engine desde el repositorio oficial

Debian trae un paquete `docker.io`, pero suele ir varias versiones por detrás. Instala el de Docker:

```bash
sudo apt update
sudo apt install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/debian $(. /etc/os-release && echo "$VERSION_CODENAME") stable" \
  | sudo tee /etc/apt/sources.list.d/docker.list
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

### Usar Docker sin `sudo`

```bash
sudo usermod -aG docker "$USER"
```

**Cierra la sesión y vuelve a entrar** (o reinicia). Después comprueba:

```bash
docker version
docker compose version
docker run --rm hello-world
```

```text
Hello from Docker!
This message shows that your installation appears to be working correctly.
```

> [!CAUTION]
> Pertenecer al grupo `docker` equivale a ser **administrador** de la máquina: con Docker se puede montar cualquier carpeta del sistema dentro de un contenedor. En tu máquina de prácticas está bien; en un servidor compartido, solo para administradores.

> [!TIP]
> Haz una **instantánea** de la máquina virtual ahora («Docker instalado»). Si en alguna unidad lo enredas todo, vuelves a este punto en segundos.

## Opción Windows o macOS: Docker Desktop

1. Descarga Docker Desktop desde la web oficial de Docker e instálalo. En Windows, acepta usar **WSL 2**.
2. Ábrelo y espera a que el icono de la ballena diga *Engine running*.
3. Abre una terminal (PowerShell, Terminal de Windows o Terminal de macOS) y ejecuta `docker run --rm hello-world`.

> [!NOTE]
> Las órdenes del curso funcionan igual en Docker Desktop. Las diferencias aparecen al montar carpetas (`-v`): en Windows, trabaja dentro de WSL (`\\wsl$\...`) y no en `C:\`, porque es mucho más rápido.

## Editor

Cualquier editor sirve. Si usas **VS Code**, instala las extensiones **Docker** (o *Container Tools*) y **Remote - SSH** para editar los ficheros de `docker-lab` desde tu equipo.
