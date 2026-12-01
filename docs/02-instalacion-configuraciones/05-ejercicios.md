---
title: "5. Batería de ejercicios (Módulo 02)"
description: 18 ejercicios prácticos clasificados por los 4 bloques del Módulo 02 con dificultad incremental, pistas y soluciones ocultas para dominar OpenCode desde cero.
---

# 5. Batería de ejercicios — Instalación y configuraciones

Esta batería reúne **18 ejercicios prácticos** organizados según los **4 bloques del Módulo 02** para que explores todas las capacidades de instalación, conexión de proveedores (por **API Key**, por **cuenta OAuth** y en **local con Ollama**), memoria global/local y personalización del TUI.

!!! tip "Cómo trabajar esta batería en clase"
    1. Usa la tabla índice para ir directamente al **Bloque (1, 2, 3 o 4)** que estéis viendo en clase.
    2. Dentro de cada bloque los ejercicios siguen una dificultad incremental: 🟢 **Básico** · 🟡 **Intermedio** · 🔴 **Avanzado / Reto**.
    3. Intenta resolver cada ejercicio en tu terminal **antes** de desplegar la **pista** (`Ver pista`) o la **solución oculta** (`Ver solución`).

## Índice rápido por bloque

| Bloque | Tema del módulo | Ejercicios |
| :--- | :--- | :---: |
| **[Bloque 1](#bloque-1-instalacion-inicial-y-primeros-pasos)** | [1. Instalación inicial y primeros pasos](01-instalacion-inicial.md) | 1.1 – 1.4 |
| **[Bloque 2](#bloque-2-proveedores-y-modelos-de-ia)** | [2. Proveedores y modelos de IA](02-proveedores-modelos.md) | 2.1 – 2.6 |
| **[Bloque 3](#bloque-3-instrucciones-globales-y-memoria)** | [3. Instrucciones globales y memoria](03-instrucciones-globales.md) | 3.1 – 3.4 |
| **[Bloque 4](#bloque-4-personalizacion-del-tui-tuijson-y-atajos)** | [4. Personalización del TUI (`tui.json`)](04-configuracion-tui.md) | 4.1 – 4.4 |

---

## Bloque 1 · Instalación inicial y primeros pasos

### Ejercicio 1.1 🟢 · Diagnóstico de instalación y CLI

**Enunciado:**

1. Comprueba desde tu terminal qué versión de OpenCode tienes instalada y despliega la ayuda general de subcomandos.
2. Identifica qué subcomando de la CLI sirve para **actualizar OpenCode** y cuál sirve para **consultar estadísticas de tokens y costos**.
3. Explica dos razones por las que en el curso se recomienda instalar y usar OpenCode en **terminal** (con `curl` / WSL) en lugar de depender de la app de escritorio o la extensión de VS Code.

??? tip "Ver pista"
    Usa los flags `--version` y `--help` sobre el comando `opencode` y revisa la lista de `Commands:` que imprime la terminal.

??? success "Ver solución"
    1. **Versión y ayuda general:**

       ```bash
       opencode --version
       opencode --help
       ```

    2. **Subcomandos clave en `--help`:**
       - Actualizar OpenCode: `opencode upgrade` (o volver a ejecutar `curl -fsSL https://opencode.ai/install | bash`).
       - Consultar estadísticas de tokens y gasto: `opencode stats`.

    3. **Por qué usar la versión de terminal (TUI):**
       - **Independencia total del editor:** funciona igual uses VS Code, Cursor, Zed, Android Studio o cualquier IDE.
       - **Actualizaciones más rápidas y sin limitaciones:** recibe novedades directamente del equipo oficial y soporta todos los atajos y comandos `/` que a veces faltan en Desktop o extensiones.

---

### Ejercicio 1.2 🟢 · Carpeta segura de trabajo

**Enunciado:**

1. Un compañero quiere probar OpenCode rápido y ejecuta `opencode` directamente en su carpeta raíz de usuario (`C:\Users\Alumno` en Windows o `~` en macOS/Linux). Explica **por qué es una mala práctica peligrosa**.
2. Crea desde terminal una carpeta segura llamada `practica-m2` dentro de `Desktop/OpenCode`, entra en ella y verifica tu ruta actual (`pwd`) antes de lanzar `opencode`.

??? tip "Ver pista"
    Piensa a qué directorios y archivos tiene acceso un agente que lee y edita el disco a partir del directorio donde lo abres.

??? success "Ver solución"
    1. **Por qué es peligroso ejecutarlo en `~` o `C:\Users\Alumno`:**
       OpenCode actúa sobre el directorio donde lo inicias y sus subcarpetas. Lanzarlo en tu carpeta de usuario le da visibilidad sobre documentos personales, descargas, escritorio y archivos sensibles del sistema.

    2. **Comandos para crear y verificar el entorno seguro:**
       - **Windows (PowerShell):**

         ```powershell
         mkdir "$HOME\Desktop\OpenCode\practica-m2" -Force
         cd "$HOME\Desktop\OpenCode\practica-m2"
         pwd
         opencode
         ```

       - **macOS / Linux:**

         ```bash
         mkdir -p ~/Desktop/OpenCode/practica-m2
         cd ~/Desktop/OpenCode/practica-m2
         pwd
         opencode
         ```

---

### Ejercicio 1.3 🟡 · Primer recorrido por la TUI: tema, barra lateral y paleta

**Enunciado:**

1. Con OpenCode abierto en `practica-m2`, cambia el tema visual usando `/theme` (o `/themes`): prueba dos temas distintos y vuelve a seleccionar `tokyonight`.
2. Oculta y vuelve a mostrar la **barra lateral derecha** usando el atajo con **tecla líder**.
3. Abre la **paleta de comandos rápida**, busca la palabra `session` para ver qué acciones relacionadas existen y ciérrala con ++esc++ sin ejecutar ninguna.

??? tip "Ver pista"
    La tecla líder es ++ctrl+x++ (pulsas, **sueltas** y luego pulsas la letra de acción: ++b++ para la barra lateral). La paleta de comandos se abre con ++ctrl+p++.

??? success "Ver solución"
    1. Escribe `/themes` + ++enter++, navega con las flechas, prueba dos temas y deja seleccionado `tokyonight`.
    2. Pulsa ++ctrl+x++, suelta ambas teclas y pulsa ++b++ (oculta la barra lateral); repítelo para volver a mostrarla.
    3. Pulsa ++ctrl+p++, escribe `session` (verás acciones como `New session`, `Switch session`, `Export session`, etc.) y pulsa ++esc++ para cerrar la paleta sin ejecutar cambios.

---

### Ejercicio 1.4 🟡 · Primer `ping`, lectura de contexto y sesión limpia

**Enunciado:**

1. Envía el mensaje `ping` dentro de OpenCode y comprueba la respuesta.
2. Observa el contador de tokens en la barra lateral o inferior (~`9K–11K` tokens, ~`5%`). Explica **qué 4 bloques** explican ese consumo inicial aunque solo enviaras una palabra.
3. Inicia una **sesión completamente limpia** mediante el atajo con tecla líder (sin escribir `/new`) y comprueba qué ocurre con el historial en pantalla.

??? tip "Ver pista"
    Recuerda que los LLMs son *stateless*: en cada turno OpenCode reenvía la ventana de contexto completa. El atajo de nueva sesión usa ++ctrl+x++ seguido de ++n++.

??? success "Ver solución"
    1. Al enviar `ping`, el modelo responde `pong`.
    2. **Por qué marca ~9K–11K tokens desde el primer mensaje:**
       Porque en la ventana de contexto inicial OpenCode envía automáticamente:
       - El **System Prompt** y la definición de herramientas (*Tools*).
       - Las **instrucciones globales** (`instructions.md`, si existen).
       - El archivo **`AGENTS.md`** del proyecto (si existe).
       - Las definiciones de **MCPs, Skills y configuraciones activas**.
    3. Pulsa ++ctrl+x++, suelta y pulsa ++n++. Se abrirá una sesión nueva vacía con el historial reiniciado.

---

## Bloque 2 · Proveedores y modelos de IA

### Ejercicio 2.1 🟢 · Conectar un proveedor por API Key (OpenCode Zen) y alternativas a `/connect`

**Enunciado:**

1. Crea una **API Key** en el panel de **OpenCode Zen** (`https://opencode.ai/zen` → *API Keys* → *Create API Key*) con un nombre descriptivo como `clase-opencode`.
2. Conecta **OpenCode Zen** pegando tu API Key usando **el método de terminal CLI** (fuera de la TUI), ideal cuando `/connect` no responde en algunas terminales de Windows.
3. Comprueba desde tu terminal qué proveedores figuran como conectados.
4. Indica también **dos atajos dentro de la TUI** que abren el mismo asistente de conexión sin tener que escribir `/connect`.

??? tip "Ver pista"
    Fuera de la TUI existen los comandos `opencode auth login` y `opencode auth list`. Dentro de la TUI revisa ++ctrl+p++ y ++ctrl+a++ dentro de `/models`.

??? success "Ver solución"
    1. En `https://opencode.ai/zen`, inicia sesión, entra en **API Keys → Create API Key**, ponle nombre `clase-opencode` y copia la clave.
    2. Sal de OpenCode (++ctrl+c++) y ejecuta en tu terminal:

        ```bash
        opencode auth login
        ```

        *(También funciona su alias `opencode providers login`.)* Selecciona **`OpenCode Zen (Recommended)`**, pega tu API Key y pulsa ++enter++.

    3. Verifica las conexiones activas con:

        ```bash
        opencode auth list
        ```

    4. **Dos alternativas dentro de la TUI si `/connect` falla:**
        - Pulsar ++ctrl+p++, escribir **`Connect provider`** y pulsar ++enter++.
        - Abrir `/models` y pulsar ++ctrl+a++ (**Connect provider**).

---

### Ejercicio 2.2 🟡 · Conectar un proveedor por cuenta (OAuth en navegador) vs API Key

**Enunciado:**

1. Abre el asistente de conexión (`opencode auth login` o ++ctrl+p++ → `Connect provider`) y busca **`OpenAI (ChatGPT Plus/Pro or API key)`**.
2. Si tienes suscripción **ChatGPT Plus o Pro**, elige **`ChatGPT Pro/Plus (browser)`**, abre la URL de autorización (`https://auth.openai.com/oauth/authorize?...`), inicia sesión con tu cuenta y completa la vinculación. *(Si no tienes suscripción, llega hasta la pantalla *Select auth method* para ver ambas opciones y cancela con ++ctrl+c++ / ++esc++.)*
3. Explica con claridad la **diferencia económica práctica** entre conectarse por **cuenta (OAuth)** y conectarse por **API Key** en OpenAI.
4. ¿Qué comando usarías desde la terminal si quisieras **desconectar** una cuenta o API Key ya guardada?

??? tip "Ver pista"
    La suscripción mensual de ChatGPT y la facturación de la plataforma API de OpenAI son cuentas de cobro independientes. Para desconectar, revisa las opciones de `opencode auth --help`.

??? success "Ver solución"
    1. Al elegir **`OpenAI (ChatGPT Plus/Pro or API key)`**, OpenCode muestra el menú *Select auth method* con:
       - **`ChatGPT Pro/Plus (browser)`** (conexión por cuenta OAuth).
       - **`Manually enter API Key`** (conexión por clave de plataforma).
    2. Al elegir **browser (OAuth)**, OpenCode genera una URL de inicio de sesión, autorizas en tu navegador y la terminal completa el login automáticamente sin pedirte ninguna clave secreta manual.
    3. **Diferencia económica:**
       - **Por cuenta (OAuth):** aprovecha la cuota ya incluida en tu suscripción mensual ChatGPT Plus/Pro sin costes extra por token.
       - **Por API Key:** se factura aparte en la plataforma de desarrolladores de OpenAI **por cada millón de tokens** consumidos, lo que puede generar cargos adicionales inesperados.
    4. **Comando para desconectar un proveedor:**

       ```bash
       opencode auth logout
       ```

       *(o `opencode providers logout`).*

---

### Ejercicio 2.3 🟡 · Explorar, listar y comparar modelos (`/models` y `opencode models`)

**Enunciado:**

1. Sin entrar en la TUI, lista en tu terminal todos los modelos disponibles actualmente con el comando de la CLI.
2. Entra en OpenCode, abre `/models` y marca un modelo gratuito (`Free`) de OpenCode Zen como **favorito** usando el atajo que aparece al pie del selector.
3. Envía el mismo prompt corto: *"Escribe una función en JavaScript que invierta un texto en una línea"* usando **dos modelos diferentes** (por ejemplo, dos modelos `Free` disponibles, o un modelo de Zen y otro de OpenAI/Go/Ollama) y anota al menos dos diferencias entre sus respuestas (velocidad, razonamiento visible, formato o explicación).

??? tip "Ver pista"
    El comando CLI es `opencode models`. Dentro del selector `/models` de la TUI, mira la leyenda inferior: `Favorite ctrl+f`.

??? success "Ver solución"
    1. **Listar modelos desde terminal:**

        ```bash
        opencode models
        ```

        *(También puedes filtrar por proveedor, por ejemplo `opencode models opencode`.)*

    2. Dentro de OpenCode, abre `/models`, selecciona un modelo etiquetado como **`Free`** (como `Big Pickle` o `MiMo V2.5 Free`) y pulsa ++ctrl+f++ para marcarlo como favorito y encontrarlo más rápido.

    3. Al comparar dos modelos con el mismo prompt comprobarás en la práctica el **no determinismo** y las diferencias de entrenamiento: unos muestran un bloque `+ Thought` (razonamiento interno), otros responden más rápido o añaden explicaciones/casos borde distintos aunque ambos resuelvan el ejercicio.

---

### Ejercicio 2.4 🟡 · Prueba de multimodalidad y significado de `Stealth`

**Enunciado:**

1. Selecciona con `/models` un modelo gratuito no multimodal como **`Big Pickle`** (etiquetado como `Stealth` en OpenCode Zen).
2. Haz una captura de pantalla sencilla, pégala en el cuadro de entrada de OpenCode (verás aparecer una referencia como `Image 1`) y pregunta: *"¿Qué ves en esta imagen?"*.
3. Responde:
    - ¿Qué significa la etiqueta **`Stealth`** junto al nombre de un modelo?
    - ¿Por qué falló o rechazó la imagen y qué característica debe tener un modelo para analizar capturas o diseños visuales?

??? tip "Ver pista"
    Piensa en la diferencia entre modelos que solo aceptan texto y modelos **multimodales**.

??? success "Ver solución"
    1. Al enviar la imagen a `Big Pickle`, responderá que **no puede procesar imágenes** porque el modelo no soporta entrada de imágenes.
    2. **Significado de `Stealth`:** indica que el proveedor no revela públicamente la arquitectura o el modelo base exacto que hay detrás de ese alias.
    3. **Por qué falló:** porque no todos los LLMs son **multimodales** (capaces de procesar texto + imágenes/audio/vídeo). Para analizar capturas de errores o mockups de diseño debes cambiar con `/models` a un modelo multimodal (por ejemplo, gamas *Gemini Flash/Pro*, *GPT-6* o modelos con soporte de visión).

---

### Ejercicio 2.5 🔴 · Modelos locales con Ollama (`qwen3.5`) integrados en OpenCode

**Enunciado:**
*(Si tu equipo no dispone de RAM/GPU suficiente para descargar el modelo, completa los puntos 1 y 4 de forma teórica y ejecuta los comandos en un equipo con Ollama instalado.)*

1. Explica cómo distinguir en la aplicación de **Ollama** un modelo que corre **en la nube** de un modelo que corre **100 % en local**.
2. Prueba el modelo `qwen3.5` directamente en terminal con Ollama (`ollama run qwen3.5`), hazle un `ping` y una pregunta de programación en español, y cierra Ollama correctamente.
3. Conecta Ollama a OpenCode usando **un único comando** (`ollama launch ...`) dentro de tu carpeta `practica-m2`, acepta la actualización de configuración que propone Ollama y comprueba la diferencia de tiempo entre tu **primer `ping`** y tu **segundo `ping`**.
4. Cuando termines, cambia de nuevo a un modelo de **OpenCode Zen (`Free`)** y limpia la sesión para liberar recursos del ordenador.

??? tip "Ver pista"
    El comando integrador es `ollama launch opencode --model qwen3.5` y modifica `~/.local/state/opencode/model.json` creando una copia de seguridad automática. Para salir de `ollama run` usa ++ctrl+d++ o `/bye`.

??? success "Ver solución"
    1. **Nube vs Local en Ollama:**
        - Icono de **nube (☁️)** / etiqueta `:cloud`: se ejecuta en los servidores en la nube de Ollama.
        - Icono de **flecha hacia abajo (↓)**: se descarga y ejecuta **localmente** en tu RAM/GPU.

    2. **Prueba directa en terminal:**

        ```bash
        ollama run qwen3.5
        ```

        En el prompt `>>>`, prueba `ping` y luego *"¿Cómo se trabajan peticiones asíncronas en JavaScript?"*. Sal con ++ctrl+d++ o escribiendo `/bye`.

    3. **Integración en un comando con OpenCode:**

        ```bash
        ollama launch opencode --model qwen3.5
        ```

        Acepta con **`Yes`** la modificación de `~/.local/state/opencode/model.json`. Al lanzar el **primer `ping`** tardará notablemente más (decenas de segundos) mientras carga el modelo en memoria/GPU; a partir del **segundo mensaje**, responderá en ~1–2 segundos.

    4. **Volver a OpenCode Zen y liberar memoria:**
        Ejecuta `/models`, selecciona un modelo `Free` de **OpenCode Zen** y pulsa ++ctrl+x++ seguido de ++n++ para iniciar una sesión limpia.

---

### Ejercicio 2.6 🔴 · Auditoría de escenarios reales de proveedores y modelos

**Enunciado:**
Para cada caso real de un equipo de desarrollo, indica **qué proveedor/método elegirías y qué error debes evitar**:

1. **Caso A:** Un alumno tiene suscripción personal de **Claude Pro (Anthropic)** y quiere vincularla a OpenCode para las clases.
2. **Caso B:** Una desarrolladora ya paga **ChatGPT Plus** y no quiere gastar dinero extra en OpenCode.
3. **Caso C:** Una empresa quiere probar asistentes sobre código bancario confidencial sin conexión a internet y cuenta con estaciones de trabajo con 32 GB de RAM y GPU dedicada.
4. **Caso D:** Un estudiante sin GPU potente tiene un presupuesto de $5–$10/mes y quiere acceso a varios modelos *open-source* potentes para programar (*GLM-5.2, DeepSeek, Qwen3.7, Kimi*).
5. **Caso E:** Un proyecto solo necesita clasificar 100.000 tickets de soporte al día en 4 categorías cerradas (`urgente`, `facturación`, `técnico`, `spam`) con latencia mínima y salida estrictamente tipada.

??? tip "Ver pista"
    Repasa las advertencias de Anthropic/OpenAI, OpenCode Go, Ollama local y la diferencia entre un LLM y un modelo de toma de decisiones (JEV) del Módulo 01.

??? success "Ver solución"
    - **Caso A (Claude Pro personal):** **NO conectarla.** Anthropic está bloqueando cuentas personales conectadas a clientes externos y puede cobrar uso adicional (*extra usage*).
    - **Caso B (ChatGPT Plus):** Conectar OpenAI mediante **cuenta OAuth (`ChatGPT Pro/Plus (browser)`)** y **evitar** introducir una API Key manual (que se cobra aparte por token).
    - **Caso C (Código confidencial sin internet):** Usar **Ollama en local** (modelos descargados ↓ como `qwen3.5`), garantizando privacidad total sin enviar datos fuera del equipo.
    - **Caso D (Presupuesto $5–$10/mes sin GPU):** **OpenCode Go** ($5 el primer mes, $10/mes después), conectándolo mediante API Key desde `https://opencode.ai/go`.
    - **Caso E (100.000 clasificaciones cerradas/día):** En lugar de usar un LLM generativo pesado, lo ideal es un **modelo de toma de decisiones no generativo (como JEV)** o un clasificador ligero, mucho más rápido, barato y con salida estrictamente tipada y probabilidades calibradas.

---

## Bloque 3 · Instrucciones globales y memoria

### Ejercicio 3.1 🟢 · Mapa de los 4 niveles de configuración y memoria

**Enunciado:**

1. Abre tu carpeta de configuración global de OpenCode en el explorador de archivos usando el atajo de tu sistema operativo.
2. Relaciona cada archivo o carpeta con su nivel correcto (**Global**, **Proyecto**, **Datos persistentes** u **Organizacional**) e indica para qué sirve:
    - `~/.local/share/opencode/opencode.db`
    - `~/.local/share/opencode/auth.json`
    - `~/.config/opencode/opencode.jsonc`
    - `AGENTS.md` (en la raíz del repositorio)
    - `/etc/opencode/` o `%ProgramData%\opencode`

??? tip "Ver pista"
    En Windows puedes abrir la carpeta global con ++win+r++ y `%USERPROFILE%\.config\opencode`; en macOS desde Finder con ++cmd+shift+g++ y `~/.config/opencode/`.

??? success "Ver solución"
    1. **Abrir carpeta global:**
       - Windows: ++win+r++ &rarr; `%USERPROFILE%\.config\opencode` &rarr; ++enter++.
       - macOS: Finder &rarr; ++cmd+shift+g++ &rarr; `~/.config/opencode/` &rarr; ++enter++.
       - Linux: `cd ~/.config/opencode`.

    2. **Correspondencia de archivos y niveles:**
       - `~/.local/share/opencode/opencode.db` &rarr; **Datos persistentes** (base de datos SQLite con historial de sesiones y ajustes internos).
       - `~/.local/share/opencode/auth.json` &rarr; **Datos persistentes** (credenciales y API keys de proveedores conectados; nunca compartirlo).
       - `~/.config/opencode/opencode.jsonc` &rarr; **Global** (configuración del usuario aplicada a todos sus proyectos).
       - `AGENTS.md` (en la raíz del repo) &rarr; **Proyecto** (reglas y contexto específicos de ese repositorio).
       - `/etc/opencode/` o `%ProgramData%\opencode` &rarr; **Organizacional (*Managed*)** (políticas gestionadas por empresa o sistema).

---

### Ejercicio 3.2 🟡 · Configurar `opencode.jsonc` e `instructions.md` globales y medir su coste en tokens

**Enunciado:**

1. Dentro de tu carpeta global (`~/.config/opencode/`), crea `opencode.jsonc` incluyendo `"$schema"` y enlazando `"instructions.md"`.
2. Crea `instructions.md` en esa misma carpeta con reglas claras de desarrollo (respuestas concisas, código en inglés, comentarios en español solo si aportan valor, principios *Clean Code / DRY / SOLID*).
3. Sal de OpenCode (++ctrl+c++), vuelve a arrancarlo restaurando tu sesión con `opencode -c`, pide *"Crea una función para calcular el IVA de un precio"* y comprueba que respeta todas tus reglas.
4. Observa la barra de contexto y explica **por qué no debes meter 500 líneas de apuntes dentro de `instructions.md`**.

??? tip "Ver pista"
    Recuerda que `"$schema": "https://opencode.ai/config.json"` habilita validación automática en VS Code/Cursor, y que `instructions.md` viaja en la ventana de contexto de **todas** tus sesiones.

??? success "Ver solución"
    1. **Archivo `~/.config/opencode/opencode.jsonc`:**

       ```jsonc
       {
         "$schema": "https://opencode.ai/config.json",
         "instructions": [
           "instructions.md"
         ]
       }
       ```

    2. **Archivo `~/.config/opencode/instructions.md`:**

       ```markdown
       Eres un agente de codificación experto en clean code.

       - Responde de manera corta y concisa.
       - Código en inglés (nombres de variables, funciones y clases).
       - Comentarios en español, solo cuando aporten valor.
       - Prioriza simplicidad, funciones pequeñas (DRY) y principios SOLID.
       ```

    3. **Recarga y verificación:**
       Sal con ++ctrl+c++ y ejecuta `opencode -c`. Al pedir la función del IVA, verás identificadores en inglés (ej. `calculateVat(price, rate)`), respuesta breve y código limpio.
    4. **Por qué mantenerlo corto:**
       Porque `instructions.md` se inyecta en **todas las conversaciones desde el primer turno**, elevando el consumo base de tokens (por ejemplo, de ~9.7K a ~27.9K tokens con configuraciones cargadas). Un archivo gigante desperdicia dinero/cuota y acerca antes el contexto a la "zona tonta".

---

### Ejercicio 3.3 🟡 · Depuración de sintaxis en `opencode.jsonc`

**Enunciado:**
Un compañero editó su `~/.config/opencode/opencode.jsonc` y al ejecutar `opencode -c` le apareció `CommaExpected at line 3, column 3`. Revisa su archivo:

```jsonc
{
  "$schema": "https://opencode.ai/config.json"
  "instructions": [
    "instructions.md",
  ],
}
```

1. Localiza **todos** los errores de formato del archivo y escribe la versión limpia y válida.
2. Explica para qué sirve mantener la línea `"$schema"` cuando editas el archivo en VS Code o Cursor.

??? tip "Ver pista"
    Fíjate tanto en la coma que **falta** después de `"$schema"` como en las comas **sobrantes** (*trailing commas*) al final de las listas y objetos.

??? success "Ver solución"
    1. **Errores detectados:**
       - Falta una **coma** al final de la línea 2 (`"$schema": "https://opencode.ai/config.json",`).
       - Hay dos **comas sobrantes** (*trailing commas*) tras `"instructions.md"` y tras `]`.
       - **Versión corregida:**

         ```jsonc
         {
           "$schema": "https://opencode.ai/config.json",
           "instructions": [
             "instructions.md"
           ]
         }
         ```

    2. **Utilidad de `"$schema"`:** permite que el editor valide propiedades y tipos en tiempo real (mostrando subrayados rojos si algo está mal escrito) y te ofrezca **autocompletado** oficial de OpenCode.

---

### Ejercicio 3.4 🔴 · Experimento práctico de prioridad: Proyecto > Global (y *fallback* `CLAUDE.md`)

**Enunciado:**

1. Asegúrate de tener tu `instructions.md` global activo (donde las respuestas son en español).
2. Dentro de tu carpeta de práctica `practica-m2`, crea un archivo `AGENTS.md` con una regla en conflicto:
   ```markdown
   - Responde SIEMPRE en inglés.
   - Comienza todas tus respuestas con el prefijo [MODO-PROYECTO].
   ```
3. Reinicia OpenCode dentro de `practica-m2` (sesión nueva con ++ctrl+x++ ++n++), pregunta *"¿Qué es una API REST?"* y observa qué regla gana.
4. ¿Qué ocurre con el resto de reglas globales que **no** entran en conflicto (como "sé conciso")? ¿Y qué hace OpenCode si abre un proyecto que solo tiene `CLAUDE.md` y no tiene `AGENTS.md`?
5. *(Al terminar, borra ese `AGENTS.md` de prueba para dejar limpia la carpeta.)*

??? tip "Ver pista"
    Recuerda la regla de prioridad del Bloque 3: **las configuraciones se fusionan**, pero **Proyecto > Global**.

??? success "Ver solución"
    1. Al preguntar *"¿Qué es una API REST?"* tras reiniciar OpenCode en `practica-m2`, responderá **en inglés** y empezando por **`[MODO-PROYECTO]`**.
    2. **Fusión y prioridad:** las configuraciones de OpenCode **se fusionan** (no se borra lo global por completo), pero en caso de conflicto **lo definido a nivel de proyecto sobrescribe a lo global**. Por eso conserva reglas globales no contradictorias (como ser conciso) pero adopta el idioma inglés del proyecto.
    3. **Compatibilidad (`CLAUDE.md`):** si no existe `AGENTS.md` en la raíz del proyecto, OpenCode utiliza automáticamente `CLAUDE.md` como *fallback* (y también soporta `~/.claude/CLAUDE.md` a nivel global).

---

## Bloque 4 · Personalización del TUI (`tui.json`) y atajos

### Ejercicio 4.1 🟢 · Generación automática y alcance de `tui.json`

**Enunciado:**

1. Comprueba cómo generar automáticamente el archivo `~/.config/opencode/tui.json` sin crearlo a mano.
2. Ábrelo en tu editor y verifica qué dos propiedades mínimas crea OpenCode por defecto.
3. Si quisieras que un proyecto de empresa usara un tema visual diferente (por ejemplo, para distinguirlo al instante de tus proyectos personales), ¿dónde colocarías ese segundo `tui.json`?

??? tip "Ver pista"
    Basta con ejecutar un comando visual dentro de OpenCode una vez. Para el proyecto concreto, recuerda el nivel 2 de configuración (raíz del proyecto).

??? success "Ver solución"
    1. Dentro de OpenCode, ejecuta `/themes`, selecciona un tema (por ejemplo `tokyonight`) y pulsa ++enter++. OpenCode creará automáticamente `~/.config/opencode/tui.json`.
    2. **Contenido mínimo generado:**

       ```json
       {
         "$schema": "https://opencode.ai/tui.json",
         "theme": "tokyonight"
       }
       ```

    3. **Alcance por proyecto:** crea un `tui.json` en la **raíz de ese proyecto concreto**. Sobrescribirá tu tema global únicamente cuando trabajes dentro de esa carpeta.

---

### Ejercicio 4.2 🟡 · Activar notificaciones de escritorio y alertas sonoras (`attention`)

**Enunciado:**

1. Edita `~/.config/opencode/tui.json` para activar el sistema de avisos `attention` con notificaciones de escritorio, sonido habilitado, volumen `0.4` y paquete de sonidos por defecto.
2. Guarda el archivo, sal con ++ctrl+c++ y vuelve a entrar con `opencode -c`.
3. Envía una petición que tarde unos segundos (por ejemplo: *"Explícame la diferencia entre GET y POST en 4 líneas"*), cambia rápidamente de ventana al navegador y comprueba si recibes la alerta visual y sonora al finalizar.

??? tip "Ver pista"
    No olvides añadir la coma después de `"theme": "tokyonight"` antes de abrir `"attention": { ... }`.

??? success "Ver solución"
    1. **Contenido completo de `~/.config/opencode/tui.json`:**

       ```json
       {
         "$schema": "https://opencode.ai/tui.json",
         "theme": "tokyonight",
         "attention": {
           "enabled": true,
           "notifications": true,
           "sound": true,
           "volume": 0.4,
           "sound_pack": "opencode.default"
         }
       }
       ```

    2. Sal con ++ctrl+c++ y recarga con:

       ```bash
       opencode -c
       ```

    3. Al enviar la petición y cambiar de ventana, cuando el agente termine escucharás el sonido sutil del paquete `opencode.default` y verás la notificación del sistema operativo.

---

### Ejercicio 4.3 🟡 · Depuración del error clásico de `sounds` en `tui.json`

**Enunciado:**
Un alumno copió un ejemplo de internet en su `tui.json` y OpenCode le da error al arrancar o no reproduce alertas correctamente:

```json
{
  "$schema": "https://opencode.ai/tui.json",
  "theme": "tokyonight"
  "attention": {
    "enabled": true,
    "notifications": true,
    "sound": true,
    "volume": 1.5,
    "sound_pack": "opencode.default",
    "sounds": { "error": "./sounds/error.mp3" }
  }
}
```

Identifica **los 3 problemas** de este archivo y corrígelos.

??? tip "Ver pista"
    Revisa: (1) la sintaxis JSON tras `"theme"`, (2) el rango válido de `"volume"` y (3) si existe el archivo `.mp3` referenciado en `"sounds"`.

??? success "Ver solución"
    **Los 3 problemas son:**

    1. **Falta una coma** al final de `"theme": "tokyonight"`.
    2. **`"volume": 1.5` está fuera de rango:** el volumen válido va de `0.0` a `1.0` (recomendado `0.4`).
    3. **`"sounds": { "error": "./sounds/error.mp3" }`** apunta a un archivo local que no existe; debe eliminarse para que funcione `"sound_pack": "opencode.default"` sin errores.

    **Versión corregida:**

    ```json
    {
      "$schema": "https://opencode.ai/tui.json",
      "theme": "tokyonight",
      "attention": {
        "enabled": true,
        "notifications": true,
        "sound": true,
        "volume": 0.4,
        "sound_pack": "opencode.default"
      }
    }
    ```

---

### Ejercicio 4.4 🔴 · Reto integrador del Módulo 02 (Los 4 bloques sin apuntes)

**Enunciado:**
Completa el siguiente circuito de puesta a punto de principio a fin sin mirar las guías:

1. **(Bloque 1)** Crea una carpeta limpia `Desktop/OpenCode/reto-m2` y entra en ella.
2. **(Bloque 2)** Desde la terminal, comprueba tus proveedores conectados (`auth list`) y los modelos disponibles (`models`).
3. **(Bloque 1 + 4)** Inicia `opencode`, oculta y muestra la barra lateral derecha con el atajo líder, abre la paleta de comandos y selecciona un modelo `Free`.
4. **(Bloque 3 + 4)** Pide: *"Crea una función en JavaScript que sume los números pares de un array"* y verifica simultáneamente tres cosas:
    - El código está en inglés y conciso (`instructions.md`).
    - Suena el aviso al terminar (`tui.json`).
    - Revisas los tokens consumidos en la barra lateral.
5. **(Bloque 1 + 3)** Abre una sesión limpia con atajo líder, sal de OpenCode, consulta tus estadísticas acumuladas en consola con `opencode stats` y finalmente vuelve a abrir OpenCode retomando tu última sesión.

??? success "Ver solución"
    1. **Carpeta segura:**
       - Windows: `mkdir "$HOME\Desktop\OpenCode\reto-m2" -Force; cd "$HOME\Desktop\OpenCode\reto-m2"`
       - macOS/Linux: `mkdir -p ~/Desktop/OpenCode/reto-m2 && cd ~/Desktop/OpenCode/reto-m2`
    2. **Verificación CLI:**
       ```bash
       opencode auth list
       opencode models
       ```
    3. **Navegación TUI:** `opencode` &rarr; ++ctrl+x++ luego ++b++ (dos veces) &rarr; ++ctrl+p++ &rarr; `Switch model` &rarr; elegir modelo `Free`.
    4. **Comprobación de memoria + sonido:** envía el prompt, verifica nombres en inglés (`sumEvenNumbers`), respuesta breve, sonido del paquete `opencode.default` y lectura de tokens en la barra lateral.
    5. **Cierre, métricas y reanudación:**
       - Nueva sesión: ++ctrl+x++ luego ++n++
       - Salir: ++ctrl+c++
       - Ver estadísticas: `opencode stats`
       - Retomar última sesión: `opencode -c`
