# Plan de restauración tras instalar Fedora

Este documento describe el proceso inverso al respaldo previo a la migración de la laptop `laptop-fedora` a Fedora: qué recuperar del repositorio **restic** alojado en el NAS, en qué orden y qué **no** está incluido en el respaldo.

> ⚠️ **Antes de formatear la laptop:** copia la contraseña de restic (`~/.config/restic/laptop-fedora.pass`) a tu gestor de contraseñas o a un medio físico. Si se pierde, el repositorio del NAS es irrecuperable.

---

## 1. Datos del respaldo

| Dato | Valor |
| --- | --- |
| Herramienta | `restic` (versión usada: 0.20.0) |
| Repositorio | `//192.168.1.98/nas-share/backups/restic-laptop-fedora` |
| Montaje en la laptop | `/run/user/1000/gvfs/smb-share:server=192.168.1.98,share=nas-share/backups/restic-laptop-fedora` |
| Contraseña | `~/.config/restic/laptop-fedora.pass` (respaldo cifrado; no está dentro del repo) |
| Snapshot principal | Etiqueta `pre-fedora-2026-12-15` (durante la ejecución se añadieron snapshots posteriores; usar `latest` o revisar `restic snapshots`) |
| Contenido aproximado | ~16,6 GiB de origen: documentos, credenciales, proyectos, conversaciones de OpenCode, partidas, ROMs faltantes en NAS, etc. |

### Montaje del NAS en Fedora

Opción sin `sudo` (GNOME/Files):

```bash
gio mount smb://192.168.1.98/nas-share/
ls "/run/user/1000/gvfs/smb-share:server=192.168.1.98,share=nas-share"
```

Opción con CIFS:

```bash
sudo dnf install -y cifs-utils restic
sudo mkdir -p /mnt/nas
# credentials.txt con usuario=... y password=... (chmod 600)
sudo mount -t cifs //192.168.1.98/nas-share /mnt/nas -o credentials=~/.smbcredentials,uid=$(id -u),gid=$(id -g),vers=3.0
```

Instalar restic en Fedora:

```bash
sudo dnf install -y restic
```

### Variables de trabajo

```bash
export RESTIC_REPOSITORY="/run/user/1000/gvfs/smb-share:server=192.168.1.98,share=nas-share/backups/restic-laptop-fedora"
# Ajusta la ruta si montaste en /mnt/nas
# export RESTIC_REPOSITORY="/mnt/nas/backups/restic-laptop-fedora"
export RESTIC_PASSWORD_FILE="$HOME/.config/restic/laptop-fedora.pass"
```

Si la contraseña no está en archivo, usar `RESTIC_PASSWORD` o introducirla con `read -s`.

### Verificar el repositorio antes de restaurar

```bash
restic snapshots
restic check
```

> **Aviso sobre el NAS:** el LXC 100 (`192.168.1.98`) usa un thin pool LVM en el host `homelab`. Antes de escribir mucho en el NAS, comprobar espacio desde `homelab`:
> ```bash
> ssh homelab "lvs -o lv_name,lv_size,data_percent pve/data"
> ```
> Si el thin pool supera ~95 %, liberar espacio o ampliarlo antes de restaurar; llenarlo al 100 % hace que ext4 remonte el LXC 100 en solo lectura.

---

## 2. Orden de restauración recomendado

No restaurar todo a ciegas sobre `/`: primero restaurar a un directorio temporal y luego copiar lo seleccionado.

```bash
mkdir -p /var/tmp/restauracion
restic restore latest --target /var/tmp/restauracion
```

Esto recrea la estructura original bajo `/var/tmp/restauracion/`:

- `/var/tmp/restauracion/home/user/...`
- `/var/tmp/restauracion/tmp/opencode/opencode-backup/opencode.db`
- `/var/tmp/restauracion/tmp/opencode/roms-extra/ROMs/...`

También se puede restaurar solo una ruta:

```bash
restic restore latest --target /var/tmp/restauracion --include /home/user/.ssh
restic ls latest | less
```

### Fase A — Credenciales y configuración crítica

Recuperar primero y revisar permisos:

