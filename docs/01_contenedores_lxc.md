# Contenedores LXC y Servicios

Este documento detalla la configuración técnica y los servicios de cada contenedor (LXC) ejecutado en el nodo de Proxmox.

---

## LXC 100: Almacenamiento

Contenedor especializado para gestionar los archivos y la nube privada (NAS).

* **ID del Contenedor:** `100`
* **Hostname:** `almacenamiento`
* **SO:** Debian 12 (Standard Template)
* **Recursos Asignados:** 1 Core | 512 MB RAM | 512 MB Swap | 256 GB Disco (Rootfs)
* **IP Estática:** `192.168.1.98/24` (Gateway: `192.168.1.1`)

### Servicios

#### A. FileBrowser (Nube Web)
* **Acceso:** `http://192.168.1.98:8080`
* **Instalación:** Vía script oficial.
* **Persistencia:** Creado como servicio de sistema en `/etc/systemd/system/filebrowser.service`.
* **Comandos Clave:**
  * `systemctl enable --now filebrowser.service` (Inicio automático)
  * `filebrowser config set --address 0.0.0.0` (Permite peticiones externas)

#### B. Samba (SMB/CIFS)
* **Recurso Compartido:** `nas-share`
* **Ruta Compartida:** `/root` (Mapeado al disco grande de 256GB).
* **Integración y Acceso:**
  * **Laptop:** Montado en el gestor Gnome (Nautilus) vía `smb://192.168.1.98/nas-share`
  * **Móvil:** Acceso vía Solid Explorer en Android.

#### C. Script de Organización y Rescate (Python)
* **Ruta del Script:** `/root/organizador_fotos.py`
* **Descripción:** Script idempotente y tolerante a fallos para clasificar cronológicamente fotos y videos (usando EXIF y metadatos del sistema de archivos) hacia `/root/fotos_recuperadas/`.
* **Dependencias:** Instalación de `python3-pip` y `python3-pil` para la extracción de cabeceras EXIF.
* **Documentación Completa:** Ver detalles en [Rescate y Migración de Datos](04_rescate_y_migracion.md).

---

## LXC 102: Servidor de Juegos (Minecraft)

Contenedor dedicado al alojamiento de servidores de Minecraft gestionados mediante una interfaz web cómoda.

* **ID del Contenedor:** `102`
* **Hostname:** `mc-crafty`
* **SO:** Ubuntu 24.04 LTS (Noble Numbat)
* **Recursos Asignados:** 3 Cores | 6 GiB RAM | 60 GB Disco
* **IP Estática:** `192.168.1.100/24` (Gateway: `192.168.1.1`)

### Servicios

#### A. Crafty Controller (Panel Web)
Administrador de servidores de Minecraft.
* **Acceso HTTPS:** `https://192.168.1.100:8443`
* **Puerto del Panel:** `8443`

#### B. Playit.gg (Túneles)
Exposición de puertos hacia internet sin abrir la red local.
* **Túnel Minecraft (TCP):** Redirige el puerto local `25565`.
* **Túnel Voice Chat (UDP):** Redirige el puerto local `3328` para chat in-game (Simple Voice Chat).

---

> **Nota:** Los LXC 101 (`ollama-server`), 103 (`inference-engine`) y 104 (`assistant`), dedicados a inteligencia artificial, fueron eliminados de Proxmox el 2026-12-16. Su documentación se conserva en el historial de cambios (`changelog.md`).

