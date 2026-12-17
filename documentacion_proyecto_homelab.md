# Proyecto Homelab: Nube Privada y Almacenamiento en Red

Este documento central funciona como índice para la configuración técnica, los pasos realizados y el estado actual del servidor doméstico montado sobre Proxmox.

---

## 1. Intención del Proyecto
Transformar una PC de oficina antigua en un servidor centralizado (Homelab) para:
* Liberar espacio de la laptop principal mediante almacenamiento en red (NAS).
* Tener acceso multiplataforma a archivos (Web y Explorador de archivos).
* Experimentar con el despliegue de servicios (Minecraft, monitoreo).
* Aprender sobre virtualización y redes.

---

## 2. Hardware y Entorno (Host)
* **Nombre del Nodo (Hostname):** `homelab`
* **Sistema Operativo:** Proxmox Virtual Environment 9.1.1
* **Hardware:** DELL OPTIPLEX 3020 con procesador 4 x Intel(R) Core(TM) i5-4570 CPU @ 3.20GHz (1 Socket).
* **Almacenamiento Local:** ~500 GB (Sata SSD).
* **Memoria instalada:** 2 x 8 GB DDR3 (16 GB Total).
* **IP Estática de Gestión:** `192.168.1.114`
* **Gateway / DNS:** `192.168.1.1`

---

## 3. Roadmap del Proyecto
- [x] **Fase 1: Infraestructura Base.** Instalación de Proxmox y configuración de red.
- [x] **Fase 2: Almacenamiento.** Creación de contenedor LXC, FileBrowser y Samba.
- [x] **Fase 3: Integración.** Acceso desde Laptop (Linux/Gnome) y Celular (Android/Solid Explorer).
- [x] **Fase 4: Expansión.** Servidor de Minecraft y acceso remoto (Playit.gg).
- [x] **Fase 5: Seguridad y Monitoreo.** Configuración de VPN adicional (Tailscale) y paneles de métricas.
- [x] **Fase 6: Inteligencia Artificial y Automatización (retirada el 2026-12-16).** Se desplegaron Ollama, Llama.cpp y assistant; los contenedores correspondientes (LXC 101, 103 y 104) fueron eliminados el 2026-12-16.

---

## 4. Inventario de Contenedores y Recursos

> **Nota sobre el uso de RAM:** La memoria RAM total del host es de 16 GB. Los contenedores pueden sumar más memoria asignada en su configuración, pero **no todos los contenedores se mantienen encendidos simultáneamente**. La memoria se reasigna activando o desactivando servicios según la necesidad del momento.

| ID  | Nombre / Hostname | IP Local         | Servicios Principales   | Documentación Detallada                                                            |
| --- | ----------------- | ---------------- | ----------------------- | ---------------------------------------------------------------------------------- |
| 100 | almacenamiento    | 192.168.1.98/24  | Samba, FileBrowser      | [Ver Detalles](docs/01_contenedores_lxc.md#lxc-100-almacenamiento)                 |
| 102 | mc-crafty         | 192.168.1.100/24 | Crafty, Minecraft       | [Ver Detalles](docs/01_contenedores_lxc.md#lxc-102-servidor-de-juegos-minecraft)   |

**Contenedores retirados (2026-12-16):** los LXC 101 (`ollama-server`), 103 (`inference-engine`) y 104 (`assistant`), relacionados con inteligencia artificial, fueron eliminados de Proxmox.

**Backups:** Actualmente no se ha configurado ninguna estrategia de backup automático ni snapshots de los contenedores. Es una tarea pendiente.

---

## 5. Documentación Especializada

Para mantener la organización del proyecto a medida que crece, la información detallada se ha dividido en los siguientes archivos:

* 📦 **[Contenedores y Servicios](docs/01_contenedores_lxc.md):** Especificaciones de hardware, configuración y servicios de cada contenedor.
* 🌐 **[Redes, VPN y Acceso Remoto](docs/02_redes_y_acceso.md):** Configuración de Tailscale, reglas de ruteo, IPs y puertos.
* 🔐 **[Plantilla de Credenciales](docs/03_plantilla_credenciales.md):** Formato para registrar claves de forma segura separadas de la parte técnica.
* 💾 **[Rescate y Migración de Datos](docs/04_rescate_y_migracion.md):** Historial técnico de la migración de archivos de la Netbook Samsung N150 Plus al LXC 100.
* 🧳 **[Restauración tras instalar Fedora](docs/05_restauracion_fedora.md):** Plan para recuperar el respaldo restic del NAS en la laptop con Fedora: orden de restauración, credenciales, navegadores, OpenCode, partidas y qué no está incluido.

---

## 6. Problemas Conocidos y Resueltos

* **Conflicto Tailscale vs LAN (resuelto el 2026-11-04):** al activar Tailscale, los contenedores perdían el acceso a internet. La causa era que Proxmox copiaba el `/etc/resolv.conf` del host a cada LXC y este apuntaba a MagicDNS (`100.100.100.100`), una dirección inalcanzable desde los contenedores. Se fijó el DNS de todos los LXC a `192.168.1.1` mediante `pct set <id> --nameserver 192.168.1.1`, se hizo persistente el IP forwarding en `/etc/sysctl.d/99-tailscale.conf` y se corrigió la ruta anunciada a `192.168.1.96/28`. Detalles en [Redes, VPN y Acceso Remoto](docs/02_redes_y_acceso.md#2-acceso-remoto-con-tailscale-subnet-routing).
    * La ruta `192.168.1.96/28` quedó aprobada y activa. Si se vuelve a cambiar, debe aprobarse de nuevo en el panel de administración de Tailscale (`Machines` → `homelab` → `Edit route settings`).

---

## 7. Historial de Cambios (Changelog)

Consulta el registro detallado de la evolución del proyecto en:
👉 **[Historial de Cambios (Changelog)](docs/changelog.md)**