```bash
rsync -a /var/tmp/restauracion/home/user/.ssh/ ~/.ssh/
rsync -a /var/tmp/restauracion/home/user/.gnupg/ ~/.gnupg/
rsync -a /var/tmp/restauracion/home/user/.local/share/keyrings/ ~/.local/share/keyrings/
rsync -a /var/tmp/restauracion/home/user/.pki/ ~/.pki/
rsync -a /var/tmp/restauracion/home/user/.config/gh/ ~/.config/gh/
rsync -a /var/tmp/restauracion/home/user/.docker/config.json ~/.docker/
rsync -a /var/tmp/restauracion/home/user/.local/share/opencode/auth.json ~/.local/share/opencode/
rsync -a /var/tmp/restauracion/home/user/Documentos/github-recovery-codes.txt ~/Documentos/
rsync -a /var/tmp/restauracion/home/user/Descargas/prod.keys ~/Descargas/

chmod 700 ~/.ssh ~/.gnupg
chmod 600 ~/.ssh/id_* ~/.ssh/*_key ~/.ssh/homelab_server ~/.ssh/crafty_server \
          ~/.ssh/laptop_opencode ~/.ssh/campre_test_key \
          ~/.ssh/sshd_host_ed25519 ~/.ssh/known_hosts 2>/dev/null || true
chmod 700 ~/.local/share/keyrings
chmod 600 ~/.local/share/opencode/auth.json ~/.docker/config.json \
          ~/Descargas/prod.keys ~/Documentos/github-recovery-codes.txt 2>/dev/null || true
```

El **keyring de GNOME** (`~/.local/share/keyrings`) está cifrado con la contraseña de login anterior. Si en Fedora usas otra contraseña, al desbloquearlo pedirá la contraseña antigua; si no la recuerdas, habrá que crear uno nuevo y volver a iniciar sesión en las apps.

Restaurar también ajustes de escritorio/editor:

- `~/.config/dconf`, `~/.config/gtk-3.0`, `~/.config/gtk-4.0`, `~/.config/nautilus`, `~/.config/evolution`, `~/.config/systemd/user`
- `~/.config/obsidian`, `~/.config/godot`, `~/.config/libreoffice`
- `~/.config/Code/User` (sin `workspaceStorage`; incluye `settings.json`, `globalStorage` y `History`)
- `~/.local/share/applications`, `~/.local/share/nautilus`
- `~/.gitconfig`, `~/.bashrc`, `~/.profile`, `~/.bash_history`

> `~/.bash_history` puede contener secretos; revísalo antes de reutilizarlo en un equipo nuevo.

### Fase B — Documentos personales y proyectos

Restaurar desde `/var/tmp/restauracion/home/user/Documentos/`:

- `~/.secret/` (diario y contextos personales)
- `Obsidian Vault/` y `Projects/HomeLab/` (o clonar el repo privado `git@github.com:CebGIN/HomeLab.git`)
- `Estudios/`, `URU/`, `LUZ/`, `TLOZ/`, `Papeles/`, `Boni/`, `Tablas.txt`
- `Code/`, `Projects/`, `Godot/`, `Exploración/`, `Regalo/`
- `Backups/PhoneSaver/`, `Arduino/` (los sketches están en `~/Arduino/`), `clase-redes/`, `pt/`, `tests/`
- `Descargas/` (solo archivos personales: CV, certificados, PDFs, tareas)
- `~/.var/app/org.gnome.SoundRecorder/data/`

Restaurar también carpetas de la home:

- `~/Imágenes/`, `~/Música/`, `~/Escritorio/`, `~/tools/`

Los proyectos que se subieron a GitHub pueden recuperarse con `git clone`; para los repos locales sin remoto y los cambios que quedaron sin subir, restaurar la carpeta completa desde el respaldo (incluye `.git`).

Tras restaurar repos:

```bash
gh auth status                # si no, gh auth login
# Revisar estado de cada repo y configuración de git
git config --global --list
```

### Fase C — Navegadores

Los perfiles de navegador se restauran en la ruta del **perfil nuevo** de Fedora, no arrastrando rutas de Snap/Ubuntu tal cual:

- **Firefox**: en Fedora suele ser paquete RPM o Flatpak. Abrir Firefox, crear/identificar el perfil nuevo (`about:profiles`), cerrar Firefox y copiar desde `/var/tmp/restauracion/home/user/snap/firefox/common/.mozilla/firefox/8w03k9un.default/` los archivos:
  `logins.json`, `key4.db`, `places.sqlite`, `cookies.sqlite`, `prefs.js`, `bookmarkbackups/`, `favicons.sqlite`.
  No hace falta copiar `storage/`, `extensions/`, `cache2/` ni `minidumps/` (no están en el respaldo).
- **Brave (Flatpak)**: restaurar en `~/.var/app/com.brave.Browser/config/BraveSoftware/Brave-Browser/` (sobre todo `Default/`) tras instalar Brave vía Flatpak o Flathub. Excluye cachés (`Cache`, `Code Cache`, `GPUCache`, etc.).

### Fase D — Conversaciones de OpenCode

El respaldo incluye una copia consistente de `opencode.db` y `auth.json`:

