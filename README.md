# Guía de instalación y desarrollo con WSL 2

Entorno Linux (Ubuntu) dentro de Windows para programación Full Stack, DevOps, automatización y desarrollo con IA mediante OpenCode y Visual Studio Code. No requiere dual boot.

## 1. Requisitos

- Windows 10 (versión 2004, compilación 19041 o superior) o Windows 11.
- Virtualización habilitada en BIOS/UEFI.
- Conexión a Internet y permisos de administrador para instalar WSL.

## 2. Instalar WSL 2 y Ubuntu

Abrir **PowerShell como administrador** y ejecutar:

```powershell
wsl --status
wsl --list --online
```

- `wsl --status`: muestra el estado de WSL.
- `wsl --list --online`: lista las distribuciones disponibles.

Instalar Ubuntu:

```powershell
wsl --install -d Ubuntu
```

Si aparece `Ubuntu-24.04` en la lista y se desea esa versión, se puede usar `wsl --install -d Ubuntu-24.04` en su lugar. Usar siempre el nombre exacto de la distribución disponible.

Reiniciar Windows si lo solicita. Abrir **Ubuntu** desde el menú Inicio, esperar que finalice la instalación y crear un usuario y una contraseña de Linux. La contraseña no se muestra mientras se escribe. Si se pregunta por estadísticas de uso, responder `n` para no compartirlas.

Desde PowerShell, verificar la instalación:

```powershell
wsl -l -v
```

La columna `VERSION` debe mostrar `2`. Si muestra `1`, ejecutar:

```powershell
wsl --set-version Ubuntu 2
```

Usar el nombre que aparece en la lista. Para actualizar WSL: `wsl --update`.

## 3. Preparar Ubuntu

Abrir la aplicación Ubuntu. Los siguientes comandos se ejecutan en su terminal Bash:

```bash
sudo apt update
sudo apt upgrade -y
sudo apt install -y git curl build-essential
```

- `apt update`: actualiza la lista de paquetes disponibles.
- `apt upgrade`: actualiza los paquetes instalados.
- `git`: control de versiones.
- `curl`: descarga y realiza solicitudes HTTP.
- `build-essential`: herramientas básicas de compilación.

Comprobar la distribución instalada: `cat /etc/os-release`.

## 4. Estructura de directorios de Linux

```text
/
├── home/
│   └── aruquipa/             # Directorio personal (~)
│       ├── .bashrc
│       ├── .profile
│       ├── .cache/
│       └── MiPC/             # Espacio de trabajo elegido
│           ├── proyecto-web/
│           ├── backend/
│           ├── frontend/
│           ├── blockchain/
│           └── app-movil/
├── etc/
├── usr/
├── var/
├── boot/
├── tmp/
└── mnt/
    └── c/                    # Disco C de Windows
```

`aruquipa` es un usuario de ejemplo; sustituirlo por el nombre propio. Las carpetas ocultas comienzan con un punto; no es necesario borrarlas ni modificarlas para crear proyectos.

| Directorio | Función |
|---|---|
| `/` | Raíz del sistema Linux. |
| `/home` | Directorios personales de los usuarios. |
| `~` | Directorio personal del usuario actual. |
| `/etc` | Configuración del sistema y servicios. |
| `/usr` | Programas y bibliotecas. |
| `/var` | Datos variables y registros. |
| `/var/log` | Registros de servicios y aplicaciones. |
| `/boot` | Archivos de arranque, cuando corresponda. |
| `/tmp` | Archivos temporales. |
| `/opt` | Software adicional. |
| `/srv` | Datos de servicios. |
| `/mnt/c` | Acceso al disco C de Windows. |

**Permisos:** trabajar en `~` permite crear y modificar archivos propios sin usar `sudo`. Otros directorios pueden estar protegidos. `sudo` ejecuta acciones con privilegios elevados; no utilizarlo sin entender el comando.

## 5. Comandos básicos de Linux

Ejemplo de terminal: `aruquipa@DESKTOP:~$`.

- `aruquipa`: usuario actual.
- `DESKTOP`: nombre del equipo.
- `:`: separador.
- `~`: directorio personal (virgulilla).
- `$`: indicador habitual de un usuario normal en Bash (`#` suele indicar root).

