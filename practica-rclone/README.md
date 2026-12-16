# Práctica 1: Gestión y sincronización en la nube con rclone (Google Drive y Dropbox)

**Módulo:** Servicios de Red e Internet (2º ASIR — UD4 / RA4)  
**Alumno:** Álvaro Martín  
**Estado:** En desarrollo *(se irá ampliando con los apartados y capturas restantes)*

> **Nota de seguridad:** Siguiendo las directrices de la práctica, las credenciales sensibles (`client_secret` y tokens OAuth de `rclone`) aparecen ocultas con `***` en todas las capturas y fragmentos de texto.

---

## Objetivo y entorno de trabajo

El objetivo de esta práctica es gestionar dos almacenamientos en la nube (**Google Drive** y **Dropbox**) desde la línea de comandos con `rclone`, verificar y sincronizar ficheros entre almacenamiento local y remoto con control de riesgo (`--dry-run`), limitar el uso de ancho de banda y transferencias, cifrar contenido en la nube, publicarlo para el navegador y automatizar copias periódicas.

- **Equipo cliente:** Ubuntu 26.04 (`PC214`), usuario `2asird`, con conexión a Internet.
- **Herramienta:** `rclone` (`v1.60.1-DEV`).
- **Remotos configurados:** `gdrive` (Google Drive) y `dropbox` (Dropbox).

---

## P1. Instalación y configuración de los remotos

### 1.1 Instalación de `rclone` y comprobación de versión

Comprobamos el paquete disponible en los repositorios e instalamos `rclone` mediante `apt`:

```bash
sudo apt policy rclone
sudo apt install rclone
```

![Instalación de rclone mediante apt](./capturas/01_apt_install_rclone.png)

Verificamos la versión instalada con `rclone version` (`rclone v1.60.1-DEV` sobre Ubuntu 26.04 de 64 bits):

```bash
rclone version
```

![Versión de rclone instalada](./capturas/02_rclone_version.png)

> Conviene anotar la versión instalada porque el paquete de la distribución puede ir por detrás de la versión oficial (por ejemplo, `bisync` recibió mejoras importantes a partir de la versión `1.66`).

---

### 1.2 Creación de un `client_id` propio en Google Cloud y configuración del remoto `gdrive`

Para evitar los límites de peticiones (`rateLimitExceeded`) del `client_id` compartido de `rclone`, creamos un proyecto propio llamado `rclone` en **Google Cloud Console**:

![Creación del proyecto rclone en Google Cloud](./capturas/03_gcloud_nuevo_proyecto.png)

Iniciamos el asistente interactivo `rclone config`, seleccionamos `n` (*New remote*) y le asignamos el nombre `gdrive`:

```bash
rclone config
```

![Inicio de rclone config para crear gdrive](./capturas/04_rclone_config_nombre.png)

Seleccionamos el tipo de almacenamiento correspondiente a **Google Drive** (`18` en esta versión):

![Listado de tipos de almacenamiento en rclone config](./capturas/05_rclone_config_storage.png)

Cuando `rclone` solicita el `client_id`, creamos las credenciales OAuth en Google Cloud:

![Solicitud de client_id en rclone config](./capturas/06_rclone_config_client_id_prompt.png)

En Google Cloud creamos un **ID de cliente de OAuth** de tipo **App de escritorio** (`Cliente de escritorio 1`):

![Creación de ID de cliente OAuth de escritorio en Google Cloud](./capturas/07_gcloud_oauth_client_id.png)

Introducimos el `client_id` y el `client_secret` generados en el asistente de `rclone config` (ocultando el secreto con `***`):

![Introducción de client_id y client_secret en rclone config](./capturas/08_rclone_config_client_secret.png)

En la configuración del público OAuth de Google Cloud pasamos la aplicación de estado **Prueba** a **En producción** (de lo contrario, el token de autorización caducaría a los 7 días):

![Confirmación de cambio a modo producción en Google Cloud](./capturas/09_gcloud_publicar_produccion_confirmar.png)

![Estado de publicación En producción confirmado](./capturas/10_gcloud_estado_produccion.png)

De vuelta en el terminal, elegimos `scope> 1` (*Full access all files*, equivalente a `drive`), dejamos `service_account_file` en blanco y respondemos `n` a la configuración avanzada:

![Selección de scope y opciones básicas del remoto gdrive](./capturas/11_rclone_config_scope.png)

`rclone` abre el navegador para completar la autorización OAuth 2.0. Al ser una app propia sin verificación pública de Google, pulsamos en **Ir a rclone (no segura)** para autorizar nuestra cuenta:

