# Historial de Cambios (Changelog)

Este documento registra la evolución del proyecto Homelab, incluyendo nuevas funcionalidades, cambios de arquitectura y resolución de problemas.


---
## [2026-12-16] - Eliminación de contenedores de IA
### Cambios
- **Contenedores eliminados de Proxmox:** Se eliminaron los LXC 101 (`ollama-server`, Ollama API), 103 (`inference-engine`, Llama.cpp API) y 104 (`assistant`, EducaBot con Cactus Needle), junto con sus servicios y datos asociados.
- **Documentación actualizada:** Retirados los tres contenedores del inventario y de los documentos de contenedores, redes/SSH y plan de restauración. El inventario activo queda formado por los LXC 100 (`almacenamiento`) y 102 (`mc-crafty`).
- **Espacio liberado:** La memoria y el almacenamiento asignados a los contenedores de IA quedan disponibles para el host.

---
## [2026-12-15] - Respaldo previo a Fedora y plan de restauración
### Añadido
- **Respaldo restic en el NAS:** Repositorio cifrado en `//192.168.1.98/nas-share/backups/restic-laptop-fedora` con snapshot etiquetado `pre-fedora-2026-12-15` (documentos personales, credenciales, configuración, proyectos, conversaciones de OpenCode y partidas guardadas).
- **Plan de restauración:** Nuevo documento [Restauración tras instalar Fedora](05_restauracion_fedora.md) con el proceso inverso: montaje del NAS, verificación del repo, orden de recuperación y exclusiones.
- **Documentación en GitHub:** Repositorio privado `CebGIN/HomeLab` para esta documentación.

### Cambios
- **Problema conocido en LXC 100:** El thin pool LVM `pve/data` llegó al 100 %, provocando que ext4 del LXC 100 (almacenamiento) se remontara en solo lectura. Se amplió el thin pool +16 GB, se ejecutó `fsck` sobre `vm-100-disk-0`, se reinició el contenedor y se ejecutó `fstrim` desde el host para recuperar espacio.

---
## [2026-11-04] - Corrección del DNS de contenedores con Tailscale
### Correciones
- **DNS de los LXC (100–104):** Fijado `nameserver: 192.168.1.1` en la configuración de cada contenedor (`pct set <id> --nameserver 192.168.1.1`). Proxmox heredaba el `/etc/resolv.conf` del host, que con Tailscale apunta a MagicDNS (`100.100.100.100`) y es inalcanzable desde los contenedores; por eso fallaba la resolución DNS y el acceso a internet.
- **IP forwarding persistente:** Añadido `/etc/sysctl.d/99-tailscale.conf` con `net.ipv4.ip_forward = 1` y `net.ipv6.conf.all.forwarding = 1`. En Proxmox VE 9 las líneas de `/etc/sysctl.conf` no se aplican al arranque, lo que dejaba el subnet routing inoperativo.
- **Ruta anunciada:** Corregida de `192.168.1.112/29` a `192.168.1.96/28` con `tailscale set --advertise-routes=192.168.1.96/28`, para que cubra las IPs reales de los contenedores (`192.168.1.98–102`).

### Notas
- La ruta `192.168.1.96/28` quedó aprobada y activa; `tailscale status --json` la muestra en `Self.PrimaryRoutes` y en `Self.AllowedIPs`.
- Verificado desde LXC 100, 101 y 102: resolución DNS y HTTPS funcionando con Tailscale activo.

---
## [2026-09-23] - Acceso SSH al host homelab
### Añadido
- **SSH con llaves:** Configurado acceso root por clave pública (ed25519 `homelab_server`, sin passphrase) desde la laptop `laptop-fedora`. Alias rápido: `ssh homelab` vía `~/.ssh/config`.
- **Endurecimiento de sshd:** Drop-in `/etc/ssh/sshd_config.d/99-hardening.conf` deshabilitando `PasswordAuthentication` y fijando `PermitRootLogin prohibit-password`. El servidor solo acepta el método publickey.
- Documentado el acceso SSH en `docs/02_redes_y_acceso.md`.

---