| Comando | Función |
|---|---|
| `whoami` | Muestra el usuario actual. |
| `pwd` | Muestra la ruta actual. |
| `ls` | Lista archivos y carpetas. |
| `ls -la` | Lista también archivos ocultos y permisos. |
| `cd carpeta` | Entra en una carpeta. |
| `cd ..` | Sube un nivel. |
| `cd ../..` | Sube dos niveles. |
| `cd -` | Regresa al directorio anterior. |
| `cd ~` o `cd` | Regresa al directorio personal. |
| `cd /` | Entra a la raíz de Linux. |
| `mkdir carpeta` | Crea una carpeta. |
| `mkdir -p ruta` | Crea la ruta y sus carpetas faltantes. |
| `clear` | Limpia la pantalla. |
| `exit` | Sale de la sesión de terminal. |

## 6. Crear el espacio de trabajo

Desde Ubuntu:

```bash
mkdir -p ~/MiPC/proyecto-web
cd ~/MiPC/proyecto-web
pwd
```

`MiPC` es un nombre opcional; también puede llamarse `Proyectos`, `Dev` o `Workspace`. Se recomiendan nombres sin espacios. Linux distingue mayúsculas de minúsculas.

Guardar los proyectos en el sistema de archivos de Linux (`~/MiPC`) y no en `/mnt/c` cuando se compilen con herramientas Linux, especialmente si tienen muchos archivos.

## 7. Acceder desde el explorador de Windows

1. Presionar `Win + E`.
2. Pegar en la barra de direcciones `\\wsl.localhost\Ubuntu\home\aruquipa\MiPC`.
3. Presionar Enter.
4. Crear, copiar y organizar proyectos normalmente desde el explorador.
5. Opcional: clic derecho en `MiPC` → **Anclar a Acceso rápido**; o crear un acceso directo en el escritorio con esa ruta.

Alternativa desde Bash:

```bash
cd ~/MiPC
explorer.exe .
```

Esto abre la carpeta actual en el explorador de Windows. Los archivos siguen almacenados en Linux. No editar directamente los archivos internos del disco virtual de WSL desde AppData.

## 8. Configurar Visual Studio Code

1. Instalar o abrir [Visual Studio Code para Windows](https://code.visualstudio.com/).
2. Presionar `Ctrl + Shift + X` e instalar la extensión oficial [WSL de Microsoft](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-wsl).
3. Abrir Ubuntu y ejecutar:

```bash
cd ~/MiPC/proyecto-web
code .
```

VS Code instalará automáticamente su componente VS Code Server dentro de Ubuntu cuando sea necesario. No se requieren puertos, SSH ni direcciones IP manuales.

Comprobar que la esquina inferior izquierda muestre **WSL: Ubuntu**. La terminal integrada ejecutará comandos en Linux. Si una extensión de desarrollo requiere ejecutarse allí, instalarla en el entorno WSL desde VS Code.

## 9. Instalar y utilizar OpenCode

Desde Ubuntu (sin `sudo`):

```bash
curl -fsSL https://opencode.ai/v2/install | bash
source ~/.bashrc
opencode --version
```

Este es el instalador oficial de OpenCode V2. Si el comando no se encuentra, cerrar y volver a abrir Ubuntu y consultar la documentación del instalador.

Abrir OpenCode únicamente desde el proyecto que se desea trabajar:

```bash
cd ~/MiPC/proyecto-web
pwd
opencode
```

Configurar el proveedor/modelo de IA si es necesario (`/connect` en V2). No publicar claves API ni secretos en GitHub.

### Instrucciones del proyecto

Crear un archivo `AGENTS.md` en la raíz de cada proyecto con reglas específicas, por ejemplo:

```markdown
# Reglas del proyecto

- Trabaja únicamente dentro de este proyecto.
- No leas ni modifiques otros proyectos ni configuraciones del sistema.
- Consulta antes de ejecutar acciones destructivas.
- Analiza y propone un plan antes de modificar código.
- No inventes requisitos ni información.
```

### Permisos adicionales (OpenCode V2)

Crear `opencode.jsonc` dentro del proyecto para restringir el acceso externo y solicitar confirmación antes de ejecutar comandos de terminal:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "permissions": [
    { "action": "external_directory", "resource": "*", "effect": "deny" },
    { "action": "shell", "resource": "*", "effect": "ask" }
  ]
}
```

Estas reglas usan la sintaxis V2. V1 utiliza otra sintaxis; consultar la documentación de la versión instalada. El directorio de inicio y `AGENTS.md` no son barreras de seguridad. Los permisos de OpenCode reducen riesgos, pero los comandos de terminal pueden tener acceso con los permisos del usuario. Para aislamiento fuerte, usar un contenedor o una máquina virtual con acceso limitado. Revisar las solicitudes de permiso, no ejecutar OpenCode con `sudo` y mantener copias o commits de Git.

## 10. Primera aplicación web de prueba

En Ubuntu:

```bash
cd ~/MiPC/proyecto-web
sudo apt install -y python3
```

Abrir el editor con `code .` y crear un archivo `index.html`:

```html
<!doctype html>
<html lang="es">
<head>
  <meta charset="utf-8">
  <title>Mi primera web</title>