![Pantalla de advertencia de aplicación no verificada en Google](./capturas/12_oauth_google_advertencia.png)

Tras conceder permisos, el navegador confirma que el flujo OAuth ha terminado correctamente (*Success!*):

![Autorización OAuth completada en el navegador](./capturas/13_oauth_google_success.png)

De nuevo en la terminal, rechazamos configurarlo como *Shared Drive* y revisamos el resumen del remoto `gdrive` creado (con `client_secret` y tokens tapados con `***`):

![Resumen final de configuración del remoto gdrive](./capturas/14_rclone_config_gdrive_completo.png)

---

### 1.3 Configuración del remoto `dropbox`

Repetimos `rclone config` -> `n` para crear el remoto `dropbox` de tipo `dropbox` y completamos la autorización OAuth en el navegador a través del callback local (`127.0.0.1`). Al confirmar con `y`, ya figuran ambos remotos activos (`dropbox` y `gdrive`):

![Configuración completa del remoto dropbox y listado de remotos](./capturas/19_rclone_config_dropbox_completo.png)

---

### 1.4 Comprobaciones iniciales, montaje local (`mount`), cuotas (`about`) y `rcat`

Probamos el acceso a Google Drive listando su contenido con `rclone ls`:

```bash
rclone ls gdrive:/
```

![Listado del contenido de gdrive con rclone ls](./capturas/15_rclone_ls_gdrive.png)

Montamos la carpeta remota `gdrive:/2ASIR/Servicios/UD4` en el directorio local `rclone_pc` mediante `rclone mount` y comprobamos que aparece accesible como una unidad más en el gestor de archivos **Archivos**:

```bash
rclone mount gdrive:/2ASIR/Servicios/UD4 rclone_pc
```

![Montaje de carpeta de Google Drive con rclone mount](./capturas/16_rclone_mount_gdrive.png)

![Unidad rclone_pc montada en el gestor de archivos](./capturas/17_gestor_archivos_mount_gdrive.png)

![Comparativa entre Google Drive web y la carpeta local montada](./capturas/18_gdrive_web_y_local_sincronizados.png)

También realizamos la misma prueba montando `dropbox:/Prueba_Rclone` en `rclone_dropbox/` y verificando que los ficheros coinciden con la interfaz web de Dropbox:

```bash
rclone mount dropbox:/Prueba_Rclone rclone_dropbox/
```

![Montaje de Dropbox en local frente a la vista web](./capturas/22_dropbox_mount_prueba_rclone.png)

Consultamos el espacio total, usado y disponible de ambos remotos con `rclone about`:

```bash
rclone about dropbox:
rclone about gdrive:
```

![Cuotas y espacio disponible en dropbox y gdrive](./capturas/23_rclone_about_remotos.png)

- **`dropbox:`** 2 GiB totales (`10.020 MiB` usados, `1.990 GiB` libres).
- **`gdrive:`** 5 TiB totales (`55.291 GiB` usados, `4.882 TiB` libres).

Por último, probamos la creación de un fichero directamente en Dropbox desde una tubería estándar con `rclone rcat`:

```bash
ls Escritorio/2ASIR/Inglés/ | rclone rcat dropbox:ls.txt
```

![Creación de fichero remoto mediante rclone rcat](./capturas/24_rclone_rcat_dropbox.png)

![Comprobación del fichero ls.txt creado en Dropbox web](./capturas/25_dropbox_web_rcat_resultado.png)

*(Pendiente en P1: proteger `~/.config/rclone/rclone.conf` con contraseña mediante `s) Set configuration password`, verificar el cifrado del fichero de configuración y capturar `rclone listremotes`, `rclone lsd gdrive:` y `rclone lsd dropbox:`.)*

---

## P2. Copiar, comparar y sincronizar

### 2.1 Sincronización inicial desde local hacia Google Drive (`rclone sync`)

Sincronizamos la carpeta local `rclone_pc/` hacia `gdrive:/2ASIR/Servicios/UD4` y verificamos en la web de Google Drive que se ha reflejado el fichero de prueba `jkghhjgjhgj.txct`:

```bash
rclone sync rclone_pc/ gdrive:/2ASIR/Servicios/UD4
```

![Sincronización de carpeta local hacia Google Drive](./capturas/20_rclone_sync_local_a_gdrive.png)

![Comprobación en Google Drive web del archivo subido](./capturas/21_gdrive_web_archivo_subido.png)

---

### 2.2 Copia entre remotos (`rclone copy`) y verificación (`rclone check`)

