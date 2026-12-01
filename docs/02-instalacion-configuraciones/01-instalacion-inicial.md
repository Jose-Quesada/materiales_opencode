---
title: "1. Instalación inicial y primeros pasos"
description: Cómo instalar OpenCode desde cero, verificar la instalación, preparar una carpeta de trabajo segura y realizar tu primera prueba en el TUI.
---

# 1. Instalación inicial y primeros pasos

En esta guía vas a instalar **OpenCode** en tu equipo y a abrirlo por primera vez sin riesgo de tocar archivos importantes de tu ordenador.

---

## Paso 1: ¿Por qué usar OpenCode en la terminal?

Aunque OpenCode ofrece una aplicación de escritorio (*OpenCode Desktop*, en beta) y extensiones para editores como **VS Code, Cursor, Zed, Windsurf o VSCodium**, en el curso se recomienda encarecidamente usar **la versión de terminal**:

- **Independencia total**: funciona igual sin importar si programas en VS Code, Cursor, Xcode, Android Studio o cualquier otro editor.
- **Actualizaciones más rápidas**: el instalador oficial (`curl`) descarga las novedades directamente del equipo de OpenCode, mientras que gestores de terceros (como Homebrew) o extensiones suelen tardar más en actualizarse.
- **Menos limitaciones**: la interfaz de terminal (TUI) tiene acceso completo a todas las funciones y atajos del agente (mientras que *OpenCode Desktop* está en beta y las extensiones solo exponen una parte de las funciones).

!!! info "Terminales recomendadas y ecosistemas de integración"
    - **Emuladores de terminal modernos** recomendados en la documentación oficial de OpenCode: **WezTerm**, **Alacritty**, **Ghostty**, **Kitty** (y en los vídeos del curso se utiliza **Warp**; en Windows funciona muy bien con **Windows Terminal** + WSL o PowerShell).
    - En la página de descargas (`opencode.ai`) también verás **integraciones para GitHub y GitLab**, que se utilizarán más adelante en el curso para trabajar con OpenCode en repositorios y *Pull Requests*.

---

## Paso 2: Instalar OpenCode

Abre tu terminal (no hace falta abrirla como administrador) y ejecuta el comando correspondiente a tu sistema operativo:

=== "macOS / Linux / Git Bash (Recomendado)"

    ```bash
    curl -fsSL https://opencode.ai/install | bash
    ```

    !!! tip "Ventaja del comando `curl`"
        Este mismo comando sirve tanto para **instalar** OpenCode por primera vez como para **actualizarlo** a la última versión en el futuro (si ya estás al día, simplemente te indicará `Version X.Y.Z already installed`).

=== "Windows (WSL / Chocolatey / Scoop)"

    En Windows, la documentación oficial recomienda usar **WSL** (*Windows Subsystem for Linux*) con el comando `curl` de la pestaña anterior para obtener la mejor compatibilidad y rendimiento. Si prefieres instalarlo de forma nativa en PowerShell:

    ```powershell
    # Con Chocolatey
    choco install opencode

    # O con Scoop
    scoop install opencode
    ```

=== "Node.js / Otros gestores / Docker"

    Si ya trabajas con JavaScript o prefieres otro gestor de paquetes o contenedor:

    ```bash
    # npm / bun / pnpm / yarn
    npm install -g opencode-ai
    bun add -g opencode-ai

    # Homebrew (macOS / Linux — tap oficial más actualizado)
    brew install anomalyco/tap/opencode

    # Arch Linux (estable y AUR)
    sudo pacman -S opencode
    paru -S opencode-bin

    # Mise
    mise use -g github:anomalyco/opencode

    # Docker (sin instalar localmente)
    docker run -it --rm ghcr.io/anomalyco/opencode
    ```

---

## Paso 3: Verificar que se instaló correctamente

En la misma terminal, comprueba la versión instalada y los comandos disponibles:

```bash
opencode --version
```

Deberías ver un número de versión en pantalla (por ejemplo, `1.17.8` o superior). También puedes consultar la ayuda general:

```bash
opencode --help
```

---

## Paso 4: Crear una carpeta segura de pruebas

!!! danger "Regla de oro de seguridad"
    **Nunca** ejecutes `opencode` directamente en la carpeta raíz de tu usuario (`~` en macOS/Linux o `C:\Users\TuUsuario` en Windows). Si lo haces ahí, el agente tendrá acceso a **todos los archivos de tu computadora**, lo cual puede ser peligroso.

