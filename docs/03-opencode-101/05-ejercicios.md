---
title: "5. Batería de ejercicios (Módulo 03)"
description: 14 ejercicios prácticos clasificados por los 4 bloques del Módulo 03 con dificultad incremental, pistas y soluciones ocultas sobre TUI, contexto, Git, AGENTS.md, .ignore y Plan Mode.
---

# 5. Batería de ejercicios — OpenCode 101

Esta batería reúne **14 ejercicios prácticos** organizados según los **4 bloques del Módulo 03** para dominar el trabajo diario en la TUI: referencias físicas `@`, modo Shell `!`, control del contexto, `/undo` y `/redo` con Git, `/init`, `AGENTS.md`, `.ignore`, `Plan Mode` y auditoría de modelos.

!!! tip "Cómo trabajar esta batería en clase"
    1. Usa la tabla índice para ir al **Bloque (1, 2, 3 o 4)** correspondiente a la sesión de clase.
    2. Cada bloque avanza de menor a mayor dificultad: 🟢 **Básico** · 🟡 **Intermedio** · 🔴 **Avanzado / Reto**.
    3. Trabaja sobre una carpeta limpia (`01-demo-ejercicios`) e intenta resolver cada ejercicio **antes** de desplegar la pista o la solución oculta.

## Índice rápido por bloque

