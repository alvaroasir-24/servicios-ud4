# Práctica 1: Gestión y sincronización en la nube con rclone (Google Drive y Dropbox)

**Módulo:** Servicios de Red e Internet (2º ASIR — UD4 / RA4)  
**Alumno:** Álvaro Martín  
**Estado:** Completada (P1–P6) *(documentada en fases **Antes / Implementación / Después**)*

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

### 1.4 Protección de `rclone.conf` con contraseña y evidencias finales (`listremotes`, `lsd`)

- **Antes:** `rclone config` mostraba `Your configuration is not encrypted.` y los comandos no pedían clave para descifrar los tokens OAuth.
- **Implementación:** desde `rclone config` elegimos `s) Set configuration password` → `a) Add Password` e introducimos la contraseña de cifrado:

![Cifrado de rclone.conf mediante Set configuration password](./capturas/35_rclone_config_password_cifrado.png)

- **Después:** a partir de ese momento, cualquier orden (`rclone listremotes`, `rclone lsd gdrive:`, `rclone lsd dropbox:`) exige la contraseña de configuración (`Enter configuration password:`) e impide acceder si se introduce una errónea (`Couldn't decrypt configuration`):

```bash
rclone listremotes
rclone lsd gdrive:
rclone lsd dropbox:
```

![Evidencia de rclone listremotes, lsd gdrive y lsd dropbox con clave de configuración](./capturas/36_rclone_listremotes_y_lsd.png)

Comprobamos además el fichero `~/.config/rclone/rclone.conf` en disco (`cat ~/.config/rclone/rclone.conf`) para verificar que los tokens y credenciales ya no aparecen en claro, sino cifrados bajo `RCLONE_ENCRYPT_V0`:

```bash
cat ~/.config/rclone/rclone.conf
```

![Archivo rclone.conf cifrado en disco sin mostrar tokens](./capturas/42_rclone_conf_cifrado.png)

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

Posteriormente ampliamos la carpeta `UD4` en Google Drive hasta contar con **10 ficheros variados**, incluyendo una **hoja de cálculo nativa de Google** (`Hoja de cálculo adwawdawawdawdwsin título`), PDFs, archivos `.txt`, `.info` y `wget-log`:

![Carpeta UD4 en Google Drive ampliada con 10 ficheros variados y documento nativo](./capturas/37_gdrive_web_ud4_variados_nativo.png)

---

### 3.2 Implementación (`rclone copy`)

En la primera copia desde `gdrive:/2ASIR/Servicios/UD4` hasta `dropbox:/Prueba_Copia` con `-P` se transfieren los `2` ficheros iniciales (`1.196 MiB` en `5.9s` a `612.103 KiB/s`):

```bash
rclone copy gdrive:/2ASIR/Servicios/UD4 dropbox:/Prueba_Copia -P
```

![Copia de Google Drive a Dropbox con rclone copy -P](./capturas/26_rclone_copy_gdrive_a_dropbox.png)

Tras ampliar `UD4` con los nuevos archivos y la hoja de cálculo nativa, repetimos `rclone copy` y `rclone check` (transfiriendo los `7` ficheros nuevos, `111.807 KiB` en `11.4s`, y validando los `10` ficheros coincidentes):

![Copia de los 10 ficheros variados y verificación con rclone check](./capturas/38_rclone_copy_y_check_10_ficheros.png)

---

### 3.3 Después de copiar (Comprobaciones con `rclone check` y en Dropbox web)

Verificamos primero en la interfaz web de Dropbox tras la copia inicial de los 2 ficheros (`jkghhjgjhgj.txct` y `Memoria_UD2_Alvarango_AlvaroMartin.pdf`):

![Archivos copiados visibles en Dropbox web](./capturas/29_dropbox_web_archivos_copiados.png)

Comparamos origen y destino con `rclone check`:

```bash
rclone check gdrive:/2ASIR/Servicios/UD4 dropbox:/Prueba_Copia
```

![Comprobación de integridad entre remotos con rclone check](./capturas/28_rclone_check_gdrive_dropbox.png)

> **Nota sobre `No common hash found`:** Google Drive usa hashes MD5 y Dropbox usa su propio hash por bloques de 4 MB. Al no haber hash común, `rclone check` avisa con `2 hashes could not be checked` (y `10 hashes could not be checked` tras ampliar la carpeta), pero valida existencia y tamaños dando como resultado `0 differences found`.

Tras la segunda copia con los 10 archivos, comprobamos en Dropbox web que aparecen todos y que la hoja de cálculo nativa de Google se exportó automáticamente a formato `.xlsx` (`4,97 KB`):