## [2026-09-05] - Creación de LXC 104 (assistant)
### Añadido
- **Contenedor LXC 104:** Creación de un nuevo contenedor Debian 12 (`assistant`) con IP `192.168.1.102/24`, configurado con 4 Cores, 512 MB RAM y 8 GB de almacenamiento.
- **Acceso SSH:** Configurado acceso root por llave pública (ed25519 `assistant_server`) desde la laptop `laptop-fedora`. Alias rápido: `ssh assistant` vía `~/.ssh/config`.
- **Endurecimiento de sshd:** Drop-in `/etc/ssh/sshd_config.d/99-hardening.conf` deshabilitando `PasswordAuthentication` y fijando `PermitRootLogin prohibit-password`. El servidor solo acepta el método publickey.

---

## [2026-08-24] - Acceso SSH al contenedor mc-crafty (LXC 102)
### Añadido
- **SSH con llaves:** Configurado acceso root por clave pública (ed25519 `crafty_server`, sin passphrase) desde la laptop `laptop-fedora`. Alias rápido: `ssh crafty` vía `~/.ssh/config`.
- **Endurecimiento de sshd:** Drop-in `/etc/ssh/sshd_config.d/99-hardening.conf` deshabilitando `PasswordAuthentication` y fijando `PermitRootLogin prohibit-password`. El servidor ahora solo acepta el método publickey.

### Correciones
- Actualizada la tabla de IPs del documento índice (`192.168.1.98 ~ 101`) que estaba desactualizada respecto al reajuste del 2026-06-04.
- Documentado el acceso SSH en `docs/02_redes_y_acceso.md`.

### Notas
- El nodo `homelab` se reinició tras un corte eléctrico; todos los servicios levantaron correctamente.
- Diagnóstico: el login de root por contraseña siempre estuvo bloqueado por SSH (`PermitRootLogin without-password` de la imagen base), aunque la contraseña funcione en consola local.

---
## [2026-06-27] - Optimización de FileBrowser y Corrección de Acceso Samba
### Cambios
- **Ajuste de Raíz Global en FileBrowser y Samba (LXC 100):** Se modificó la configuración del servidor de FileBrowser (`--root /mnt/shared/`) para forzar que todo el sistema y todos los usuarios tengan como raíz absoluta el directorio compartido, solucionando el filtrado laxo del parámetro de entorno previo, así mismo se ajusto nas-share en Samba a la misma ruta '/mnt/shared'.

---
## [2026-06-04] - Reajuste de IPs en los contenedores
### Cambios
- Movidas todas las direcciones IP de los contenedores del bloque 192.168.1.115 ~ 192.168.1.118 al 192.168.1.98 ~ 192.168.1.101+
- Actualización de las rutas anunciadas en Tailscale para exponer un solo bloque   (`192.168.1.96/28`) tailscale up --advertise-routes=192.168.1.96/28.

---

## [2026-05-31] - Despliegue de Motor de Inferencia Nativo (Llama.cpp)
### Añadido
- **Motor de Inferencia Nativo (LXC 103):** Creación del contenedor Debian 12 (`inference-engine`) con IP `192.168.1.118/24`, configurado con 4 Cores, 12 GiB de RAM y 50 GB SSD.
- **Optimización de Aislamiento:** Habilitación de `Nesting=1` para resolver fallos de seguridad de namespaces en `systemd-logind` y `systemd-networkd`.
- **Compilación Nativa de Llama.cpp:** Compilado desde código fuente optimizado para la arquitectura Haswell (`-march=native`), habilitando instrucciones AVX2 y FMA en el procesador Intel Core i5-4570.
- **Servicio Systemd Headless (`llama-server.service`):** Configurado para ejecutarse de forma persistente con parámetros de optimización clave: `--no-webui` (modo pure headless), afinidad de un hilo por núcleo físico (`-t 4`) y límite de KV Cache a 2048 tokens (`-c 2048`) para evitar el desborde de memoria y el OOM-Killer.
- **Gestión de Modelos con cliente `hf`:** Implementación de descargas directas de Hugging Face. Modelos en uso: `llama-3.2-3b-instruct-q4_k_m.gguf` (Prompt: 39.6 t/s, Gen: 8.5 t/s) y `gemma-4-E4B-it-Q4_K_M.gguf` (Prompt: 26.0 t/s, Gen: 5.6 t/s).
- **Integración LAN:** Exposición y validación de la API compatible con OpenAI en el puerto 8080. Integrado exitosamente con la extensión de navegador **Page Assist** de la laptop `laptop-fedora` (`http://192.168.1.118:8080/v1`).
- **Continuidad:** Mantenimiento intacto y activo del LXC 101 (`ollama-server`) durante el despliegue.

