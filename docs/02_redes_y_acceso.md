# Redes, VPN y Acceso Remoto

Este documento explica cómo están conectados los servicios en el servidor y cómo se accede a ellos tanto en red local como desde el exterior.

---

## 1. Topología de Red Local (LAN)

Todos los contenedores están conectados al puente de red (`vmbr0`) configurado en Proxmox. Esto significa que funcionan como si estuvieran conectados directamente al router de tu casa. 
* Tienen IPs en el mismo rango (`192.168.1.xxx`).
* Responden al Gateway principal (`192.168.1.1`).

---

## 2. Acceso Remoto con Tailscale (Subnet Routing)

Para poder acceder a los servicios (archivos, panel de minecraft) desde cualquier lugar sin abrir puertos en el router físico, se configuró Tailscale.

### El Rol de los Contenedores vs el Nodo Host
**Concepto Importante:** Los contenedores en sí mismos **no tienen instalado Tailscale ni tienen una IP de Tailscale propia**. 

En su lugar, el servidor principal (`homelab`) funciona como un "enrutador": recibe la conexión de Tailscale desde tu celular o laptop, y luego la redirige internamente a los contenedores usando sus direcciones IP locales (`192.168.1.x`).

### Configuración en el Servidor (homelab)
1. **IP Forwarding:** Tailscale necesita que el host reenvíe tráfico entre `tailscale0` y `vmbr0`. En Proxmox VE 9 el archivo `/etc/sysctl.conf` no se aplica al arranque (`systemd-sysctl` solo lee `/etc/sysctl.d/`), por lo que la configuración debe ir en un drop-in:
   ```bash
   cat > /etc/sysctl.d/99-tailscale.conf <<'EOF'
   net.ipv4.ip_forward = 1
   net.ipv6.conf.all.forwarding = 1
   EOF
   sysctl --system
   ```

2. **Publicar las Rutas:** Se anuncia el bloque que contiene las IPs de los contenedores:
   ```bash
   tailscale set --advertise-routes=192.168.1.96/28
   ```

   > **Aprobación obligatoria:** La ruta debe aprobarse manualmente en el panel de administración de Tailscale (`Machines` → `homelab` → `Edit route settings`). Hasta que se apruebe, no aparece en `Self.PrimaryRoutes` de `tailscale status --json` y los contenedores no son accesibles desde fuera de la LAN.

3. **DNS de los contenedores (solución al conflicto con MagicDNS):** Proxmox genera el `/etc/resolv.conf` de cada LXC a partir del host cuando el contenedor no tiene un `nameserver` propio. Con Tailscale activo, el host usa MagicDNS (`100.100.100.100`), una dirección que **solo existe dentro de la tailnet** y que los contenedores no pueden alcanzar; por eso perdían la resolución DNS y, con ella, el acceso a internet.

   La solución es fijar el DNS de cada contenedor al router de la LAN:
   ```bash
   for id in 100 102; do
     pct set "$id" --nameserver 192.168.1.1
   done
   ```

   * En contenedores ya encendidos, `pct set` no reescribe `/etc/resolv.conf` en caliente: hay que reiniciarlos o editar el archivo dentro del contenedor. La configuración queda persistente para los próximos arranques.
   * Verificación: `pct exec 100 -- getent hosts google.com` debe devolver una IP.
   * Al crear un contenedor nuevo, especificar `--nameserver 192.168.1.1` para que no herede MagicDNS del host.
   * MagicDNS sigue activo en el host (`CorpDNS: true`), pero los contenedores usan exclusivamente el DNS de la LAN.

### Configuración en los Clientes
Para que la laptop o cualquier otro cliente "sepa" cómo encontrar esas IPs a través del túnel VPN, deben aceptar las rutas anunciadas por el servidor:
```bash
tailscale up --accept-routes
```

---

## 3. Dispositivos en la Tailnet (VPN)

| Dispositivo          | Nombre en Tailscale | IP Tailscale     | Rol Principal                   |
| :------------------- | :------------------ | :--------------- | :------------------------------ |
| **Servidor Proxmox** | `homelab`            | `100.64.0.12` | Nodo Host y Subnet Router       |
| **Laptop**           | `laptop-fedora`              | `100.64.0.11`  | Cliente de gestión y desarrollo |
| **Celular**          | `redmi-note-12`     | `100.64.0.13`  | Cliente para acceso móvil       |

---

## 4. Acceso SSH (LXC 102: mc-crafty)

Acceso por terminal al contenedor del servidor de juegos, configurado exclusivamente con llaves SSH (sin contraseñas).

* **Conexión:** `ssh crafty` (alias definido en `~/.ssh/config` de la laptop)
* **Destino:** `root@192.168.1.100` (puerto 22)
* **Llave autorizada:** `~/.ssh/crafty_server` (ed25519, sin passphrase, generada en la laptop `laptop-fedora`)

### Endurecimiento de sshd
La política se aplica mediante un drop-in en `/etc/ssh/sshd_config.d/99-hardening.conf` dentro del contenedor:

```
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitRootLogin prohibit-password
```

> **Nota:** La imagen base de Ubuntu ya traía `PermitRootLogin without-password`, por lo que el login de root vía contraseña siempre fue rechazado por SSH aunque la contraseña funcione en la consola local (`tty`). Tras aplicar el drop-in, el servidor **solo acepta el método publickey** para cualquier usuario.
>
> Para acceso interactivo sin la llave, usar la consola de Proxmox (`pct enter 102` desde el nodo `homelab`).

---

## 5. Acceso SSH (Host: homelab)

Acceso por terminal al nodo Proxmox, configurado exclusivamente con llaves SSH (sin contraseñas).

* **Conexión:** `ssh homelab` (alias definido en `~/.ssh/config` de la laptop)
* **Destino:** `root@192.168.1.114` (puerto 22)
* **Llave autorizada:** `~/.ssh/homelab_server` (ed25519, sin passphrase, generada en la laptop `laptop-fedora`)

### Endurecimiento de sshd
La política se aplica mediante un drop-in en `/etc/ssh/sshd_config.d/99-hardening.conf` en el host:

```
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitRootLogin prohibit-password
```

> **Nota:** El servidor **solo acepta el método publickey**. Para acceso interactivo sin la llave, usar la consola web de Proxmox (`https://192.168.1.114:8006`) o la consola local del nodo.

