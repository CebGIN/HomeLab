# Rescate de Datos y Migración de la Netbook Samsung N150 Plus

Este documento detalla el procedimiento técnico, la infraestructura y el script de automatización utilizados para rescatar y organizar cronológicamente el acervo multimedia almacenado en la netbook Samsung N150 Plus hacia el contenedor LXC 100 (`almacenamiento`).

---

## 1. Objetivo del Proceso

El objetivo principal fue centralizar y asegurar un total de **34,045 archivos multimedia** (fotos y videos) que se encontraban dispersos en los discos locales ($C:$ y $D:$) de la netbook vieja (que ejecutaba Windows 7 Starter), migrándolos al contenedor LXC 100 de almacenamiento bajo Proxmox. El proceso debía:
* Evitar el uso excesivo de CPU en el hardware limitado de la netbook.
* Mantener la integridad de los metadatos de las imágenes.
* Prevenir la pérdida de archivos por colisiones de nombres o duplicados.
* Organizar los archivos automáticamente en carpetas cronológicas (`AAAA/MM-NombreMes`).

---

## 2. Infraestructura y Conexión de Red

Para optimizar el rendimiento y evitar la sobrecarga de la netbook, el procesamiento de organización y lectura de metadatos se delegó al hardware del servidor Proxmox (`homelab`).

### Paso 1: Compartición e IP de Origen
* **IP Netbook (Origen):** `192.168.1.106` (Windows 7 Starter).
* **Recursos compartidos:** Raíces de disco `//192.168.1.106/C` y `//192.168.1.106/D`.
* **Credenciales de Acceso:** Usuario Administrador `<usuario-admin>` / contraseña `<contraseña>` (no versionada).

### Paso 2: Montaje en el Host Proxmox (`homelab`)
Se montaron los recursos compartidos mediante CIFS versión 2.0 (compatible con Windows 7 viejo):
```bash
mount -t cifs -o username="<usuario>",password="<contraseña>",vers=2.0 //192.168.1.106/C /mnt/laptop_vieja
mount -t cifs -o username="<usuario>",password="<contraseña>",vers=2.0 //192.168.1.106/D /mnt/laptop_disco_d
```

### Paso 3: Paso de Almacenamiento (*Bind Mounts*) al LXC 100
Se inyectaron temporalmente los puntos de montaje del host Proxmox directamente al contenedor LXC 100:
```bash
pct set 100 -mp0 /mnt/laptop_vieja,mp=/mnt/laptop_vieja
pct set 100 -mp1 /mnt/laptop_disco_d,mp=/mnt/laptop_disco_d
```

---

## 3. Configuración y Script de Automatización

### Preparación del Contenedor (LXC 100)
El contenedor Debian 12 requirió instalar pip y la librería PIL (Pillow) para el procesamiento de metadatos EXIF:
```bash
apt update && apt install -y python3-pip python3-pil
```

### Lógica del Script (`/root/organizador_fotos.py`)
El script en Python realiza un procesamiento inteligente e idempotente:

1. **Lectura de Metadatos EXIF:** Extrae la fecha real de captura `DateTimeOriginal` en archivos `.jpg` y `.jpeg`.
2. **Fallback Temporal:** Si el archivo no cuenta con EXIF (videos, capturas de pantalla, etc.), utiliza la fecha de última modificación del sistema de archivos (`st_mtime`).
3. **Estructuración Cronológica:** Organiza y mueve los archivos al directorio de FileBrowser bajo el formato: `/root/fotos_recuperadas/AAAA/MM-NombreMes/`.
4. **Protección contra Duplicados y Colisiones:**
   * Si el archivo ya existe en destino con el **mismo nombre y tamaño idéntico**, se omite para no duplicar tráfico.
   * Si el nombre existe pero los tamaños difieren, se renombra añadiendo un *timestamp* para conservar ambos archivos.

---

## 4. Resultados de la Migración

El proceso se ejecutó en dos fases principales:

### Primera Pasada
* **Formatos:** `.jpg`, `.jpeg`, `.png`, `.gif`, `.bmp`, `.mov`, `.mp4`.
* **Resultado:** 22,226 archivos migrados con éxito.

### Segunda Pasada
* **Formatos:** `.avi`, `.3gp`, `.wmv` (formatos antiguos de video).
* **Resultado:** 11,819 archivos nuevos migrados.
* **Resumen de log en terminal:**
  ```text
  🏁 Pasada complementaria finalizada.
  ✨ Archivos NUEVOS agregados (ej. .avi): 11819
  ⏩ Archivos antiguos ignorados de forma segura: 18711
  ⚠️ Archivos con errores: 0
  ```

### Métricas Consolidadas
* **Total de archivos rescatados:** **34,045 archivos**.
* **Tasa de error física/lógica:** **0.00%**.
* **Estado final de red:** Los recursos compartidos fueron desmontados limpiamente del host Proxmox para liberar sockets de red:
  ```bash
  umount /mnt/laptop_vieja
  umount /mnt/laptop_disco_d
  ```

---

## 5. Acceso y Siguientes Pasos

1. **Visualización:** Todos los archivos organizados están indexados y son accesibles en tiempo real a través de la interfaz web de **FileBrowser** (`http://192.168.1.98:8080`) para el usuario `user`.
2. **Mantenimiento pendiente:** Realizar una limpieza de residuos del sistema operativo Windows viejo (iconos pequeños de aplicaciones, miniaturas cache) directamente desde FileBrowser.
3. **Estado de la Netbook:** La laptop Samsung N150 Plus ha quedado libre de datos y lista para ser reutilizada en otros proyectos o experimentos.
