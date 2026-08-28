# DDEV PHP LIMITS SCRIPT

Script interactivo para configurar rápidamente los límites principales de PHP en un proyecto [DDEV](https://ddev.com/).

El script solicita los valores que deseas aplicar, crea o actualiza el archivo `.ddev/php/php-overrides.ini` y reinicia DDEV para activar la configuración.

## Características

- Configuración interactiva de los límites de PHP.
- Valores predeterminados que pueden aceptarse pulsando Enter.
- Comprobación de que DDEV está instalado.
- Comprobación de que el comando se ejecuta dentro de un proyecto DDEV.
- Reinicio automático de DDEV después de guardar los cambios.

## Valores predeterminados

| Directiva             |  Valor |
| --------------------- | -----: |
| `memory_limit`        | `256M` |
| `upload_max_filesize` | `512M` |
| `post_max_size`       | `512M` |

Es recomendable que `post_max_size` sea igual o mayor que `upload_max_filesize`.

## Requisitos

- Bash.
- [DDEV](https://ddev.com/get-started/) instalado y disponible en el `PATH`.
- Un proyecto DDEV configurado con una carpeta `.ddev`.

## Instalación

Clona el repositorio en la ubicación que prefieras:

```bash
git clone URL_DEL_REPOSITORIO ~/Scripts/php-limits
```

Concede permiso de ejecución al script:

```bash
chmod +x ~/Scripts/php-limits/php-limits
```

Para ejecutar el comando desde cualquier directorio, agrega la carpeta al `PATH`. Si utilizas Zsh, añade esta línea a `~/.zshrc`:

```bash
export PATH="$HOME/Scripts/php-limits:$PATH"
```

Recarga la configuración de la terminal:

```bash
source ~/.zshrc
```

> Sustituye `URL_DEL_REPOSITORIO` por la URL real del repositorio de GitHub. Si clonaste el proyecto en otra ubicación, ajusta también la ruta agregada al `PATH`.

## Uso

Sitúate en la raíz de un proyecto DDEV y ejecuta:

```bash
cd ruta/al/proyecto
php-limits
```

El script preguntará por cada valor:

```text
Indica los límites de PHP que quieres aplicar.
Pulsa Enter para conservar el valor mostrado entre corchetes.

memory_limit [256M]:
upload_max_filesize [512M]:
post_max_size [512M]:
```

Escribe un valor, por ejemplo `512M` o `1G`, y pulsa Enter. Si no deseas modificar el valor mostrado, pulsa Enter directamente.

## Personalizar los valores iniciales

También puedes proporcionar valores iniciales mediante variables de entorno. Estos aparecerán entre corchetes y podrás aceptarlos o modificarlos durante la ejecución:

```bash
MEMORY_LIMIT=512M \
UPLOAD_MAX_FILESIZE=1G \
POST_MAX_SIZE=1G \
php-limits
```

## Archivo generado

La configuración se guarda en:

```text
.ddev/php/php-overrides.ini
```

Con un contenido similar a este:

```ini
[PHP]
memory_limit = 256M
upload_max_filesize = 512M
post_max_size = 512M
```

Después de guardar el archivo, el script ejecuta automáticamente:

```bash
ddev restart
```

> **Importante:** cada ejecución reemplaza por completo `.ddev/php/php-overrides.ini`. Si ese archivo ya contiene otras personalizaciones, guárdalas en otro archivo `.ini` dentro de `.ddev/php` o realiza una copia antes de ejecutar el script.

## Verificar la configuración

Puedes consultar los valores activos con:

```bash
ddev exec php -r 'echo "memory_limit = ", ini_get("memory_limit"), PHP_EOL; echo "upload_max_filesize = ", ini_get("upload_max_filesize"), PHP_EOL; echo "post_max_size = ", ini_get("post_max_size"), PHP_EOL;'
```

## Errores habituales

### DDEV no está disponible

Si aparece el mensaje `DDEV no está instalado o no está disponible en el PATH`, comprueba la instalación ejecutando:

```bash
ddev version
```

### No se encontró la carpeta `.ddev`

Ejecuta `php-limits` desde la raíz de un proyecto DDEV, no desde la carpeta donde está instalado el script.
