# Práctica 1: Gestión y sincronización en la nube con rclone (Google Drive y Dropbox)

**Módulo:** Servicios de Red e Internet (2º ASIR — UD4 / RA4)  
**Alumno:** Álvaro Martín  
**Estado:** En desarrollo *(estructurada en fases **Antes / Implementación / Después** para ir ampliando con nuevas capturas)*

> **Nota de seguridad:** Siguiendo las directrices de la práctica, las credenciales sensibles (`client_secret` y tokens OAuth de `rclone`) aparecen ocultas con `***` en todas las capturas y fragmentos de texto.

---

## Objetivo y entorno de trabajo

El objetivo de esta práctica es gestionar dos almacenamientos en la nube (**Google Drive** y **Dropbox**) desde la línea de comandos con `rclone`, verificar y sincronizar ficheros entre almacenamiento local y remoto con control de riesgo (`--dry-run`), limitar el uso de ancho de banda y transferencias, cifrar contenido en la nube, publicarlo para el navegador y automatizar copias periódicas.

- **Equipo cliente:** Ubuntu 26.04 (`PC214`), usuario `2asird`, con conexión a Internet.
- **Herramienta:** `rclone` (`v1.60.1-DEV`).
- **Remotos configurados:** `gdrive` (Google Drive) y `dropbox` (Dropbox).

---

## 1. Instalación de `rclone` y configuración de remotos (`gdrive` y `dropbox`) — [P1]

### 1.1 Antes de instalar y configurar

Antes de instalar la herramienta comprobamos con `sudo apt policy rclone` que no existe ninguna versión instalada (`Instalados: (ninguno)`), estando disponible la `1.60.1+dfsg-4ubuntu3.2` en los repositorios oficiales, y lanzamos la instalación:

```bash
sudo apt policy rclone
sudo apt install rclone
```

![Comprobación previa e instalación de rclone mediante apt](./capturas/01_apt_install_rclone.png)

Al ejecutar `rclone config` por primera vez, comprobamos también que no existe el archivo de configuración `~/.config/rclone/rclone.conf` ni ningún remoto dado de alta (`No remotes found`):

```bash
rclone config
```

![Aviso inicial sin fichero rclone.conf ni remotos](./capturas/04_rclone_config_nombre.png)

---

### 1.2 Implementación (versión, credenciales OAuth y alta de remotos)

Comprobamos la versión instalada con `rclone version` (`rclone v1.60.1-DEV`):

```bash
rclone version
```

![Versión de rclone instalada](./capturas/02_rclone_version.png)

> Conviene anotar la versión instalada porque el paquete de la distribución puede ir por detrás de la versión oficial (especialmente para `bisync`, mejorado a partir de la `1.66`).

#### Alta del remoto `gdrive` con `client_id` propio en Google Cloud

Para evitar los límites de peticiones (`rateLimitExceeded`) del `client_id` compartido de `rclone`, creamos un proyecto llamado `rclone` en **Google Cloud Console**:

![Creación del proyecto rclone en Google Cloud](./capturas/03_gcloud_nuevo_proyecto.png)

En el asistente `rclone config` elegimos `n` (*New remote*), nombramos el remoto `gdrive` y seleccionamos el tipo de almacenamiento correspondiente a **Google Drive** (`18`):

![Listado de tipos de almacenamiento en rclone config](./capturas/05_rclone_config_storage.png)

![Solicitud de client_id en rclone config](./capturas/06_rclone_config_client_id_prompt.png)

Generamos en Google Cloud un **ID de cliente de OAuth** de tipo **App de escritorio** (`Cliente de escritorio 1`):

![Creación de ID de cliente OAuth de escritorio en Google Cloud](./capturas/07_gcloud_oauth_client_id.png)

Introducimos el `client_id` y el `client_secret` en `rclone config` (ocultando el secreto con `***`):

![Introducción de client_id y client_secret en rclone config](./capturas/08_rclone_config_client_secret.png)

Cambiamos el estado de publicación de la app OAuth en Google Cloud de **Prueba** a **En producción** (para evitar que el token caduque cada 7 días):

![Confirmación de cambio a modo producción en Google Cloud](./capturas/09_gcloud_publicar_produccion_confirmar.png)

![Estado de publicación En producción confirmado](./capturas/10_gcloud_estado_produccion.png)

Elegimos `scope> 1` (`drive`, acceso completo), dejamos `service_account_file` vacío y respondemos `n` a la configuración avanzada:

![Selección de scope y opciones básicas del remoto gdrive](./capturas/11_rclone_config_scope.png)