</head>
<body>
  <h1>Hola desde Linux y WSL 2</h1>
</body>
</html>
```

Ejecutar en una terminal Bash, dentro del proyecto:

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

Abrir `http://localhost:8000` en el navegador de Windows. Pulsar `Ctrl + C` en la terminal para detener el servidor. Es una prueba local, no un servidor de producción.

También se puede abrir otra terminal en VS Code para ejecutar `opencode` mientras el servidor está activo.

## 11. Herramientas de desarrollo

Las herramientas de Windows y Linux son entornos distintos. Instalar dentro de Ubuntu las necesarias para cada proyecto.

| Área | Herramientas |
|---|---|
| Frontend | Node.js, npm, React, Astro. |
| Backend | Python, Go, Rust, C/C++. |
| Bases de datos | PostgreSQL, MySQL. |
| DevOps | Git, SSH, Terraform, Ansible, Bash. |
| Contenedores | Docker Engine en Linux o Docker Desktop con integración WSL. |
| IA | OpenCode. |
| Interfaz visual | VS Code y navegador desde Windows. |

WSL 2 es adecuado para desarrollo web, APIs, compilación y automatización. El acceso directo al hardware, algunos casos de redes, controladores y emuladores pueden requerir configuración adicional o Linux nativo. Para servidores de producción permanentes, normalmente se utiliza un entorno Linux dedicado.

## 12. Rutina diaria y administración de WSL

Desde Ubuntu:

```bash
cd ~/MiPC/proyecto-web
code .
```

Desde otra terminal Ubuntu, en el mismo proyecto:

```bash
cd ~/MiPC/proyecto-web
opencode
```

| Comando en PowerShell | Función |
|---|---|
| `wsl -d Ubuntu` | Abre Ubuntu. |
| `wsl ~` | Abre la distribución predeterminada en el directorio personal. |
| `wsl -l -v` | Muestra distribuciones, estado y versión WSL. |
| `wsl --update` | Actualiza WSL. |
| `wsl --shutdown` | Detiene todas las distribuciones WSL y libera sus recursos; guardar el trabajo antes. |

**Flujo final:** Windows para organizar y visualizar; Ubuntu para programar, ejecutar, compilar y automatizar; VS Code y OpenCode trabajando sobre los mismos archivos de Linux.

## Documentación oficial

- [Instalar WSL — Microsoft Learn](https://learn.microsoft.com/es-es/windows/wsl/install)
- [Comandos de WSL](https://learn.microsoft.com/es-es/windows/wsl/basic-commands)
- [Entorno de desarrollo WSL](https://learn.microsoft.com/es-es/windows/wsl/setup/environment)
- [Desarrollar en WSL con VS Code](https://code.visualstudio.com/docs/remote/wsl)
- [OpenCode — instalación](https://opencode.ai/docs/)
- [OpenCode — permisos](https://opencode.ai/docs/permissions/)
- [OpenCode — migración desde V1](https://opencode.ai/docs/migrate-v1/)