| Bloque | Tema del módulo | Ejercicios |
| :--- | :--- | :---: |
| **[Bloque 1](#bloque-1-tui-navegacion-y-gestion-del-contexto)** | [1. TUI, navegación y gestión del contexto](01-tui-y-contexto.md) | 1.1 – 1.4 |
| **[Bloque 2](#bloque-2-comandos-undo-redo-y-git)** | [2. Comandos `/undo`, `/redo` y Git](02-undo-redo-git.md) | 2.1 – 2.3 |
| **[Bloque 3](#bloque-3-init-agentsmd-y-patrones-a-ignorar)** | [3. `/init`, `AGENTS.md` y patrones a ignorar](03-init-agents-ignore.md) | 3.1 – 3.3 |
| **[Bloque 4](#bloque-4-plan-mode-build-mode-y-comparacion-de-modelos)** | [4. `Plan Mode`, `Build Mode` y comparación de modelos](04-plan-mode-y-agentes.md) | 4.1 – 4.4 |

---

## Bloque 1 · TUI, navegación y gestión del contexto

### Ejercicio 1.1 🟢 · Referencias físicas (`@`) y modo Shell (`!`)

**Enunciado:**

1. Crea una carpeta `01-demo-ejercicios` y dentro un archivo `index.html` con la plantilla básica HTML5 y un `<h1>Mi práctica</h1>`.
2. Abre OpenCode en esa carpeta y, usando el **modo Shell integrado** (sin salir de OpenCode), comprueba tu versión de Node (`node --version`) o de Git (`git --version`).
3. Sal del modo Shell y, en el siguiente mensaje normal, **adjunta físicamente `index.html`** usando `@` y pídele al agente que añada un párrafo `<p>` debajo del `<h1>` mostrando la versión que acaba de salir en la consola.

??? tip "Ver pista"
    El modo Shell se activa escribiendo `!` al inicio del prompt y se desactiva con ++backspace++ en una línea vacía. Para referenciar un archivo físico, escribe `@ind` y pulsa ++tab++.

??? success "Ver solución"
    1. Crea `index.html` con `!` + ++tab++ en tu editor y añade `<h1>Mi práctica</h1>` dentro de `<body>`.
    2. En OpenCode, escribe:

        ```bash
        !node --version
        ```

        Pulsa ++enter++ (la salida, ej. `v24.9.0`, pasa automáticamente a formar parte del historial de la conversación).

    3. Pulsa ++backspace++ con la línea vacía para salir del modo Shell.

    4. Escribe `@index.html` (pulsa ++tab++ para que quede resaltado) y envía:

        ```text
        En @index.html añade un párrafo <p> debajo del h1 indicando la versión de Node que acaba de mostrarse.
        ```

        El modelo leerá la salida del comando `!` desde el historial y editará `index.html`.

---

### Ejercicio 1.2 🟢 · Edición rápida, auto-copiado y menú `/` sensible al contexto

**Enunciado:**

1. Escribe una frase larga en el prompt de OpenCode sin enviarla:
    - Borra solo la **última palabra** usando el atajo correcto de la TUI (recuerda que `Alt+Backspace` no funciona).
    - Luego borra **toda la línea hasta el inicio** con un solo atajo.
2. Selecciona cualquier fragmento de una respuesta anterior con el ratón y comprueba qué aviso aparece en pantalla.
3. Abre una sesión completamente nueva (++ctrl+x++ ++n++) y escribe `/`. ¿Por qué **no aparecen** `/undo`, `/redo` ni `/compact` en la lista?
4. Muestra la barra lateral derecha (++ctrl+x++ ++b++) e identifica los 3 datos clave que debes supervisar en cada sesión.

??? tip "Ver pista"
    Los atajos de edición tipo Unix en la TUI usan `Ctrl` (++ctrl+w++ y ++ctrl+u++).

??? success "Ver solución"
    1. **Edición de texto en la TUI:**
       - Borrar palabra anterior: ++ctrl+w++
       - Borrar hasta el inicio de la línea: ++ctrl+u++
    2. **Auto-copiado:** al soltar la selección con el ratón aparece el aviso `Copied to clipboard` (copia automática al portapapeles).
    3. **Por qué no aparecen `/undo`, `/redo` ni `/compact` en sesión nueva:**
       Porque el menú `/` es **sensible al contexto**: solo lista acciones posibles en el estado actual, y en una sesión vacía aún no hay mensajes ni historial que compactar o revertir.
    4. **Datos clave en la barra lateral (++ctrl+x++ ++b++):**
       - **Tokens consumidos y porcentaje de contexto** (para mantenerlo bajo el 45–50 %).
       - **Costo acumulado** de la sesión.
       - **Directorio de trabajo, estado LSP y versión de OpenCode.**

---

### Ejercicio 1.3 🟡 · Diagnóstico de la "zona tonta" (`/new` vs `/compact`)

**Enunciado:**
Decide qué acción tomarías en cada uno de estos 4 escenarios y justifica tu respuesta:

1. Acabas de terminar el encabezado de tu web (contexto al 28 %) y ahora vas a empezar una tarea independiente: diseñar el pie de página y el formulario de contacto.
2. Llevas 45 minutos depurando un error complejo en el mismo módulo, el contexto llegó al **48 %** y necesitas seguir con el mismo bug sin perder el contexto técnico.
3. Un compañero lleva el contexto al **82 %** y se queja de que el modelo ignora instrucciones básicas y repite errores ya resueltos.
4. Tras ejecutar `/compact`, notas que el modelo olvidó una restricción muy puntual que mencionaste hace 20 mensajes. ¿Por qué ocurrió?

??? tip "Ver pista"
    Recuerda la regla del 45–50 %, la naturaleza *stateless* de los LLMs y quién decide qué información se conserva al ejecutar `/compact`.

??? success "Ver solución"
    1. **Nueva sesión (`/new` o ++ctrl+x++ ++n++):** al cambiar de tarea, arrastrar historial anterior solo gasta tokens y añade ruido innecesario.
    2. **Ejecutar `/compact`:** te acercas al umbral del 45–50 % y necesitas continuar exactamente la **misma tarea**. `/compact` comprime la conversación en un reporte estructurado (`Goal`, `Progress`, `Key Decisions`, `Next Steps`).
    3. **Entró en la "zona tonta" (*context rot*):** el exceso de historial acumulado degrada la precisión de un modelo *stateless*. Debe compactar o, mejor aún, iniciar una nueva sesión con el resumen limpio de lo pendiente.
    4. **Limitación de `/compact`:** es el propio **LLM** quien decide qué considera importante conservar en el resumen, por lo que detalles pequeños pueden perderse.

---

### Ejercicio 1.4 🟡 · Práctica de `/compact` y gestión completa de sesiones

**Enunciado:**

1. En una sesión con al menos 3–4 intercambios sobre `index.html`, ejecuta `/compact` y compara los tokens y el porcentaje **antes y después** en la barra lateral. Identifica al menos 4 secciones del resumen Markdown generado.
2. Abre el gestor de sesiones con ++ctrl+x++ ++l++:
    - Renombra tu sesión actual a `Practica HTML y Contexto`.
    - Crea una sesión rápida de prueba (`ping`), vuelve al gestor y **elimínala**.
3. Sal de OpenCode (++ctrl+c++) y vuelve a abrir directamente la última sesión activa desde la terminal.

??? tip "Ver pista"
    Dentro del modal `Sessions` (++ctrl+x++ ++l++), ++ctrl+r++ renombra y ++ctrl+d++ elimina. Desde terminal, usa `opencode -c`.

??? success "Ver solución"
    1. Al ejecutar `/compact`, el consumo cae drásticamente (por ejemplo, de `10.7K (5%)` a `1.4K (1%)`) y genera un resumen estructurado con secciones como `Goal`, `Constraints & Preferences`, `Progress` (`Done`, `In Progress`, `Blocked`), `Key Decisions`, `Next Steps`, `Critical Context` y `Relevant Files`.
    2. Pulsa ++ctrl+x++ luego ++l++ para abrir `Sessions`:
       - Selecciona la sesión y pulsa ++ctrl+r++ para renombrarla a `Practica HTML y Contexto`.
       - Abre una sesión nueva (++ctrl+x++ ++n++), envía `ping`, vuelve a ++ctrl+x++ ++l++, selecciónala y pulsa ++ctrl+d++ para borrarla.
    3. Sal con ++ctrl+c++ y retoma la última sesión con:

       ```bash
       opencode -c
       ```

---

## Bloque 2 · Comandos `/undo`, `/redo` y Git

### Ejercicio 2.1 🟢 · El experimento de `/undo` sin Git

**Enunciado:**

1. Dentro de una carpeta **que todavía NO tiene Git inicializado**, pídele a OpenCode que cambie el fondo de `@index.html` a azul pastel y luego en un segundo mensaje a rosa pastel.
2. Ejecuta `/undo` (o ++ctrl+x++ ++u++).
3. Comprueba tanto la conversación en OpenCode como el contenido real de `index.html` en tu editor. ¿Qué ha revertido exactamente y qué **NO** ha revertido?

??? tip "Ver pista"
    Fíjate en si OpenCode muestra solo `1 message reverted` o también líneas de archivos modificados (`index.html +1 -1`).

??? success "Ver solución"
    Sin Git inicializado, `/undo` muestra `1 message reverted` y deshace únicamente el **mensaje en el historial del chat**, **pero el archivo `index.html` en disco NO se revierte** (mantiene el color rosa pastel). OpenCode necesita un repositorio Git activo para crear instantáneas y revertir archivos reales.

---

### Ejercicio 2.2 🟡 · Activar Git y viajar en el tiempo con `/undo` y `/redo`

**Enunciado:**

1. A partir de la carpeta del ejercicio anterior, realiza los pasos obligatorios para que `/undo` y `/redo` reviertan **mensajes y archivos en disco**.
2. Pide 3 cambios consecutivos de color de fondo sobre `@index.html`: `rosa pastel` &rarr; `morado pastel` &rarr; `verde pastel`.
3. Retrocede **2 pasos** con ++ctrl+x++ ++u++ comprobando el archivo `index.html` tras cada paso, y luego avanza **1 paso** con ++ctrl+x++ ++r++.
4. ¿Cómo te indica la TUI cuando ya no quedan más pasos que rehacer al seguir pulsando ++ctrl+x++ ++r++?

??? tip "Ver pista"
    No olvides el paso obligatorio justo después de `git commit`: reiniciar OpenCode para que detecte el repositorio recién inicializado.

??? success "Ver solución"
    1. **Pasos obligatorios:**

       ```bash
       # 1. Salir de OpenCode (Ctrl+C)
       # 2. Inicializar Git y crear commit inicial
       git init
       git add .
       git commit -m "first commit"
       # 3. Reiniciar OpenCode (indispensable para activar snapshots)
       opencode
       ```

    2. Tras aplicar los 3 colores pastel (`#f8c8d8`, `#d8b4e2`, `#b4e2b4`), cada ++ctrl+x++ ++u++ muestra además del mensaje revertido el diff restaurado (`index.html +1 -1`), devolviendo el archivo real a `#d8b4e2` y luego a `#f8c8d8`.
    3. Al pulsar ++ctrl+x++ ++r++, vuelve a aplicar `#d8b4e2` tanto en el chat como en `index.html`.
    4. **Señal de fin del historial `/redo`:** cuando ya estás en el estado más reciente y vuelves a pulsar ++ctrl+x++ ++r++, la letra `r` aparece escrita en el prompt (o `/redo` desaparece del autocompletado).

---

### Ejercicio 2.3 🔴 · Re-edición de prompts tras `/undo` y límites frente a Git

**Enunciado:**

1. Realiza un cambio erróneo adrede sobre `index.html` (por ejemplo: *"Cambia el texto del h1 a Error 500"*).
2. Usa ++ctrl+x++ ++u++ para deshacerlo: observa qué aparece automáticamente en tu caja de texto del prompt, corrígelo por *"Cambia el texto del h1 a Bienvenido a OpenCode"* y reenvíalo.
3. Explica con un ejemplo concreto **por qué nunca debes confiar en `/undo` como sustituto de Git** en un proyecto real.

??? tip "Ver pista"
    Piensa qué ocurre si purgas o eliminas una sesión de OpenCode o si necesitas volver a una versión de hace dos días.

??? success "Ver solución"
    1. Al hacer ++ctrl+x++ ++u++, OpenCode revierte `index.html` y **coloca tu prompt anterior de nuevo en la caja de entrada**, listo para editarlo y reenviarlo sin volver a escribirlo desde cero.
    2. **Por qué `/undo` NO sustituye a Git:** el historial de `/undo` está atado a la sesión activa de OpenCode. Si cierras, borras o purgas la sesión, o si mezclas cambios grandes entre varios días y ramas, pierdes esa línea temporal. En desarrollo profesional siempre debes trabajar con **commits frecuentes y ramas de Git**.

---

## Bloque 3 · `/init`, `AGENTS.md` y patrones a ignorar

### Ejercicio 3.1 🟢 · Preparar `README.md` y generar `AGENTS.md` con `/init`

**Enunciado:**

1. Abre una sesión limpia (++ctrl+x++ ++n++) y crea en la raíz de `01-demo-ejercicios` un archivo `README.md` que describa el proyecto y liste como tecnologías `HTML`, `CSS`, `Tailwind CSS` y `JavaScript` (aunque todavía **no** hayas instalado Tailwind).
2. Ejecuta `/init` en OpenCode y observa qué archivos y comandos inspecciona antes de escribir `AGENTS.md`.
3. Revisa la sección `Stack` del `AGENTS.md` generado: ¿qué detalle importante debería aclarar respecto a Tailwind CSS?

??? tip "Ver pista"
    `/init` inyecta un prompt que inspecciona `README.md`, `index.html`, `git status` y `ls -la`, y contrasta lo que dice la documentación con lo que realmente existe en disco.

??? success "Ver solución"
    1. Tras crear `README.md` y lanzar `/init`, el agente lee `README.md`, `index.html` y el estado del repositorio para redactar `AGENTS.md` (`# 01-demo-ejercicios`, `## Quick start`, `## Stack`, `## Conventions`).
    2. En `## Stack`, un buen `AGENTS.md` advierte explícitamente que **Tailwind CSS figura en el `README.md` pero todavía NO está instalado ni configurado** (sin CDN ni paso de *build*), evitando que futuros agentes asuman clases de Tailwind inexistentes.

---

### Ejercicio 3.2 🟡 · Optimizar `AGENTS.md` con referencias `@` y versionarlo en Git

**Enunciado:**

1. Imagina que tu equipo redacta una guía detallada de estilos de 400 líneas llamada `style-guide.md`. ¿Deberías pegar esas 400 líneas dentro de `AGENTS.md`? Justifica tu respuesta pensando en la ventana de contexto.
2. Crea un archivo de prueba `style-guide.md` con dos reglas sencillas (por ejemplo: paleta de colores y tipografía) y añádele una referencia en `AGENTS.md` usando la sintaxis adecuada para que el agente solo lo lea cuando haga falta.
3. ¿Debes añadir `AGENTS.md` a `.gitignore` o hacer **commit en Git**? Explica por qué.

??? tip "Ver pista"
    En `AGENTS.md` puedes referenciar archivos externos con `@nombre-archivo.md`.

??? success "Ver solución"
    1. **NO pegues las 400 líneas en `AGENTS.md`:** `AGENTS.md` se carga al inicio de cada sesión y consume tokens en todos los turnos, incluso cuando no estás tocando estilos.
    2. **Referencia externa en `AGENTS.md`:**

        ```markdown
        - Para reglas detalladas de diseño y colores, consulta @style-guide.md cuando trabajes en la interfaz.
        ```

        De esta forma `AGENTS.md` sigue siendo ligero y el agente solo abre `style-guide.md` bajo demanda.

    3. **Hacer commit en Git:** `AGENTS.md` **sí debe subirse a Git** (y actualizarse conforme evolucione el stack) para que todo el equipo y todos los agentes compartan la misma memoria de proyecto.

---

### Ejercicio 3.3 🔴 · Blindar archivos con `.gitignore` vs `.ignore` (y excepciones `!`)

**Enunciado:**
Configura `01-demo-ejercicios` para cumplir estos tres requisitos a la vez:

- **Requisito A:** Crea `node_modules/no-tocar/no-tocar.js` y un archivo `.env`. Ni Git ni las búsquedas `@` de OpenCode deben rastrearlos ni sugerirlos.
- **Requisito B:** Crea `auth/auth.js`. Debe **seguirse y guardarse en Git**, pero **NO debe aparecer** en las sugerencias `@` ni búsquedas automáticas de OpenCode.
- **Requisito C (*Bonus*):** Indica qué línea escribirías dentro de `.ignore` si en otro proyecto quisieras que OpenCode **SÍ** pudiera buscar dentro de `dist/` aunque `dist/` esté en `.gitignore`.

Verifica con `@no`, `@auth` dentro de OpenCode y con `git status` en la terminal.

??? tip "Ver pista"
    `.gitignore` oculta archivos a Git **y** a OpenCode; `.ignore` oculta archivos solo a OpenCode (`ripgrep`), manteniendo el seguimiento de Git. El prefijo `!` en `.ignore` re-incluye rutas ignoradas.

??? success "Ver solución"
    1. **Archivo `.gitignore` (Requisito A):**

       ```gitignore
       node_modules
       .env
       ```

    2. **Archivo `.ignore` en la raíz (Requisito B):**

       ```gitignore
       auth/*
       ```

    3. **Verificación:**
       - En OpenCode, `@no` y `@auth` **no muestran** `node_modules/no-tocar/no-tocar.js` ni `auth/auth.js`.
       - En terminal, `git status` **ignora** `node_modules/` y `.env`, pero **sí muestra** `auth/auth.js` listo para versionar.
    4. **Requisito C (excepción en `.ignore`):**

       ```gitignore
       !dist/
       ```

---

## Bloque 4 · `Plan Mode`, `Build Mode` y comparación de modelos

### Ejercicio 4.1 🟢 · Garantía de solo lectura en `Plan Mode`

**Enunciado:**

1. Pulsa ++tab++ hasta activar el agente **`Plan`** en la barra inferior.
2. Envía el prompt: *"Necesito que instalemos Tailwind CSS en este proyecto"*.
3. Responde a la pregunta interactiva eligiendo **Tailwind Play CDN**.
4. **Prueba de seguridad:** Todavía en **`Plan`**, intenta forzarlo escribiendo *"Necesito que lo implementes y modifiques `index.html` ahora mismo"*. Comprueba qué responde y verifica que `index.html` no ha sido tocado.

??? tip "Ver pista"
    `Plan` es estrictamente de solo lectura: puede leer archivos, hacer preguntas y entregar un plan final, pero tiene bloqueadas las herramientas de edición.

??? success "Ver solución"
    1. Al preguntar en `Plan`, OpenCode lee `index.html`, `README.md` y `AGENTS.md` sin editar nada y ofrece elegir el método (`Tailwind Play CDN`, `Tailwind CLI via npm`, `Tailwind CLI binario`).
    2. Incluso al ordenarle que edite los archivos, responde que **está en Plan Mode (solo lectura)**, rechaza modificar `index.html` y entrega el **Plan final** detallando los archivos a tocar, los *trade-offs* (Play CDN es solo para aprendizaje, no producción) y los pasos de verificación.

---

### Ejercicio 4.2 🟡 · Modelos independientes por agente (`Plan` vs `Build`) e implementación

**Enunciado:**

1. Estando en **`Plan`**, selecciona con `/models` un modelo potente/razonador (o tu mejor modelo disponible).
2. Pulsa ++tab++ para cambiar a **`Build`** y selecciona con `/models` un modelo distinto (por ejemplo, un modelo más rápido o gratuito). Vuelve a pulsar ++tab++ dos veces para comprobar que **cada agente recuerda su propio modelo**.
3. En **`Build`**, aprueba el plan del ejercicio anterior escribiendo *"Ok, impleméntalo"*.
4. Comprueba que el agente crea una lista `# Todos`, añade Tailwind Play CDN en `index.html`, migra los estilos inline a clases de Tailwind y actualiza `AGENTS.md`. Abre `index.html` en el navegador y explica por qué el aviso en DevTools sobre Play CDN es normal en este proyecto.

??? tip "Ver pista"
    Recuerda que después de instalar Tailwind puedes seguir iterando en `Build` recordándole el stack (ej. *"Cambia el color de fondo a morado pastel usando Tailwind"*).

??? success "Ver solución"
    1. Al asignar modelos distintos en `Plan` y en `Build` con `/models`, OpenCode recuerda de forma independiente qué modelo corresponde a cada agente al alternar con ++tab++.
    2. Al enviar `Ok, impleméntalo` en `Build`, el agente ejecuta las tareas (`# Todos`), inserta `<script src="https://cdn.tailwindcss.com"></script>`, actualiza `<body>` para usar clases de Tailwind y documenta en `AGENTS.md` que Tailwind Play CDN ya está activo.
    3. La advertencia en la consola de DevTools indica que *Play CDN* compila JIT en el navegador y no está pensado para producción; en un proyecto de prácticas como `01-demo-ejercicios` es el comportamiento esperado.

---

### Ejercicio 4.3 🔴 · Experimento *one-shot* entre modelos y revisión con `git diff`

**Enunciado:**

1. Haz un *commit* limpio de tu estado actual antes del experimento.
2. En **`Build`**, envía un *one-shot prompt* (sin pasar por `Plan`) con un modelo: *"Añade una tarjeta de presentación centrada con mi nombre y un botón usando Tailwind en `@index.html`"*.
3. **Antes de hacer commit**, inspecciona los cambios línea por línea con `git diff` (o en **Source Control** de tu editor):
    - ¿Modificó algo que **no** le pediste (por ejemplo, cambiar estilos del `<h1>` previo o añadir configuraciones extra)?
4. Deshaz el cambio con `git checkout -- index.html` (o `/undo`), cambia a **otro modelo** con `/models` y repite exactamente el mismo prompt. Compara ambos resultados con `git diff`.

??? tip "Ver pista"
    Dos modelos distintos (o el mismo modelo en un prompt directo sin `Plan`) suelen tomar libertades creativas diferentes; por eso la auditoría con `git diff` es obligatoria.

??? success "Ver solución"
    1. Al comparar el `git diff` generado por dos modelos diferentes ante el mismo prompt, notarás diferencias en estructura HTML, clases elegidas, configuración (`tailwind.config` vs valores arbitrarios como `bg-[#d8b4e2]`) y cambios no solicitados (como añadir clases `text-3xl font-bold` al `<h1>` existente).
    2. La lección clave del Bloque 4 es que **nunca debes aprobar código a ciegas**: revisa siempre el `git diff`, descarta o ajusta las libertades no deseadas y solo entonces haz *commit*.

---

### Ejercicio 4.4 🔴 · Reto integrador del Módulo 03 (Ciclo completo profesional)

**Enunciado:**
Ejecuta un ciclo completo real de trabajo con OpenCode aplicando los 4 bloques:

1. **(Bloque 3)** Asegúrate de tener `AGENTS.md` actualizado y `.gitignore` + `.ignore` configurados.
2. **(Bloque 4)** En **`Plan`** (++tab++), diseña una pequeña mejora para `index.html` (por ejemplo: añadir un botón que alterne entre tema claro y oscuro con JavaScript). Aprueba el plan.
3. **(Bloque 4)** Cambia a **`Build`** (++tab++), implementa la mejora, pruébala en el navegador y audita todos los cambios con `git diff`.
4. **(Bloque 2)** Haz *commit* en Git (`git add . && git commit -m "Add dark mode toggle"`).
5. **(Bloque 1 + 4)** Abre una **sesión limpia** (++ctrl+x++ ++n++), verifica que el contexto volvió al mínimo y pregúntale a OpenCode:
    - *"¿Quién hizo el último cambio?"*
    - *"¿Qué hizo esa persona?"*
    Comprueba qué comandos de Git ejecuta OpenCode para darte la trazabilidad completa.

??? success "Ver solución"
    1. Tras planificar en **`Plan`**, implementar en **`Build`**, auditar con `git diff` y confirmar con `git commit`, el código queda bajo tu responsabilidad y trazado en el historial de Git.
    2. Al abrir una sesión limpia (++ctrl+x++ ++n++) y preguntar por el último cambio, OpenCode ejecutará automáticamente comandos de Git como:

       ```bash
       git log -1 --format='%an <%ae> (%ar)'
       git show --stat HEAD
       ```

       mostrando tu nombre, correo, fecha, mensaje de commit, archivos tocados y líneas añadidas/eliminadas.