![Vista en Dropbox web de los 10 ficheros incluida la hoja de cálculo exportada a XLSX](./capturas/39_dropbox_web_10_ficheros_xlsx.png)

---

## 4. Control de riesgo antes de sincronizar (`rclone sync --dry-run -v`) — [P2]

### 4.1 Antes del `sync` (estado tras borrar y modificar en el origen)

En el origen (**Google Drive**), borramos primero el fichero de prueba `jkghhjgjhgj.txct`, dejando únicamente `Memoria_UD2_Alvarango_AlvaroMartin.pdf` en `UD4` (mientras que en `dropbox:/Prueba_Copia` aún siguen los dos archivos):

![Carpeta UD4 en Google Drive tras eliminar el fichero de prueba](./capturas/30_gdrive_web_borrado_prueba.png)

En la prueba ampliada, eliminamos **2 ficheros** (`topejercicio.info` y `wget-log`) y añadimos/modificamos **`prueba3MODIFICADO`** como documento nativo de Google Docs:

![Carpeta UD4 tras borrar 2 ficheros y crear prueba3MODIFICADO](./capturas/40_gdrive_web_borrado_y_modificado.png)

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

### 4.3 Después del `sync` (comprobación y `--backup-dir`)

Comprobamos en **Dropbox web** (`Prueba_Copia`) cómo `prueba3MODIFICADO` ha quedado exportado a formato `.docx` (`6,68 KB`), mientras `topejercicio` sigue presente antes de lanzar la limpieza con `sync` / `--backup-dir`:

![Carpeta Prueba_Copia en Dropbox con prueba3MODIFICADO exportado a DOCX](./capturas/41_dropbox_web_prueba3modificado_docx.png)

*(Pendiente en P2: añadir captura del fichero de más de 50 MB, la ejecución del `sync` real con `--backup-dir dropbox:papelera-ra4` mostrando la carpeta `papelera-ra4` y la primera ejecución de `rclone bisync --resync`.)*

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

### 6.1 Antes (transferencia sin límite y valores por defecto)

Por defecto, `rclone` utiliza todo el ancho de banda disponible de la conexión y ejecuta **4 transferencias simultáneas** (`--transfers 4`). En una red compartida (como la del aula) o al subir archivos grandes (`prueba50M.bin` de `50 MiB`), esto puede saturar el enlace o dejar una carpeta pequeña con demasiada latencia si no se ajusta.

---

### 6.2 Implementación (`--bwlimit 512k`, `2M`, horario y `--transfers 1` vs `8`)

#### Control de ancho de banda con `--bwlimit 512k` frente a `--bwlimit 2M`

Subimos el fichero `prueba50M.bin` (`50 MiB`) a dos carpetas distintas de Dropbox limitando primero la tasa a `512 KiB/s` y después a `2 MiB/s`:

```bash
rclone copy prueba50M.bin dropbox:/Prueba_Bw512k -P --bwlimit 512k
rclone copy prueba50M.bin dropbox:/Prueba_Bw2M -P --bwlimit 2M
```

![Comparativa de subida de 50 MiB con --bwlimit 512k y --bwlimit 2M](./capturas/43_rclone_bwlimit_512k_vs_2M.png)

#### Definición de horario con `--bwlimit`

Aplicamos una planificación horaria adaptada al horario del centro educativo al copiar los 9 ficheros de `gdrive:/2ASIR/Servicios/UD4` (`1.626 MiB`) hacia `dropbox:/Prueba_Horario`:

```bash
rclone copy gdrive:/2ASIR/Servicios/UD4 dropbox:/Prueba_Horario -P --bwlimit "08:00,512k 15:00,2M 23:00,off"
```

![Ejecución de copia con horario dinámico de ancho de banda](./capturas/44_rclone_bwlimit_horario.png)

**Justificación del horario elegido:**
- **`08:00,512k`:** durante la jornada lectiva de mañana (`08:00` a `15:00`) restringimos el tráfico a `512 KiB/s` para no saturar la salida a Internet compartida del centro.
- **`15:00,2M`:** por la tarde (`15:00` a `23:00`), al reducirse la concurrencia de aulas, ampliamos el límite a `2 MiB/s`.
- **`23:00,off`:** en horario nocturno (`23:00` a `08:00`) eliminamos cualquier limitación para aprovechar al máximo el enlace en copias desatendidas.

*(Como la prueba se realizó a las `10:34`, entró en vigor el tramo `08:00,512k`, obteniendo una media de `166.479 KiB/s` y `15.6s` en los 9 archivos pequeños).*

#### Transferencias paralelas con `--transfers 1` frente a `--transfers 8`