Completamos la autorización OAuth 2.0 en el navegador pulsando en **Ir a rclone (no segura)** hasta obtener la confirmación *Success!*:

![Pantalla de advertencia de aplicación no verificada en Google](./capturas/12_oauth_google_advertencia.png)

![Autorización OAuth completada en el navegador](./capturas/13_oauth_google_success.png)

Rechazamos configurar *Shared Drive* y confirmamos la creación de `gdrive` (con `client_secret` y tokens tapados con `***`):

![Resumen final de configuración del remoto gdrive](./capturas/14_rclone_config_gdrive_completo.png)

#### Alta del remoto `dropbox`

Repetimos `rclone config` -> `n` para crear el remoto `dropbox` (tipo `dropbox`) mediante flujo OAuth local (`127.0.0.1`), quedando ambos remotos registrados:

![Configuración completa del remoto dropbox y listado de remotos](./capturas/19_rclone_config_dropbox_completo.png)

---

### 1.3 Después de configurar (Comprobaciones iniciales)

Verificamos el acceso a Google Drive listando su contenido desde la terminal:

```bash
rclone ls gdrive:/
```

![Listado del contenido de gdrive con rclone ls](./capturas/15_rclone_ls_gdrive.png)

Consultamos la cuota y espacio disponible de ambos remotos con `rclone about`:

```bash
rclone about dropbox:
rclone about gdrive:
```

![Cuotas y espacio disponible en dropbox y gdrive](./capturas/23_rclone_about_remotos.png)

- **`dropbox:`** `2 GiB` totales (`10.020 MiB` usados, `1.990 GiB` libres).
- **`gdrive:`** `5 TiB` totales (`55.291 GiB` usados, `4.882 TiB` libres).

*(Pendiente en P1: captura del fichero `~/.config/rclone/rclone.conf` antes y después de cifrarlo con `s) Set configuration password`, además de `rclone listremotes`, `rclone lsd gdrive:` y `rclone lsd dropbox:`.)*

---

## 2. Montaje local de unidades (`rclone mount`) y escritura directa (`rcat`)

### 2.1 Antes de montar y crear ficheros

Partimos de las carpetas remotas en Google Drive (`gdrive:/2ASIR/Servicios/UD4`) y Dropbox (`dropbox:/Prueba_Rclone` y raíz de Dropbox), sin acceso directo desde el explorador local **Archivos** ni existencia previa de `ls.txt` en Dropbox.

---

### 2.2 Implementación

Montamos la carpeta de la UD4 de Google Drive en el directorio local `rclone_pc`:

```bash
rclone mount gdrive:/2ASIR/Servicios/UD4 rclone_pc
```

![Montaje de carpeta de Google Drive con rclone mount](./capturas/16_rclone_mount_gdrive.png)

Hacemos lo propio con la carpeta `Prueba_Rclone` de Dropbox montándola en `rclone_dropbox/`:

```bash
rclone mount dropbox:/Prueba_Rclone rclone_dropbox/
```

![Montaje de Dropbox en local frente a la vista web](./capturas/22_dropbox_mount_prueba_rclone.png)

Creamos también un fichero directamente en la nube redirigiendo la salida estándar mediante `rclone rcat`:

```bash
ls Escritorio/2ASIR/Inglés/ | rclone rcat dropbox:ls.txt
```

![Creación de fichero remoto mediante rclone rcat](./capturas/24_rclone_rcat_dropbox.png)

---

### 2.3 Después de montar y escribir (Comprobaciones)

Comprobamos en el gestor **Archivos** que `rclone_pc` aparece montada como unidad y muestra exactamente los mismos documentos que Google Drive web:

![Unidad rclone_pc montada en el gestor de archivos](./capturas/17_gestor_archivos_mount_gdrive.png)

![Comparativa entre Google Drive web y la carpeta local montada](./capturas/18_gdrive_web_y_local_sincronizados.png)

Verificamos en la web de Dropbox que el fichero `ls.txt` (`TXT · 38 bytes`) se ha creado en la raíz junto a `Prueba_Rclone`:

![Comprobación del fichero ls.txt creado en Dropbox web](./capturas/25_dropbox_web_rcat_resultado.png)

---

## 3. Sincronización local → nube, copia entre remotos (`copy`) y verificación (`check`) — [P2]

### 3.1 Antes de la copia entre remotos

Preparamos el origen sincronizando primero un archivo de prueba desde local hacia Google Drive (`rclone sync rclone_pc/ gdrive:/2ASIR/Servicios/UD4`) y comprobamos en Drive web que aparece `jkghhjgjhgj.txct`:

```bash
rclone sync rclone_pc/ gdrive:/2ASIR/Servicios/UD4
```

