# HomeLab — personal server & network notes

Documentation-only repo for my home server: a **Proxmox VE** host running Debian/Ubuntu LXC containers for storage, a Minecraft server and local AI experiments. All personal identifiers, credentials and real network addresses have been redacted.

> **Español:** documentación de mi servidor casero sobre Proxmox VE: contenedores LXC para almacenamiento/NAS, servidor de Minecraft y experimentos de IA local. Datos personales, credenciales y direcciones reales están redactados.

## What is inside

- [Project overview](documentacion_proyecto_homelab.md) — hardware, architecture and service inventory.
- [LXC containers](docs/01_contenedores_lxc.md) — container roles, resources and disks.
- [Network & remote access](docs/02_redes_y_acceso.md) — LAN layout, Tailscale subnet router, SSH hardening.
- [Credentials template](docs/03_plantilla_credenciales.md) — empty template (real secrets live outside the repo).
- [Rescue & migration](docs/04_rescate_y_migracion.md) — old laptop backup plan.
- [Fedora restore plan](docs/05_restauracion_fedora.md) — restoring the restic backup on a new laptop.
- [Changelog](docs/changelog.md) — dated operational history.

## Highlights

- Migrated and chronologically organized **34,045 media files** from an old netbook (Windows 7) to the NAS: 22,226 in the first pass + 11,819 in a second pass, 18,711 duplicates skipped, **0 errors**.
- Automated EXIF-based sorting (`YYYY/MM-MonthName`) with `st_mtime` fallback in Python/PIL.
- Hardened SSH (keys only), remote access via Tailscale subnet router, Samba/FileBrowser shares and encrypted restic backups (~16.6 GiB).
- Documented every decision and incident in an Obsidian-style vault.

## License

MIT (documentation).