```bash
mkdir -p ~/.local/share/opencode
cp /var/tmp/restauracion/tmp/opencode/opencode-backup/opencode.db ~/.local/share/opencode/opencode.db
chmod 600 ~/.local/share/opencode/opencode.db
cp /var/tmp/restauracion/home/user/.local/share/opencode/auth.json ~/.local/share/opencode/auth.json
chmod 600 ~/.local/share/opencode/auth.json

python3 - <<'EOF'
import sqlite3, os
p = os.path.expanduser("~/.local/share/opencode/opencode.db")
c = sqlite3.connect(p)
print("integrity:", c.execute("pragma integrity_check").fetchone()[0])
print("sesiones:", c.execute("select count(*) from session").fetchone()[0])
EOF
```

Se esperan aproximadamente **318 sesiones** y **14 088 mensajes**. La base contiene credenciales de proveedores de OpenCode; mantenerla protegida.

### Fase E — Partidas guardadas y emuladores

- **Modrinth**: restaurar los directorios `saves/` de cada perfil desde
  `/var/tmp/restauracion/home/user/.var/app/com.modrinth.ModrinthApp/data/ModrinthApp/profiles/*/saves`
  en la nueva instalación de Modrinth (los mods se vuelven a descargar).
- **Wine**: se restauró `~/.wine` sin `drive_c/windows`; recrear el prefijo si hace falta y copiar `drive_c/users/...` y `Program Files` para conservar partidas/configuración.
- **Ryujinx**: restaurar `~/.config/Ryujinx/bis/user/save` (partidas) y `~/.config/Ryujinx/system` (claves). El firmware del sistema (`bis/system`) no está respaldado y hay que reinstalarlo.
- **Eden**: restaurar `~/.local/share/eden/nand/user/save` y `~/.local/share/eden/sdmc`; el firmware (`nand/system`) no está respaldado.
- **Cemu**: restaurar `~/.local/share/Cemu/`.
- **Klei**: restaurar `~/.klei/`.
- **ROMs**: las que ya estaban en `/mnt/shared/ROMs` del NAS no están duplicadas en restic; recuperarlas copiándolas del NAS. Las que faltaban en el NAS se restauran desde:
  ```bash
  rsync -a /var/tmp/restauracion/tmp/opencode/roms-extra/ROMs/ ~/Documentos/ROMs/
  ```
  Incluye `Tomodachi Life`, `MarioPartySuperstars`, `WiiU/The Legend of Zelda The Wind Waker HD`, `setup/prod.keys` y `setup/Firmware.22.0.0.zip`.
- **Steam**: no respaldado; volver a descargar los juegos desde Steam. Las partidas se recuperan de Steam Cloud.

### Fase F — Otros datos personales

- `~/Documentos/Projects/Grabación/` y `~/Documentos/Projects/Musica/`
- `~/.var/app/org.gnome.SoundRecorder/data/` (notas de voz)
- `~/Imágenes/`, `~/Música/`, `~/Escritorio/`, `~/tools/`, `~/tests/`

---

## 3. Qué NO está en el respaldo (reinstalar o volver a descargar)

No buscar en restic lo siguiente; se excluyó conscientemente:

- `~/tmp/getback/` (tar de fotos/vídeos del móvil; ya está en otro medio)
- `~/Vídeos/`
- Configuración de **Antigravity** (`~/.config/Antigravity*` y su `globalStorage`)
- **Steam**: `steamapps` completos, `userdata` y `compatdata` (juegos y partidas vía Steam Cloud)
- `~/.wine/drive_c/windows`
- Caché de la extensión Markdown PDF (`~/.config/Code/User/globalStorage/yzane.markdown-pdf`)
- Firmware de Switch en `Ryujinx/bis/system` y `eden/nand/system`
- `~/Documentos/URU/5to Trimestre/Ciberseguridad/LabCracker/patch_workspace/image.tar` (archivo root, no legible)
- ROMs ya presentes en el NAS, ISOs, apps/AppImages, builds, `node_modules`, `.godot`, `dist`, cachés, toolchains, snap/flatpak, Waydroid
- Repos git limpios con remoto (se pueden clonar) y `HomeLab` (clonar del repo privado)

---

## 4. Verificación posterior

1. `restic check` sobre el repositorio del NAS.
2. `ssh -T git@github.com` y `gh auth status`.
3. Probar `ssh homelab` y `ssh crafty` con las llaves restauradas.
4. `git status` en los repos restaurados; confirmar que las ramas y remotos son correctos.
5. Abrir Firefox/Brave y comprobar marcadores y contraseñas (con el keyring desbloqueado).
6. Abrir OpenCode y comprobar que aparecen las sesiones restauradas.
7. Revisar permisos de `~/.ssh`, `~/.gnupg`, keyrings, `opencode.db` y `prod.keys`.
8. Cuando todo esté verificado, borrar `/var/tmp/restauracion` para no dejar copias de credenciales temporales.