Copiamos el contenido de `gdrive:/2ASIR/Servicios/UD4` a `dropbox:/Prueba_Copia` mostrando el progreso con `-P`:

```bash
rclone copy gdrive:/2ASIR/Servicios/UD4 dropbox:/Prueba_Copia -P
```

![Copia de Google Drive a Dropbox con rclone copy -P](./capturas/26_rclone_copy_gdrive_a_dropbox.png)

Se transfieren los `2` ficheros (`1.196 MiB` en `5.9s` a `612.103 KiB/s`). En Dropbox web aparece la carpeta `Prueba_Copia` recién creada antes de refrescar el contenido:

![Carpeta Prueba_Copia recién creada en Dropbox web](./capturas/27_dropbox_web_carpeta_prueba_copia.png)

Comparamos ambos remotos con `rclone check`:

```bash
rclone check gdrive:/2ASIR/Servicios/UD4 dropbox:/Prueba_Copia
```

![Comprobación de integridad entre remotos con rclone check](./capturas/28_rclone_check_gdrive_dropbox.png)

> **Nota sobre `No common hash found`:** Google Drive utiliza hashes MD5 mientras que Dropbox utiliza un hash propio por bloques de 4 MB. Al no compartir algoritmo de hash común, `rclone check` avisa de que no puede verificar hashes (`2 hashes could not be checked`), pero confirma que existen los 2 ficheros y no hay diferencias de tamaño/presencia (`0 differences found`, `2 matching files`).

Al actualizar la vista en Dropbox web comprobamos que ambos archivos (`jkghhjgjhgj.txct` y `Memoria_UD2_Alvarango_AlvaroMartin.pdf`) están correctamente copiados en `Prueba_Copia`:

![Archivos copiados visibles en Dropbox web](./capturas/29_dropbox_web_archivos_copiados.png)

---

### 2.3 Simulacro de sincronización tras borrado (`rclone sync --dry-run -v`)

Eliminamos el fichero de prueba `jkghhjgjhgj.txct` en el origen (**Google Drive**), dejando únicamente `Memoria_UD2_Alvarango_AlvaroMartin.pdf`:

![Carpeta UD4 en Google Drive tras eliminar el fichero de prueba](./capturas/30_gdrive_web_borrado_prueba.png)

Antes de lanzar un `sync` real (que borraría en destino todo lo que ya no existe en origen), ejecutamos una simulación segura con `--dry-run -v`:

```bash
rclone sync gdrive:/2ASIR/Servicios/UD4 dropbox:/Prueba_Copia --dry-run -v
```

![Simulación de sincronización con --dry-run -v](./capturas/31_rclone_sync_dry_run.png)

**Explicación línea a línea de la salida:**
- `<5>NOTICE: jkghhjgjhgj.txct: Skipped delete as --dry-run is set (size 0)`: detecta que `jkghhjgjhgj.txct` está en el destino (`dropbox:/Prueba_Copia`) pero ya no está en el origen (`gdrive:/2ASIR/Servicios/UD4`), por lo que en una ejecución real lo borraría; al estar activo `--dry-run`, omite la eliminación.
- `<6>INFO  : There was nothing to transfer`: no hay archivos nuevos ni modificados que copiar desde Google Drive hacia Dropbox.
- `Transferred: 0 B / 0 B, -, 0 B/s, ETA -`: no se transfieren datos.
- `Checks: 2 / 2, 100%`: ha comprobado los 2 ficheros presentes en la comparación.
- `Deleted: 1 (files), 0 (dirs)`: indica que `1` fichero sería eliminado al ejecutar el `sync` real.
- `Elapsed time: 3.2s`: duración total de la comprobación.
- `<6>INFO  : Dropbox root 'Prueba_Copia': Committing uploads - please wait...`: mensaje informativo de cierre de operación del backend de Dropbox.

*(Pendiente en P2: preparar la carpeta `ASIR-RA4/` con al menos 20 ficheros variados incluyendo un documento nativo de Google y un fichero > 50 MB, lanzar `sync` real con `--backup-dir dropbox:papelera-ra4` y probar la sincronización bidireccional con `rclone bisync --resync` y `bisync` sin `--resync`.)*

---

## P3. Limitar el uso (`--bwlimit` y `--transfers`)

*(Pendiente)*

---

## P4. Cifrado en la nube (`crypt`)

*(Pendiente)*

---

## P5. El navegador como cliente (`serve http`, `serve webdav`, `rcd`)

*(Pendiente)*

---

## P6. Automatización con `systemd` / `cron`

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