![Sincronización de carpeta local hacia Google Drive](./capturas/20_rclone_sync_local_a_gdrive.png)

![Comprobación en Google Drive web del archivo subido](./capturas/21_gdrive_web_archivo_subido.png)

En el destino (**Dropbox**), comprobamos la carpeta `Prueba_Copia` antes de recibir los archivos (`0 elementos`):

![Carpeta Prueba_Copia vacía en Dropbox web antes de la copia](./capturas/27_dropbox_web_carpeta_prueba_copia.png)

---

### 3.2 Implementación (`rclone copy`)

Copiamos los archivos desde `gdrive:/2ASIR/Servicios/UD4` hasta `dropbox:/Prueba_Copia` con `-P` para ver progreso y velocidad (`2 / 2`, `1.196 MiB` en `5.9s` a `612.103 KiB/s`):

```bash
rclone copy gdrive:/2ASIR/Servicios/UD4 dropbox:/Prueba_Copia -P
```

![Copia de Google Drive a Dropbox con rclone copy -P](./capturas/26_rclone_copy_gdrive_a_dropbox.png)

---

### 3.3 Después de copiar (Comprobaciones con `rclone check` y en Dropbox web)

Verificamos en la interfaz web de Dropbox que `Prueba_Copia` ahora contiene los 2 ficheros copiados (`jkghhjgjhgj.txct` y `Memoria_UD2_Alvarango_AlvaroMartin.pdf`):

![Archivos copiados visibles en Dropbox web](./capturas/29_dropbox_web_archivos_copiados.png)

Comparamos origen y destino con `rclone check`:

```bash
rclone check gdrive:/2ASIR/Servicios/UD4 dropbox:/Prueba_Copia
```

![Comprobación de integridad entre remotos con rclone check](./capturas/28_rclone_check_gdrive_dropbox.png)

> **Nota sobre `No common hash found`:** Google Drive usa hashes MD5 y Dropbox usa su propio hash por bloques de 4 MB. Al no haber hash común, `rclone check` avisa con `2 hashes could not be checked`, pero valida existencia y tamaños dando como resultado `0 differences found` y `2 matching files`.

---

## 4. Control de riesgo antes de sincronizar (`rclone sync --dry-run -v`) — [P2]

### 4.1 Antes del `sync` (estado tras borrar en el origen)

En el origen (**Google Drive**), borramos el fichero de prueba `jkghhjgjhgj.txct`, dejando únicamente `Memoria_UD2_Alvarango_AlvaroMartin.pdf` en `UD4` (mientras que en `dropbox:/Prueba_Copia` aún siguen los dos archivos):

![Carpeta UD4 en Google Drive tras eliminar el fichero de prueba](./capturas/30_gdrive_web_borrado_prueba.png)

---

### 4.2 Implementación (simulacro con `--dry-run -v`)

Como `rclone sync` borra en destino lo que ya no existe en origen, ejecutamos primero una simulación con `--dry-run -v` para revisar qué cambios aplicaría sin tocar los datos:

```bash
rclone sync gdrive:/2ASIR/Servicios/UD4 dropbox:/Prueba_Copia --dry-run -v
```

![Simulación de sincronización con --dry-run -v](./capturas/31_rclone_sync_dry_run.png)

**Explicación línea a línea de la salida:**
- `<5>NOTICE: jkghhjgjhgj.txct: Skipped delete as --dry-run is set (size 0)`: detecta que `jkghhjgjhgj.txct` sobra en destino (`dropbox:/Prueba_Copia`) al haber sido borrado en origen, pero omite el borrado por estar en modo simulación (`--dry-run`).
- `<6>INFO  : There was nothing to transfer`: no existen archivos nuevos ni modificados que copiar desde Google Drive hacia Dropbox.
- `Transferred: 0 B / 0 B, -, 0 B/s, ETA -`: no se transfiere ningún byte.
- `Checks: 2 / 2, 100%`: 2 ficheros comprobados entre origen y destino.
- `Deleted: 1 (files), 0 (dirs)`: indica que `1` fichero sería eliminado al lanzar el `sync` real.
- `Elapsed time: 3.2s`: duración de la comprobación.
- `<6>INFO  : Dropbox root 'Prueba_Copia': Committing uploads - please wait...`: mensaje de cierre de operación del backend de Dropbox.

---

### 4.3 Después del `sync` (ejecución real y `--backup-dir`)

*(Pendiente: ejecutar el `sync` real y con `--backup-dir dropbox:papelera-ra4` sobre la carpeta de pruebas con ficheros variados.)*

---

## 5. Sincronización bidireccional (`rclone bisync`) — [P2]