---

## [2026-05-30] - Rescate de Datos y Migración
### Añadido
- **Migración de Multimedia:** Rescate de **34,045 archivos** (fotos y videos) desde una netbook Samsung N150 Plus (Windows 7 Starter) al LXC 100 (`almacenamiento`).
- **Script de Organización (`organizador_fotos.py`):** Script automatizado en Python que procesa archivos multimedia, lee metadatos EXIF (`DateTimeOriginal`) y clasifica de manera cronológica (`AAAA/MM-NombreMes`). Cuenta con fallback a fecha de modificación (`st_mtime`) y detección inteligente de duplicados por nombre y tamaño.
- **Puntos de montaje temporales:** Configuración temporal de montajes compartidos vía CIFS 2.0 y *Bind Mounts* en Proxmox/LXC 100 para optimizar el uso de recursos de la laptop vieja.
- Nueva documentación especializada sobre el rescate en `docs/04_rescate_y_migracion.md`.

---

## [2026-05-13] - Reestructuración y Auditoría
### Añadido
- Creación de carpeta `docs/` para documentación modular.
- Nuevo archivo `docs/01_contenedores_lxc.md` con especificaciones técnicas detalladas.
- Nuevo archivo `docs/02_redes_y_acceso.md` explicando la topología de red y configuración de Tailscale.
- Nuevo archivo `docs/03_plantilla_credenciales.md` para gestión segura de claves.
- Este archivo de `docs/changelog.md`.

### Cambios
- Rediseño del documento principal `documentacion_proyecto_homelab.md` como un índice/hub central.
- Actualización de la política de gestión de RAM (aclarando el uso de sobre-asignación y apagado de servicios).
- Inclusión del ID `102` para el contenedor de Minecraft en la documentación.
- Actualización de las rutas anunciadas en Tailscale para incluir el servidor de IA (`192.168.1.116`).

### Correciones
- Documentación del "Workaround" para el conflicto de DNS entre Tailscale y la red LAN local.

---

## [2026-05-13] - Optimización de Infraestructura de IA
### Cambios
- **Arquitectura Headless:** Se decidió eliminar el despliegue planeado de Open WebUI en el servidor para ahorrar recursos críticos (CPU/RAM).
- El servidor de IA (LXC 101) ahora funciona exclusivamente como motor de inferencia (API), delegando la interfaz a clientes externos.

---

## [2026-05-12] - Implementación de IA y VPN
### Añadido
- **Servidor de IA (LXC 101):** Instalación de Ollama en un contenedor Ubuntu Noble.
- Configuración de modelos iniciales (ej. `llama3.2:1b`) y exposición de la API en el puerto `11434`.
- **VPN Tailscale:** Configuración del host `homelab` como Subnet Router para permitir acceso remoto seguro a los contenedores sin abrir puertos en el router físico.
- Habilitación de IP Forwarding en el host Proxmox.

### Correciones
- Resolución de conflictos iniciales de red entre Tailscale y el bridge `vmbr0`.

---

## [2026-05-12] - Servidor de Juegos
### Añadido
- **Minecraft Server (LXC 102):** Despliegue de un contenedor Ubuntu Noble dedicado a juegos.
- Instalación de **Crafty Controller** para la gestión web de instancias de Minecraft.
- Configuración de túneles con **Playit.gg** para permitir el acceso público a los puertos `25565` (Juego) y `3328` (Voz) sin comprometer la seguridad de la red local.

---

## [2026-05-11 y anteriores] - Cimientos del Proyecto
### Añadido
- Instalación de Proxmox Virtual Environment 9.1.1 en hardware Dell Optiplex.
- Creación del **LXC 100 (Almacenamiento)** como NAS principal.
- Configuración de **Samba** para acceso desde exploradores de archivos (Gnome/Android).
- Instalación de **FileBrowser** para acceso web a archivos.
- Configuración de red base y direccionamiento IP estático para la infraestructura.