Comparamos la copia de los `9` ficheros pequeños (`1.626 MiB` en total) desde `gdrive:/2ASIR/Servicios/UD4` hacia dos carpetas nuevas en Dropbox variando la concurrencia de `1` hilo secuencial a `8` hilos simultáneos:

```bash
rclone copy gdrive:/2ASIR/Servicios/UD4 dropbox:/Prueba_T1 -P --transfers 1
rclone copy gdrive:/2ASIR/Servicios/UD4 dropbox:/Prueba_T8 -P --transfers 8
```

![Comparativa de transferencias paralelas con --transfers 1 frente a --transfers 8](./capturas/45_rclone_transfers_1_vs_8.png)

---

### 6.3 Después (comparativa de tiempos y velocidades)

| Prueba | Parámetro aplicado | Volumen / Ficheros | Velocidad media (`-P`) | Tiempo total |
| --- | --- | --- | --- | --- |
| Límite estricto (`512 KiB/s`) | `--bwlimit 512k` | `50 MiB` (`1` fichero) | `474.764 KiB/s` | `1m41.9s` |
| Límite amplio (`2 MiB/s`) | `--bwlimit 2M` | `50 MiB` (`1` fichero) | `1.923 MiB/s` | `28.1s` |
| Horario del centro (`10:34`) | `--bwlimit "08:00,512k 15:00,2M 23:00,off"` | `1.626 MiB` (`9` ficheros) | `166.479 KiB/s` | `15.6s` |
| Copia secuencial | `--transfers 1` | `1.626 MiB` (`9` ficheros) | `68.475 KiB/s` | `28.6s` |
| Copia paralela | `--transfers 8` | `1.626 MiB` (`9` ficheros) | `277.464 KiB/s` | `11.3s` |

> **Conclusión:** Con un único fichero grande, `--bwlimit` regula con precisión la velocidad sin superar el tope fijado (`474.764 KiB/s` frente a `1.923 MiB/s`). En cambio, con muchos ficheros pequeños, pasar de `--transfers 1` a `--transfers 8` reduce el tiempo a menos de la mitad (`28.6s` → `11.3s`) al amortizar la latencia por petición de las APIs de Drive y Dropbox.

---

## 7. Cifrado en la nube (`crypt`) — [P4]

### 7.1 Antes (archivos en claro y creación del remoto cifrado)

Hasta ahora los archivos copiados a Google Drive y Dropbox se almacenaban con su nombre y contenido legibles directamente desde la interfaz web del proveedor. Para proteger datos sensibles (como claves y certificados de la carpeta local `ca-asir`), creamos una capa de cifrado del lado del cliente antes de subirlos.

---

### 7.2 Implementación (remoto `seguro` de tipo `crypt` sobre `dropbox:cifrado`)

Iniciamos `rclone config`, elegimos `n` (*New remote*) y creamos el remoto llamado `seguro`:

```bash
rclone config
```

![Creación del nuevo remoto seguro en rclone config](./capturas/46_rclone_config_seguro_nombre.png)

Configuramos el remoto de tipo `crypt` apuntando a `dropbox:cifrado`, con cifrado de contenido y nombres de fichero/directorio, dejando la contraseña protegida (`*** ENCRYPTED ***`):

![Resumen de configuración del remoto crypt seguro sobre dropbox:cifrado](./capturas/47_rclone_config_seguro_crypt_completo.png)

A continuación copiamos el contenido de `ca-asir` (certificados y claves, `11` ficheros / `15.860 KiB`) hacia `seguro:`:

```bash
rclone copy ca-asir seguro: -P
```

---

### 7.3 Después (vista descifrada con `rclone ls seguro:` frente a la vista cifrada en Dropbox web)

Desde la terminal, al consultar el remoto cifrado con `rclone ls seguro:`, `rclone` descifra los nombres al vuelo tras introducir la contraseña de configuración y muestra el árbol real (`ca.crt`, `ca.key`, `ca.srl`, `csr/...`, `certs/...`):

```bash
rclone ls seguro:
```

![Copia a seguro: y listado descifrado con rclone ls seguro:](./capturas/48_rclone_copy_y_ls_seguro.png)

En cambio, al acceder directamente a la carpeta `cifrado/` desde la **web de Dropbox**, tanto los nombres de las subcarpetas (`gvrg122aa4081roe34bl5si59o`, `u633oem7grk7hct6j556ps401c`) como los de los archivos (`52ajqg1ccea1e81l3bt47u73js`, `ed70kv7822s8108jqnt8hmkn3s`, `ifnu0ar6mt51mdck30luqekf48`) y su contenido aparecen completamente cifrados e ilegibles para el proveedor:

![Vista en Dropbox web de la carpeta cifrado con nombres y contenido cifrados](./capturas/49_dropbox_web_cifrado_aleatorio.png)

---

## 8. El navegador como cliente (`serve http`, `serve webdav`, `rcd`) — [P5]

### 8.1 Antes (limitación de `ftp://` en navegadores modernos)

Los navegadores modernos eliminaron el soporte nativo del protocolo `ftp://` (**Chrome** en la versión `88`, enero de 2021, y **Firefox** en la versión `90`, julio de 2021) por tres motivos principales:
1. **Falta de cifrado:** FTP plano transmite credenciales y datos sin cifrar.
2. **Uso residual:** el tráfico web ha migrado casi por completo a HTTP(S).
3. **Alternativas dedicadas:** existen clientes específicos mucho más seguros y capaces (`FileZilla`, `lftp`, `curl`, gestores de archivos).

Por ello, hoy un enlace `ftp://` en el navegador se delega a una aplicación externa o no hace nada; usar el navegador como cliente de archivos pasa por publicar el almacenamiento mediante **HTTP(S)**, **WebDAV** o una **interfaz web** propia como las que ofrece `rclone`.

---

### 8.2 Implementación (HTTP, WebDAV e interfaz web `rc-web-gui`)

#### Servicio HTTP de solo lectura (`rclone serve http`)

Publicamos la carpeta `gdrive:/2ASIR/Servicios/UD4` en el puerto `8080` en modo solo lectura y protegida con usuario y contraseña (`--pass ***`):

```bash
rclone serve http gdrive:/2ASIR/Servicios/UD4 --addr :8080 --read-only --user alum --pass ***
```

![Lanzamiento de rclone serve http sobre Google Drive](./capturas/50_rclone_serve_http.png)

#### Servicio WebDAV (`rclone serve webdav`)

Publicamos `dropbox:/Prueba_Copia` mediante WebDAV en el puerto `8081` con autenticación:

```bash
rclone serve webdav dropbox:/Prueba_Copia --addr :8081 --user alum --pass ***
```

![Lanzamiento de rclone serve webdav sobre Dropbox](./capturas/53_rclone_serve_webdav.png)

#### Interfaz gráfica web de `rclone` (`rclone rcd --rc-web-gui`)

Arrancamos el demonio de control remoto con interfaz web en `http://localhost:5572/`, descargando automáticamente el paquete `v2.0.5.zip` en la primera ejecución:

```bash
rclone rcd --rc-web-gui --rc-user admin --rc-pass ***
```

![Inicio de rclone rcd --rc-web-gui en terminal](./capturas/56_rclone_rcd_web_gui.png)

---

### 8.3 Después (acceso desde navegador, montaje WebDAV y panel web)

1. **Acceso por navegador a `serve http` (`http://localhost:8080`):** el navegador solicita autenticación básica HTTP para el usuario `alum` y muestra el árbol navegable y descargable de Google Drive:

![Solicitud de usuario y contraseña en http://localhost:8080](./capturas/51_navegador_http_login.png)

![Listado de ficheros de Google Drive servido por HTTP en el navegador](./capturas/52_navegador_http_listado.png)

2. **Montaje de `serve webdav` en el gestor de archivos:** desde **Archivos → Otras ubicaciones** conectamos a `dav://127.0.0.1:8081`, introducimos las credenciales y queda montada la unidad mostrando los ficheros de Dropbox:

![Conexión WebDAV dav://127.0.0.1:8081 y diálogo de autenticación en Archivos](./capturas/54_archivos_webdav_conectar.png)

![Unidad WebDAV montada en el gestor de archivos con el contenido de Dropbox](./capturas/55_archivos_webdav_montado.png)

3. **Panel web de `rclone rcd` (`http://localhost:5572/`):** la interfaz web muestra el estado del backend conectado, el control de ancho de banda y estadísticas globales en tiempo real *(nota: en el siguiente paso de documentación se puede añadir también captura entrando en el menú **Explorer** para listar un remoto desde la propia GUI o servir con HTTPS usando un certificado de `ca-asir`)*:

![Dashboard de la interfaz web de rclone en el navegador](./capturas/57_navegador_rc_web_gui_dashboard.png)

---

## 9. Automatización periódica (`systemd` con `--log-file`) — [P6]

### 9.1 Antes (ejecución manual y necesidad de clave desatendida)

Hasta este punto todas las copias y sincronizaciones se lanzaban de forma manual desde la terminal, introduciendo cada vez la contraseña de descifrado de `~/.config/rclone/rclone.conf`. Para automatizar una copia diaria con `systemd` de usuario sin interacción humana, es necesario proporcionar esa contraseña de forma segura mediante `EnvironmentFile` (`chmod 600`) para evitar que el servicio falle esperando entrada por teclado (`Failed to read line: EOF`).

---

### 9.2 Implementación (servicio y temporizador diario de usuario en `systemd`)

Creamos el fichero privado `~/.config/rclone/rclone.env` con permisos `600` conteniendo `RCLONE_CONFIG_PASS=***`, y definimos la unidad de servicio (`~/.config/systemd/user/rclone-backup.service`) y el temporizador diario (`~/.config/systemd/user/rclone-backup.timer`):

```bash
cat ~/.config/systemd/user/rclone-backup.service
cat ~/.config/systemd/user/rclone-backup.timer
```

![Contenido de rclone-backup.service y rclone-backup.timer](./capturas/58_systemd_service_y_timer.png)

Activamos el temporizador y lanzamos una primera ejecución manual de prueba para verificar el funcionamiento:

```bash
systemctl --user daemon-reload
systemctl --user enable --now rclone-backup.timer
systemctl --user start rclone-backup.service
```

---

### 9.3 Después (temporizador activo, registro `--log-file` y verificación en Dropbox)

Comprobamos con `systemctl --user list-timers` que `rclone-backup.timer` queda programado (`NEXT: Sat 2026-12-19 00:00:00 CET`) y revisamos las últimas líneas de `~/rclone-backup.log` (`tail -n 20 ~/rclone-backup.log`), donde se observa la ejecución correcta transfiriendo los `9 / 9` ficheros (`1.626 MiB` en `12.4s` a `184.977 KiB/s`) hacia `dropbox:/Backup_Diario`:

![Estado del timer en systemctl list-timers y salida de ~/rclone-backup.log](./capturas/59_systemd_list_timers_y_log.png)

Verificamos finalmente en **Dropbox web** la creación automática de la carpeta `Backup_Diario` con los archivos respaldados (incluidos los documentos nativos de Google exportados a `.xlsx` y `.docx`):

![Carpeta Backup_Diario creada en Dropbox tras la ejecución automática](./capturas/60_dropbox_web_backup_diario.png)

---

## 10. Memoria final: tabla de riesgos e incidencias resueltas

### 10.1 Comparativa de órdenes y riesgo

| Orden | Efecto | Riesgo |
| --- | --- | --- |
| `rclone copy origen destino` | Copia lo nuevo o cambiado; nunca borra en destino | Ninguno |
| `rclone sync origen destino` | Deja el destino idéntico al origen (borra en destino lo que falta en origen) | Alto: usar antes `--dry-run` |
| `rclone move origen destino` | Copia al destino y borra en origen | Medio |
| `rclone bisync a b` | Sincronización bidireccional (la primera vez exige `--resync`) | Conflictos si se edita en ambos lados |
| `rclone check a b` | Compara existencia, tamaños y hashes sin copiar | Ninguno |

### 10.2 Problemas encontrados y cómo se resolvieron

| Incidencia / aviso encontrado | Causa | Solución aplicada |
| --- | --- | --- |
| Límite de peticiones y posible caducidad del token OAuth cada 7 días en Google Drive | Uso del `client_id` compartido de `rclone` o dejar la app de Google Cloud en estado *Prueba* | Se creó un proyecto propio (`rclone`) con credenciales OAuth de *App de escritorio* en Google Cloud y se cambió el estado de publicación a **En producción**. |
| `<3>ERROR : No common hash found - not using a hash for checks` en `rclone check` | Google Drive utiliza MD5 y Dropbox usa su propio hash por bloques de 4 MB | Comportamiento esperado entre estos proveedores: `rclone check` valida presencia y tamaño (`0 differences found`). |
| `<5>NOTICE: bisync is EXPERIMENTAL. Don't use in production!` | El paquete de Ubuntu (`v1.60.1-DEV`) es anterior a las mejoras estables de `bisync` (`>= 1.66`) | Se probó en carpeta controlada verificando el resultado en ambos extremos tras la sincronización. |
| Fallo en `rclone-backup.service`: `Couldn't decrypt configuration` / `Failed to read line: EOF` | `rclone.conf` está cifrado y en ejecución desatendida con `systemd` no puede pedir contraseña interactiva (inicialmente había un error en la directiva `Environment=` frente a `EnvironmentFile=` y la línea comentada en `rclone.env`) | Se corrigió la directiva a `EnvironmentFile=/home/2asird/.config/rclone/rclone.env` con permisos `600` y la variable `RCLONE_CONFIG_PASS` sin comentar, recargando con `systemctl --user daemon-reload`. |