Crea una carpeta dedicada para tus prácticas (por ejemplo, en el Escritorio) y entra en ella antes de lanzar OpenCode:

=== "macOS / Linux"

    ```bash
    mkdir -p ~/Desktop/OpenCode/01-demo
    cd ~/Desktop/OpenCode/01-demo
    ```

=== "Windows (PowerShell)"

    ```powershell
    mkdir "$HOME\Desktop\OpenCode\01-demo" -Force
    cd "$HOME\Desktop\OpenCode\01-demo"
    ```

---

## Paso 5: Abrir OpenCode por primera vez (el TUI)

Una vez dentro de `01-demo`, ejecuta simplemente:

```bash
opencode
```

Tras unos segundos cargará la **TUI** (*Terminal User Interface*). Aunque esté dentro de la consola, puedes hacer clic con el ratón (por ejemplo, si haces clic en el logo de `opencode`, verás que parpadea).

### Primeros ajustes recomendados en el TUI

1. **Cambiar el tema visual**:
   Escribe `/theme` (o `/themes`) en el cuadro de texto y pulsa ++enter++. En el curso se utiliza **`tokyonight`**, pero puedes elegir el que más te guste (por ejemplo, `monokai`, `solarized`, `synthwave84`, `vercel`, etc.).
2. **Ocultar o mostrar la barra lateral derecha**:
    La barra lateral muestra información muy útil (tokens consumidos, porcentaje de contexto, gasto en dólares, estado del **LSP** —*Language Server Protocol*, el motor de análisis de código—, ruta actual y versión), pero ocupa espacio cuando no la necesitas. Para ocultarla o volverla a mostrar, usa el atajo con **tecla líder**:

    - Pulsa ++ctrl+x++, **suelta ambas teclas** y luego pulsa ++b++.

### Comandos rápidos de arranque desde terminal (CLI)

Además de escribir simplemente `opencode` dentro de tu proyecto, te resultará muy útil conocer estas variantes de arranque que verás a lo largo del curso:

| Comando | Qué hace |
| :--- | :--- |
| `opencode` | Abre el TUI en la carpeta actual. |
| `opencode /ruta/proyecto` | Abre el TUI directamente en otro directorio. |
| `opencode -c` | Abre OpenCode **continuando la última sesión** de ese proyecto. |
| `opencode -s <sessionID>` | Continúa una sesión específica por su ID. |
| `opencode -m <proveedor/modelo>` | Arranca usando directamente un modelo concreto. |

---

## Paso 6: Tu primera prueba (`ping`) y el consumo de contexto

Antes de conectar proveedores de pago o locales, OpenCode incluye por defecto acceso a **OpenCode Zen** con modelos gratuitos (por ejemplo, *Big Pickle*).

Escribe en el cuadro de texto:

```text
ping
```

Pulsa ++enter++. El modelo responderá `pong` en un par de segundos.

!!! info "¿Por qué un simple `ping` ya muestra ~9.7K tokens (5%) en la barra inferior?"
    No te asustes al ver que la ventana de contexto marca alrededor de **9.7K tokens (5%)** tras un solo `ping`. Ese espacio no lo ocupa tu palabra `ping`, sino **todo el contexto inicial que OpenCode envía en cada conversación**:

    ```mermaid
    flowchart LR
        subgraph C["Ventana de contexto enviada al modelo"]
            direction TB
            P["Tu mensaje (ping)<br/>+ respuesta (pong)"]
            S["Instrucciones globales<br/>y del sistema"]
            A["Archivo AGENTS.md<br/>(si existe)"]
            M["MCPs, Skills y<br/>configuraciones"]
            P ~~~ S ~~~ A ~~~ M
        end
        C --> T["~9.7K tokens<br/>(5% inicial)"]
    ```

### Buena práctica desde el día 1: limpiar el contexto

Cada vez que termines una tarea y vayas a empezar algo distinto, inicia una **sesión limpia** para que el modelo no arrastre historial innecesario ni pierda precisión:

- Escribe `/new` y pulsa ++enter++, **o**
- Usa el atajo rápido: ++ctrl+x++ (soltar) y luego ++n++.

---

!!! success "Resumen de lo logrado"
    Ya tienes OpenCode instalado, verificado, ejecutándose dentro de una carpeta segura y sabes cómo cambiar el tema, ocultar la barra lateral y reiniciar sesiones limpias. En el siguiente paso conectarás tus **proveedores de modelos**.
