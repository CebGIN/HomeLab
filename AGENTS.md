# AGENTS.md — HomeLab Repository

## What this repo is

Documentation-only Obsidian vault for a Proxmox homelab. No code, no build system, no tests, no CI. All content is in **Spanish**.

## Structure

- `documentacion_proyecto_homelab.md` — Main index/hub document
- `docs/` — Specialized docs:
  - `01_contenedores_lxc.md` — LXC container specs and services
  - `02_redes_y_acceso.md` — Networking, Tailscale VPN, SSH
  - `03_plantilla_credenciales.md` — Credentials template (keep empty!)
  - `04_rescate_y_migracion.md` — Data migration case study
  - `changelog.md` — Project change history

## Rules for editing

- **Never populate `03_plantilla_credenciales.md` with real credentials.** It is a template only.
- All prose is Spanish. Keep new content in Spanish to match.
- The main doc (`documentacion_proyecto_homelab.md`) is the index. If you add a new doc in `docs/`, link it from the main doc's section 5.
- The changelog uses `## [YYYY-MM-DD] - Title` format with `### Añadido` / `### Cambios` / `### Correciones` subsections.

## Key facts about the homelab

- Host: Proxmox VE 9.1.1 on Dell Optiplex 3020 (i5-4570, 16 GB RAM), hostname `homelab`
- LXC 100 (192.168.1.98) — NAS: Samba + FileBrowser
- LXC 102 (192.168.1.100) — Minecraft via Crafty (port 8443) + Playit.gg tunnels
- Tailscale subnet route: `192.168.1.96/28` (must be approved in the Tailscale admin console after changes)
- Container DNS is pinned to `192.168.1.1` via `nameserver:` in `/etc/pve/lxc/*.conf`; containers cannot reach MagicDNS (`100.100.100.100`). New containers need `--nameserver 192.168.1.1`.
- IP forwarding is persisted in `/etc/sysctl.d/99-tailscale.conf`; PVE 9 ignores `/etc/sysctl.conf` at boot.

## Not a code project

There are no lint, typecheck, test, or build commands. The `.obsidian/` folder stores Obsidian app config — do not edit unless asked.