### 5.1 Antes del `bisync` (cambios independientes en cada remoto)

Partimos de dos contenidos distintos en cada lado:
- **Google Drive (`gdrive:/2ASIR/Servicios/UD4`):** tras borrar `jkghhjgjhgj.txct`, añadimos un archivo nuevo (`CERTIFICADO_OPENWEBINARS_SSH-ALVAROMARTIN.pdf`) junto a `Memoria_UD2_Alvarango_AlvaroMartin.pdf`.
- **Dropbox (`dropbox:/Prueba_Copia`):** mantiene `jkghhjgjhgj.txct` y `Memoria_UD2_Alvarango_AlvaroMartin.pdf`, sin tener todavía el certificado añadido en Drive.

---

### 5.2 Implementación (`rclone bisync`)

Lanzamos la sincronización bidireccional entre Google Drive y Dropbox para propagar los cambios en ambos sentidos:

```bash
rclone bisync gdrive:/2ASIR/Servicios/UD4 dropbox:/Prueba_Copia
```

![Ejecución de rclone bisync entre Google Drive y Dropbox](./capturas/32_rclone_bisync_gdrive_dropbox.png)

> En `rclone v1.60.1-DEV` aparece el aviso `<5>NOTICE: bisync is EXPERIMENTAL. Don't use in production!`, coincidiendo con lo indicado en los apuntes sobre la evolución de `bisync` hasta la versión `1.66`.

---

### 5.3 Después del `bisync` (Comprobaciones en ambos remotos)

Comprobamos el resultado en **Google Drive web** (`UD4`): ha recibido de vuelta `jkghhjgjhgj.txct` desde Dropbox y conserva `CERTIFICADO_OPENWEBINARS_SSH-ALVAROMARTIN.pdf` y `Memoria_UD2_Alvarango_AlvaroMartin.pdf`:

![Carpeta UD4 en Google Drive después de rclone bisync](./capturas/33_gdrive_web_despues_bisync.png)

Comprobamos igualmente **Dropbox web** (`Prueba_Copia`): ha recibido `CERTIFICADO_OPENWEBINARS_SSH-ALVAROMARTIN.pdf` desde Google Drive, quedando ambos almacenamientos completamente sincronizados con los **3 ficheros**:

![Carpeta Prueba_Copia en Dropbox después de rclone bisync](./capturas/34_dropbox_web_despues_bisync.png)

---

## 6. Límites de uso (`--bwlimit` y `--transfers`) — [P3]

### 6.1 Antes (transferencia sin límite)
*(Pendiente)*

### 6.2 Implementación (`--bwlimit 512k`, `2M`, horario y `--transfers 1` vs `8`)
*(Pendiente)*

### 6.3 Después (comparativa de tiempos y velocidades)
*(Pendiente)*

---

## 7. Cifrado en la nube (`crypt`) — [P4]

### 7.1 Antes (archivos sin cifrar)
*(Pendiente)*

### 7.2 Implementación (remoto `seguro` sobre `dropbox:cifrado`)
*(Pendiente)*

### 7.3 Después (vista en Dropbox web vs `rclone ls seguro:`)
*(Pendiente)*

---

## 8. El navegador como cliente (`serve http`, `serve webdav`, `rcd`) — [P5]

### 8.1 Antes (limitación de `ftp://` en navegadores modernos)
*(Pendiente)*

### 8.2 Implementación (HTTP, WebDAV, Web GUI y HTTPS con CA del RA3)
*(Pendiente)*

### 8.3 Después (acceso desde navegador y montaje en gestor de archivos)
*(Pendiente)*

---

## 9. Automatización periódica (`systemd` / `cron` con `--log-file`) — [P6]

### 9.1 Antes (copia manual)
*(Pendiente)*

### 9.2 Implementación (temporizador diario + `--log-file`)
*(Pendiente)*

### 9.3 Después (evidencia de ejecución en el registro)
*(Pendiente)*

---

## Referencia rápida y memoria (en construcción)

| Orden | Efecto | Riesgo |
| --- | --- | --- |
| `rclone copy origen destino` | Copia lo nuevo o cambiado; nunca borra en destino | Ninguno |
| `rclone sync origen destino` | Deja el destino idéntico al origen (borra en destino lo que falta en origen) | Alto: usar antes `--dry-run` |
| `rclone move origen destino` | Copia al destino y borra en origen | Medio |
| `rclone bisync a b` | Sincronización bidireccional (la primera vez exige `--resync`) | Conflictos si se edita en ambos lados |
| `rclone check a b` | Compara existencia, tamaños y hashes sin copiar | Ninguno |
