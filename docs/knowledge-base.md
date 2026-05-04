# Knowledge Base — Onboarding Claude II
Versión: 1.0
Última actualización: 2026-05-04
Uso: archivo de contexto para el tutor interactivo en Claude.ai Projects

---

## Índice

### Módulo 1 — Cowork
- [1.1 Qué es Cowork y cuándo usarlo](#11-qué-es-cowork-y-cuándo-usarlo)
- [1.2 Instalación y primer arranque](#12-instalación-y-primer-arranque)
- [1.3 Conexión con sistema de archivos local y servicios](#13-conexión-con-sistema-de-archivos-local-y-servicios)
- [1.4 Primer workflow guiado: automatizar una tarea real](#14-primer-workflow-guiado-automatizar-una-tarea-real)
- [1.5 Workflow técnico: orquestación multi-paso con validación](#15-workflow-técnico-orquestación-multi-paso-con-validación)
- [1.6 Límites, buenas prácticas y cuándo NO usar Cowork](#16-límites-buenas-prácticas-y-cuándo-no-usar-cowork)

### Módulo 2 — Claude Code
- [2.1 Qué es Claude Code y cuándo usarlo](#21-qué-es-claude-code-y-cuándo-usarlo)
- [2.2 Instalación y autenticación](#22-instalación-y-autenticación)
- [2.3 Configuración base](#23-configuración-base)
- [2.4 Workflows fundamentales](#24-workflows-fundamentales)
- [2.5 MCP servers](#25-mcp-servers)
- [2.6 Skills y subagentes](#26-skills-y-subagentes)
- [2.7 Puente al Claude Agent SDK](#27-puente-al-claude-agent-sdk)

---

# Módulo 1 — Cowork

> **Prerequisito**: haber completado el Onboarding Claude I. Este módulo asume que ya sabes usar Claude.ai (chat web, projects, prompting básico).

---

## 1.1 Qué es Cowork y cuándo usarlo

**Objetivo**: entender el lugar de Cowork en el ecosistema de herramientas de Anthropic y decidir cuándo es la opción correcta.

**Concepto**

Cowork es la app de escritorio de Anthropic. A diferencia del chat web, tiene acceso directo a tu sistema de archivos local, puede leer y escribir archivos sin que tú copies y pegues, y permite construir workflows que se ejecutan sobre carpetas, documentos y servicios conectados.

La diferencia clave con las otras dos herramientas del ecosistema:

| | Claude.ai (web) | Cowork (desktop) | Claude Code (CLI) |
|---|---|---|---|
| **Caso de uso** | Conversación, análisis, redacción | Automatización de archivos y tareas de oficina | Desarrollo de software |
| **Acceso a archivos** | Manual (adjuntar) | Directo (sistema de archivos) | Directo (codebase) |
| **Perfil de usuario** | Cualquiera | Técnico o power user | Developer / IT |
| **Interfaz** | Navegador | App de escritorio | Terminal |
| **Programabilidad** | Baja | Media (workflows) | Alta (subagentes, MCP, scripts) |

Cuándo elegir Cowork:
- Procesas lotes de archivos (PDFs, Excel, Word, CSVs) de forma recurrente
- Quieres automatizar tareas que mezclan lectura de archivos + generación de contenido + escritura de resultados
- El output final son documentos, no código
- No quieres abrir una terminal para hacer algo que no es desarrollo

Cuándo NO es Cowork (y sí lo son las alternativas):
- Tarea puntual sin archivos → chat web
- Necesitas tocar código, refactorizar, hacer review, debug → Claude Code
- Quieres un agente en producción con lógica compleja → Claude Agent SDK

**Demo**

Ejemplo de lo que Cowork hace que el chat no puede hacer sin intervención manual:

> "Lee todos los archivos `.txt` de la carpeta `inbox/`, clasifica cada uno por categoría (urgente / pendiente / informativo), y escribe un resumen en `output/resumen.md`."

En el chat web tendrías que adjuntar los archivos uno a uno. En Cowork señalas la carpeta y el workflow lo recorre automáticamente.

**Ejercicio**

Antes de continuar, responde estas tres preguntas para asegurarte de que el encaje tiene sentido en tu contexto:

1. ¿Qué tipo de archivos procesas de forma recurrente en tu trabajo? (PDFs, Excel, logs, correos exportados…)
2. ¿Tienes alguna tarea que haces a mano y que consiste en leer varios archivos y generar un resumen o clasificación?
3. ¿Cuál de las tres herramientas (chat / Cowork / Claude Code) usarías para hacer un code review automatizado de un PR?

**Checkpoint**

> ¿Para qué caso de uso concreto de tu trabajo usarías Cowork en lugar del chat web? Descríbelo en una frase.

---

## 1.2 Instalación y primer arranque

**Objetivo**: tener Cowork instalado, autenticado y funcionando en tu máquina.

**Concepto**

Cowork se distribuye como app de escritorio nativa. Requiere una cuenta Claude.ai con plan **Pro** o **Team**. No necesita Node.js ni Python instalados para funcionar, aunque sí puede ejecutar scripts de esos entornos si los tienes disponibles.

**Demo**

**macOS**

1. Descarga el instalador desde [claude.ai/download](https://claude.ai/download)
2. Abre el `.dmg` y arrastra Cowork a `/Applications`
3. Primer arranque: aparece el diálogo de permisos del sistema — concede acceso a archivos cuando lo pida
4. Inicia sesión con tu cuenta Claude.ai

**Windows**

1. Descarga el instalador `.exe` desde [claude.ai/download](https://claude.ai/download)
2. Ejecuta el instalador (puede requerir permisos de administrador)
3. En el primer arranque, Windows Defender SmartScreen puede mostrar una advertencia — haz clic en "Más información" → "Ejecutar de todas formas"
4. Inicia sesión con tu cuenta Claude.ai

**Verificación de instalación**

Al arrancar correctamente verás:
- La ventana principal de Cowork con el campo de chat
- En la barra lateral, la sección "Connections" o "Integraciones" (nombre puede variar según versión)
- Tu nombre de cuenta en la esquina superior

> **Nota**: Cowork está en desarrollo activo. Los nombres de las secciones y la disposición de la UI pueden cambiar entre versiones. Si algo no coincide con lo descrito aquí, consulta [support.claude.com](https://support.claude.com).

**Ejercicio**

1. Instala Cowork en tu máquina siguiendo los pasos del sistema operativo que uses
2. Inicia sesión con tu cuenta Pro/Team
3. Abre Cowork y escribe en el chat: `¿Qué puedes hacer con los archivos de mi sistema?`
4. Observa la respuesta — te dará una idea de las capacidades disponibles en tu versión

**Checkpoint**

> ¿Tienes Cowork abierto y autenticado? ¿Qué versión aparece en el menú Ayuda / About?

---

## 1.3 Conexión con sistema de archivos local y servicios

**Objetivo**: conectar Cowork a tu sistema de archivos y a al menos un servicio externo (Drive, Excel o Notion) para que los workflows tengan acceso a datos reales.

**Concepto**

Cowork usa **MCP (Model Context Protocol)** por debajo para conectarse a fuentes de datos. Desde la UI no necesitas saber nada de MCP — hay conectores preconstruidos — pero es útil saber que ese es el mecanismo, porque si en algún momento quieres un conector personalizado, MCP es el punto de entrada.

Las conexiones que puedes configurar desde la UI de Cowork:

- **Sistema de archivos local**: carpetas de tu máquina que Cowork puede leer/escribir
- **Google Drive**: acceso a documentos y carpetas de Drive
- **Microsoft Excel / OneDrive**: lectura de hojas de cálculo
- **Notion**: lectura y escritura de páginas y bases de datos

**Demo**

**Conectar una carpeta local**

1. En la barra lateral, ve a "Connections" (o equivalente en tu versión)
2. Selecciona "File System" → "Add folder"
3. Navega hasta la carpeta que quieres exponer (ej. `~/Documents/proyectos`)
4. Confirma. Cowork ahora puede leer y escribir en esa carpeta

**Conectar Google Drive**

1. En "Connections" → "Google Drive" → "Connect"
2. Se abre el flujo OAuth de Google en el navegador — inicia sesión y concede permisos
3. Elige qué carpetas de Drive son accesibles (recomendado: empieza con una carpeta de prueba, no todo el Drive)

**Ejercicio**

1. Conecta al menos **una carpeta local** que uses en tu trabajo (puede ser una carpeta de proyectos, de documentación, de informes…)
2. Crea dentro de esa carpeta un archivo `test.txt` con el texto: `Esto es una prueba de Cowork.`
3. En el chat de Cowork escribe: `Lee el archivo test.txt de la carpeta [nombre de tu carpeta] y dime qué contiene.`
4. Verifica que Cowork lee el archivo correctamente sin que tú hayas adjuntado nada manualmente

Si tienes Google Drive o Notion en tu stack habitual, conecta también uno de ellos.

**Checkpoint**

> ¿Cowork ha podido leer el archivo `test.txt` sin adjuntarlo manualmente? ¿Qué error has visto si algo ha fallado?

---

## 1.4 Primer workflow guiado: automatizar una tarea real

**Objetivo**: ejecutar un workflow completo de principio a fin con archivos reales de tu entorno.

**Concepto**

Un workflow en Cowork es una instrucción (o serie de instrucciones) que combina lectura de archivos, procesamiento con Claude y escritura de resultados. No hay código que escribir — la instrucción es en lenguaje natural, pero estructurada.

La clave para que funcionen bien:
- **Especifica el input**: qué carpeta, qué tipo de archivos, qué campo leer
- **Especifica el procesamiento**: qué quieres que haga Claude con cada archivo
- **Especifica el output**: dónde escribir el resultado, en qué formato

**Demo**

Workflow de ejemplo: clasificar emails exportados

Supón que tienes una carpeta `emails/` con archivos `.txt` donde cada uno es un email exportado. Quieres clasificarlos como `urgente`, `pendiente` o `informativo` y generar un resumen.

Prompt en el chat de Cowork:

```
Lee todos los archivos .txt de la carpeta emails/.
Para cada archivo:
  - Extrae el asunto (primera línea) y el cuerpo
  - Clasifícalo como: urgente / pendiente / informativo
  - Justifica la clasificación en una frase

Al terminar, escribe un archivo output/clasificacion.md con una tabla markdown:
| Archivo | Asunto | Categoría | Justificación |
```

Cowork procesará cada archivo en secuencia y escribirá el resultado.

**Ejercicio**

Elige una tarea real de tu trabajo que puedas adaptar. Algunos puntos de partida:

- **Si tienes logs**: `Lee los archivos .log de la carpeta logs/ del último día y extrae todas las líneas que contengan ERROR. Escribe un resumen en output/errores-hoy.md.`
- **Si tienes informes en PDF/Word**: `Lee los informes de la carpeta informes/ y genera un resumen ejecutivo de cada uno en output/resumenes.md.`
- **Si tienes datos en CSV**: `Lee el archivo ventas.csv, calcula el total por categoría y escribe los resultados en output/totales.md.`

Si no tienes archivos a mano, crea 3-4 archivos `.txt` de prueba con contenido inventado y ejecuta el workflow de clasificación del demo.

Pasos:
1. Define tu tarea (input + procesamiento + output)
2. Escribe el prompt en el chat de Cowork
3. Ejecuta y observa cómo procesa los archivos
4. Verifica el archivo de output generado

**Checkpoint**

> ¿El workflow ha generado el archivo de output? ¿El resultado es correcto o ha habido algo inesperado? Describe qué ha pasado.

---

## 1.5 Workflow técnico: orquestación multi-paso con validación

**Objetivo**: construir un workflow más complejo que encadena pasos, usa lógica condicional y valida resultados intermedios antes de continuar.

**Concepto**

Los workflows del apartado anterior son de un solo paso: leer → procesar → escribir. Cuando la tarea tiene lógica condicional ("si el archivo es X, haz Y; si no, haz Z") o requiere validación intermedia ("antes de escribir, comprueba que el resultado tiene sentido"), necesitas un prompt más estructurado.

Técnicas para workflows multi-paso:

1. **Instrucciones numeradas**: Claude las sigue en orden y reporta el resultado de cada paso
2. **Condiciones explícitas**: "si el campo X está vacío, escribe N/A y continúa"
3. **Validación antes de escribir**: "antes de escribir el output, lista los items que has procesado y espera confirmación"
4. **Manejo de errores**: "si no puedes leer un archivo, anótalo en un log de errores y continúa con el siguiente"

**Demo**

Workflow de reconciliación de datos (caso técnico):

```
Paso 1: Lee el archivo clientes.csv y extrae las columnas id, nombre, email.
Paso 2: Lee el archivo pedidos.csv y extrae las columnas cliente_id, importe, fecha.
Paso 3: Por cada cliente, calcula el importe total de sus pedidos.
Paso 4: Identifica clientes de clientes.csv que no tienen ningún pedido en pedidos.csv.
Paso 5: Antes de escribir el output, muéstrame un resumen de cuántos clientes has procesado
        y cuántos no tienen pedidos. Espera mi confirmación.
Paso 6 (tras confirmación): Escribe el resultado en output/reconciliacion.md con dos secciones:
  - Tabla: cliente | total_pedidos | importe_total
  - Lista: clientes sin pedidos
```

El paso 5 introduce un punto de control manual: Cowork te muestra el resumen y espera antes de escribir. Esto es útil cuando el output va a sobreescribir algo importante.

**Ejercicio**

Construye un workflow de dos o más pasos para una tarea de tu trabajo. Requisitos mínimos:

- Al menos dos archivos o fuentes de datos de input
- Al menos una condición o validación intermedia
- Un archivo de output estructurado

Si no tienes un caso claro, usa este:

Crea dos archivos de prueba:

`tareas.csv`:
```
id,titulo,estado
1,Revisar propuesta,pendiente
2,Llamar a cliente,completada
3,Enviar informe,pendiente
4,Actualizar CRM,completada
```

`responsables.csv`:
```
tarea_id,responsable
1,Ana
2,Carlos
3,Ana
4,Luis
```

Prompt:
```
Paso 1: Lee tareas.csv y responsables.csv.
Paso 2: Cruza los datos por id/tarea_id.
Paso 3: Filtra solo las tareas con estado "pendiente".
Paso 4: Muéstrame la lista de tareas pendientes con su responsable antes de continuar.
Paso 5 (tras confirmación): Escribe output/pendientes.md con la lista formateada.
```

**Checkpoint**

> ¿El punto de control del paso 4 ha funcionado? ¿Cowork ha esperado tu confirmación antes de escribir el output? ¿Qué ajustes has tenido que hacer al prompt?

---

## 1.6 Límites, buenas prácticas y cuándo NO usar Cowork

**Objetivo**: conocer los límites reales de Cowork para no llegar a ellos por sorpresa en producción.

**Concepto**

Cowork es una herramienta potente pero con límites claros. Conocerlos te permite diseñar workflows que funcionen bien y saber cuándo escalar a otra solución.

**Límites técnicos**

| Límite | Descripción |
|---|---|
| **Tamaño de archivos** | Archivos muy grandes (>10 MB por archivo, dependiendo de la versión) pueden no procesarse correctamente |
| **Número de archivos en batch** | Procesar cientos de archivos en una sola instrucción puede superar el contexto. Divide en lotes |
| **Formatos soportados** | `.txt`, `.md`, `.csv`, `.json`, `.pdf`, `.docx`, `.xlsx` — confirma soporte en tu versión para binarios |
| **Escritura concurrente** | No diseñado para workflows paralelos simultáneos; es secuencial por diseño |
| **Sin lógica de programación real** | No puede ejecutar código arbitrario sin un conector MCP específico (ej. Python runner) |
| **Sin memoria entre sesiones** | Cada conversación empieza de cero; si necesitas estado persistente, escríbelo en un archivo |

**Cuándo NO usar Cowork**

- **Datos sensibles sin medidas de seguridad**: Cowork envía el contenido de tus archivos a los servidores de Anthropic. Si los archivos contienen datos personales, financieros o sujetos a regulación (GDPR, NDA), verifica primero las políticas de uso de datos de tu plan.
- **Workflows en producción sin supervisión**: Cowork no es un scheduler ni un sistema de automatización en producción. Para eso, Claude Code con scripts o el Agent SDK son más apropiados.
- **Tareas que requieren ejecución de código con efectos secundarios**: si necesitas ejecutar código que modifica bases de datos, llama a APIs externas con escritura o despliega cosas, el riesgo de un error sin control es alto. Usa Claude Code donde tienes más control y puedes revisar el código antes de ejecutarlo.
- **Lógica condicional compleja o ramificada**: cuando el workflow tiene más de 3-4 ramificaciones dependientes de datos, un script es más fiable que instrucciones en lenguaje natural.

**Buenas prácticas**

1. **Siempre trabaja con una carpeta de output separada**: nunca escribas resultados directamente sobre los archivos de input. Usa siempre `output/` o una carpeta dedicada.
2. **Empieza con un archivo de prueba antes de procesar el lote completo**: valida que el workflow hace lo que esperas en un solo archivo antes de lanzarlo sobre 50.
3. **Usa puntos de control en workflows críticos**: pide a Cowork que te muestre un resumen antes de escribir si el output va a sobreescribir algo importante.
4. **Documenta el prompt del workflow**: guarda los prompts que funcionan en un archivo `.md` dentro del repo. Son tus "scripts" reutilizables.
5. **Versiona los outputs importantes**: si el resultado de un workflow es un documento que vas a usar, cópialo o dale nombre con fecha (`informe-2025-05-04.md`).

**Ejercicio**

Revisa el workflow que construiste en 1.4 o 1.5 y aplica al menos dos de las buenas prácticas:

1. Asegúrate de que escribe en una carpeta `output/` separada
2. Añade un punto de control antes de la escritura final
3. Guarda el prompt en un archivo `workflows/nombre-del-workflow.md`

**Checkpoint — Cierre del Módulo 1**

Antes de pasar al Módulo 2, confirma que puedes responder estas preguntas:

1. ¿En qué se diferencia Cowork de Claude Code para un desarrollador?
2. ¿Qué pasa si le dices a Cowork que procese una carpeta con 200 archivos de 50 MB cada uno?
3. ¿Por qué no deberías usar Cowork para un workflow automático que modifica una base de datos de producción?
4. ¿Dónde guardarías los prompts de workflows que quieres reutilizar?

✓ Si puedes responder las cuatro con seguridad, el Módulo 1 está completo. Pasamos a Claude Code.

---

# Módulo 2 — Claude Code

> **Prerequisito**: haber completado el Módulo 1 (Cowork). Este módulo asume que ya tienes intuición sobre cómo Claude trabaja con archivos y workflows. Si llegaste aquí directamente, funciona igualmente, pero el salto conceptual es mayor.

---

## 2.1 Qué es Claude Code y cuándo usarlo

**Objetivo**: entender qué hace diferente a Claude Code frente a otras herramientas de IA para desarrollo, y decidir cuándo es la opción correcta para cada tarea.

**Concepto**

Claude Code es un agente de desarrollo que vive en tu terminal. No es un plugin de IDE ni un asistente de autocompletado — es un proceso que puede leer tu codebase completo, ejecutar comandos, escribir y modificar archivos, correr tests, y encadenar todo eso de forma autónoma hasta completar una tarea.

La diferencia no es el modelo subyacente (aunque también usa Claude Sonnet/Opus). La diferencia es el nivel de agencia: Claude Code puede actuar sobre tu entorno, no solo sugerirte qué escribir.

**Comparativa real con las alternativas**

| | Claude Code | Cursor / Windsurf | GitHub Copilot | Cline |
|---|---|---|---|---|
| **Tipo** | CLI agentic | IDE (fork de VS Code) | Plugin de IDE | Plugin de VS Code |
| **Modelo base** | Claude | Claude / GPT-4o / Gemini | GPT-4o | Cualquiera (configurable) |
| **Autocompletado inline** | No | Sí | Sí | No |
| **Agencia real** | Alta — ejecuta comandos | Media — sugiere, aplica con confirmación | Baja — inline + chat | Alta — similar a Claude Code |
| **Contexto de codebase** | Completo (indexa el repo) | Completo | Parcial (ventana de contexto) | Completo |
| **MCP / integraciones** | Sí (nativo) | Limitado | No | Sí |
| **Sin IDE** | Sí — funciona en cualquier terminal | No | No | No |
| **Precio** | Incluido en Claude Pro/Team | Suscripción propia | Suscripción propia | Gratis (pagas el API) |

**Cuándo Claude Code gana**

- Tareas que van más allá del archivo actual: refactors de múltiples archivos, cambios de arquitectura, migraciones
- Workflows que combinan código + comandos de shell + tests: Claude Code puede hacer `npm test`, ver el error, corregirlo y volver a correr
- Cuando no quieres depender de un IDE concreto: funciona igual en VS Code, en una sesión SSH, en un servidor remoto
- Exploración de codebases desconocidos: puedes pedirle que te explique cómo está montada una feature entera trazando la ejecución
- Integración con herramientas externas vía MCP: GitHub, Linear, bases de datos, APIs propias

**Cuándo NO es Claude Code**

- Necesitas autocompletado inline mientras escribes → Copilot o Cursor
- Tu equipo trabaja en un IDE y quiere una experiencia integrada sin configuración → Cursor o Copilot
- La tarea es muy acotada (renombrar una variable, generar un test unitario simple) → el chat de Claude.ai o Copilot es más rápido
- Entorno con restricciones de seguridad que no permiten instalar herramientas en el servidor → evalúa primero si puedes ejecutarlo en local

**Los tres juntos: Claude.ai + Cowork + Claude Code**

No son excluyentes. El esquema habitual para un perfil técnico:

```
Claude.ai (web)     → Conversación, brainstorming, análisis de documentos
Cowork (desktop)    → Automatización de archivos y tareas de oficina
Claude Code (CLI)   → Todo lo que toca código y sistemas
```

Un ejemplo real: un consultor técnico podría usar Claude.ai para redactar una propuesta, Cowork para procesar los datos de un informe Excel del cliente, y Claude Code para implementar el POC que va con la propuesta.

**Demo**

Diferencia entre un IDE AI y Claude Code para la misma tarea:

Con Copilot en VS Code: abres el archivo, escribes un comentario describiendo la función, el autocompletado sugiere la implementación línea a línea. Tú guías el proceso editando activamente.

Con Claude Code en terminal:
```bash
claude "Refactoriza el módulo auth/ para usar JWT en lugar de sesiones. 
Actualiza los tests correspondientes y verifica que pasan."
```
Claude Code lee `auth/`, entiende la estructura actual, escribe los cambios en múltiples archivos, corre los tests y te reporta el resultado. Tú revisas el diff.

**Ejercicio**

Antes de instalar nada, responde estas preguntas para calibrar tu punto de partida:

1. ¿Qué herramienta de IA usas hoy en tu flujo de desarrollo? ¿Qué te falta de ella?
2. ¿Tienes alguna tarea recurrente que implica modificar varios archivos a la vez?
3. ¿Usas terminal habitualmente o prefieres trabajar desde el IDE?

**Checkpoint**

> ¿Para qué tarea concreta de tu trabajo diario probarías Claude Code antes que tu herramienta actual? ¿Por qué esa y no otra?

---

## 2.2 Instalación y autenticación

**Objetivo**: tener Claude Code instalado, autenticado y ejecutando tu primer comando en un proyecto real.

**Concepto**

Claude Code es un paquete npm global. Una vez instalado, el comando `claude` está disponible en cualquier directorio. La autenticación usa OAuth con tu cuenta Claude.ai — no necesitas gestionar API keys manualmente si tienes un plan Pro o Team.

> ⚠️ Verifica en docs.claude.com — este detalle cambia con frecuencia.

**Demo**

**Prerrequisitos**

Verifica antes de instalar:

```bash
node --version    # necesitas >= 18.0.0
npm --version     # cualquier versión reciente vale
```

Si no tienes Node >= 18:
- macOS: `brew install node` o descarga desde nodejs.org
- Windows: descarga el instalador LTS desde nodejs.org
- Linux: usa `nvm` para gestionar versiones

```bash
# instalar nvm (macOS/Linux)
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash
nvm install 18
nvm use 18
```

**Instalación**

```bash
npm install -g @anthropic-ai/claude-code
```

Verifica que está instalado:

```bash
claude --version
```

> ⚠️ Verifica en docs.claude.com — el nombre del paquete y las flags disponibles cambian con frecuencia.

**Autenticación**

```bash
claude login
```

Se abre el navegador con el flujo OAuth de Claude.ai. Inicia sesión con tu cuenta Pro o Team. Tras autorizar, vuelve a la terminal — ya estás autenticado.

Verifica la autenticación:

```bash
claude --version
# debe mostrar la versión sin error de auth
```

**Primer comando**

Navega a cualquier carpeta de proyecto que tengas a mano:

```bash
cd ~/proyectos/mi-proyecto
claude
```

Sin argumentos, `claude` abre el modo interactivo: un REPL donde puedes escribir instrucciones en lenguaje natural. Escribe `/help` para ver los comandos disponibles.

Para ejecutar una instrucción directa sin modo interactivo:

```bash
claude "Explícame la estructura general de este proyecto en 5 puntos"
```

> ⚠️ Verifica en docs.claude.com — los flags y modos de invocación evolucionan entre versiones.

**Ejercicio**

1. Verifica que tienes Node >= 18 instalado
2. Instala Claude Code con `npm install -g @anthropic-ai/claude-code`
3. Ejecuta `claude login` y completa el flujo OAuth
4. Navega a un proyecto tuyo (cualquiera — un repo de trabajo, un proyecto personal, lo que tengas)
5. Ejecuta: `claude "Lista los 3 archivos más importantes de este proyecto y explica qué hace cada uno"`
6. Lee la respuesta y observa qué ha entendido del proyecto sin que tú le explicaras nada

**Checkpoint**

> ¿Claude Code ha identificado correctamente los archivos clave de tu proyecto? ¿Qué versión devuelve `claude --version`?

---

## 2.3 Configuración base

**Objetivo**: entender el sistema de configuración de Claude Code y crear un `CLAUDE.md` propio que mejore la calidad de todas las interacciones en tu proyecto.

**Concepto**

Claude Code tiene tres capas de configuración:

1. **`CLAUDE.md`** — instrucciones en lenguaje natural para Claude sobre tu proyecto específico. Es la pieza más importante y la que más impacto tiene en la calidad del output.
2. **Settings** — configuración técnica (modelo, permisos, tokens). Vive en `~/.claude/settings.json` (global) o `.claude/settings.json` (por proyecto).
3. **Permisos** — qué acciones puede ejecutar Claude Code de forma autónoma sin pedirte confirmación.

**`CLAUDE.md`: por qué es la pieza más importante**

Sin `CLAUDE.md`, Claude Code solo puede inferir el contexto de tu proyecto leyendo el código. Con un buen `CLAUDE.md`, sabe:
- Qué convenciones de código seguís
- Qué comandos usar para correr tests, builds y linting
- Qué partes del código son sensibles o no debe tocar sin confirmación
- El contexto de negocio que no está en el código

La diferencia en calidad es significativa. Un `CLAUDE.md` bien escrito equivale a tener un desarrollador nuevo que ya sabe cómo funciona el proyecto antes de su primer día.

**Estructura recomendada de `CLAUDE.md`**

```markdown
# [Nombre del proyecto]

## Qué es este proyecto
[Una o dos frases. Qué hace, para quién, en qué fase está.]

## Comandos esenciales
[Los comandos que Claude Code usará para validar su trabajo]

## Estructura del proyecto
[Mapa de carpetas con una línea de descripción por carpeta]

## Convenciones de código
[Lo que no se deduce del linter: patrones de naming, cómo se organizan los tests, qué abstracciones usáis]

## Contexto de negocio
[Lo que el código no dice: por qué existe cierta decisión, qué módulos son críticos en producción]

## Lo que NO hacer
[Archivos que no tocar, patrones prohibidos, decisiones ya tomadas que no se cuestionan]
```

**Demo**

Ejemplo de `CLAUDE.md` para un proyecto de API REST con Node.js:

```markdown
# API de gestión de pedidos

## Qué es este proyecto
API REST en Express para el sistema interno de gestión de pedidos de Acme Corp.
En producción desde 2023. Migración a TypeScript en curso (rama feat/ts-migration).

## Comandos esenciales
npm test              # Jest, todos los tests
npm run test:unit     # solo tests unitarios
npm run lint          # ESLint + Prettier
npm run build         # compila TypeScript (si estás en la rama de migración)

## Estructura del proyecto
src/
  routes/     → definición de endpoints, sin lógica de negocio
  services/   → lógica de negocio, aquí va casi todo
  models/     → schemas de Mongoose
  middleware/ → auth, validación, error handling
  utils/      → funciones puras reutilizables
tests/
  unit/       → tests de services y utils, sin base de datos
  integration/ → tests con MongoDB en memoria (mongodb-memory-server)

## Convenciones de código
- Services devuelven objetos, nunca res/req — el routing es responsabilidad de las rutas
- Errores: usa AppError(message, statusCode) de src/utils/errors.js, nunca throw Error() directamente
- Tests unitarios: un archivo por service, mismo nombre con .test.js
- No uses async/await en rutas — ya hay un wrapper asyncHandler en middleware/

## Contexto de negocio
- El módulo orders/ es el más crítico. Cualquier cambio necesita pasar por los tests de integración.
- La autenticación usa JWT con refresh tokens. El flujo está en services/auth.js. No refactorices sin preguntar.
- pedidos con estado "facturado" son inmutables — no pueden modificarse por ningún endpoint.

## Lo que NO hacer
- No toques src/legacy/ — código heredado que se elimina en Q3, no lo refactorices
- No cambies el schema de orders sin migración explícita
- No instales nuevas dependencias sin confirmar primero
```

**Permisos**

Por defecto, Claude Code pide confirmación antes de ejecutar comandos de shell que modifiquen el sistema. Puedes ver y ajustar esto en settings:

```json
// ~/.claude/settings.json
{
  "permissions": {
    "allow": [
      "Bash(npm test)",
      "Bash(npm run lint)",
      "Bash(git status)",
      "Bash(git diff)"
    ],
    "deny": [
      "Bash(git push*)",
      "Bash(rm -rf*)"
    ]
  }
}
```

> ⚠️ Verifica en docs.claude.com — la sintaxis de permisos cambia con frecuencia entre versiones.

**Settings relevantes**

```json
// ~/.claude/settings.json
{
  "model": "claude-opus-4-5",
  "maxTokens": 8192,
  "verbose": false
}
```

- `model`: por defecto usa Sonnet. Cambia a Opus para tareas complejas de arquitectura o razonamiento. Haiku para tareas simples y rápidas.
- `verbose`: útil para debug — muestra el razonamiento interno de Claude Code.

> ⚠️ Verifica en docs.claude.com — los identificadores de modelo cambian cuando se publican nuevas versiones.

**Ejercicio**

1. Crea un `CLAUDE.md` en la raíz del proyecto que usaste en el ejercicio 2.2
2. Incluye al menos: qué es el proyecto, los comandos para correr tests y lint, y una sección "Lo que NO hacer" con al menos una restricción real
3. Guarda el archivo y ejecuta: `claude "Lee el CLAUDE.md y dime qué has entendido del proyecto"`
4. Verifica que Claude Code ha integrado la información del `CLAUDE.md` en su respuesta
5. Opcional: ajusta los permisos en `settings.json` para que `npm test` y `git status` no requieran confirmación

**Checkpoint**

> Comparte los tres puntos más importantes de tu `CLAUDE.md`. ¿Claude Code ha cambiado su comportamiento respecto a antes de tenerlo?

---

## 2.4 Workflows fundamentales

**Objetivo**: dominar los cinco patrones de uso más frecuentes de Claude Code en trabajo real de desarrollo.

**Concepto**

Claude Code no tiene un único modo de uso — hay patrones distintos según la tarea. La diferencia entre usarlo bien y usarlo mal está en cómo le das el contexto y cuánto control delegas. Más agencia no siempre es mejor: en tareas críticas, pídele que te muestre el plan antes de ejecutar.

---

### Workflow 1 — Explorar un codebase nuevo

**Cuándo**: llegas a un repositorio que no conoces y necesitas entenderlo antes de tocar nada.

**Demo**

```bash
cd /ruta/al/repo-nuevo
claude "Analiza este codebase y dame:
1. Qué hace la aplicación en una frase
2. El stack tecnológico completo
3. Los 5 archivos más importantes y por qué
4. El flujo de una request típica de principio a fin
5. Qué partes parecen más frágiles o con deuda técnica"
```

Para ir más profundo en una parte concreta:

```bash
claude "Traza el flujo completo de autenticación: desde que llega la request 
hasta que se valida el token y se llama al handler. Muestra los archivos 
y líneas relevantes."
```

**Ejercicio**

Busca un repositorio open source que uses o conozcas (o usa uno de trabajo). Ejecuta el primer prompt de exploración y verifica si la descripción que da Claude Code coincide con tu conocimiento del proyecto. Si hay algo que no ha captado bien, corrígelo y observa cómo actualiza su entendimiento.

**Checkpoint**

> ¿Ha identificado correctamente el stack y el flujo principal? ¿Qué ha pasado por alto?

---

### Workflow 2 — Refactor guiado

**Cuándo**: quieres mejorar código existente sin cambiar el comportamiento externo.

**Demo**

El patrón correcto: especifica qué refactorizar, por qué, y qué restricciones tiene.

```bash
claude "Refactoriza la función processOrder() en src/services/orders.js.
Problemas actuales:
- Hace demasiadas cosas (validación, cálculo de precio, actualización de stock, notificación)
- No tiene tests propios porque es imposible de mockear

Objetivo: extraer responsabilidades en funciones más pequeñas y testeables.
Restricciones:
- La interfaz pública de processOrder() no puede cambiar (la llaman 3 rutas)
- No toques los tests existentes, solo asegúrate de que siguen pasando
Muéstrame el plan antes de escribir código."
```

Claude Code debería responderte con el plan de refactor. Revísalo, corrígelo si es necesario, y entonces confirma con: `"adelante con el plan"`.

**Lo que NO hacer**:

```bash
# demasiado vago — el resultado será mediocre
claude "Refactoriza orders.js"
```

**Ejercicio**

Elige una función de tu proyecto que tenga más de 50 líneas o más de una responsabilidad. Usa el patrón del demo: describe los problemas, el objetivo y las restricciones. Pide el plan antes del código. Evalúa si el plan tiene sentido antes de confirmar.

**Checkpoint**

> ¿El plan de refactor ha capturado los problemas reales de la función? ¿Has tenido que corregir algo antes de confirmar?

---

### Workflow 3 — Debug

**Cuándo**: tienes un error que no entiendes o que has intentado resolver sin éxito.

**Demo**

El patrón eficaz: da el error exacto, el contexto de cómo reproducirlo y lo que ya has probado.

```bash
claude "Tengo este error al ejecutar npm test:

TypeError: Cannot read properties of undefined (reading 'userId')
    at OrderService.createOrder (src/services/orders.js:47:23)
    at Object.<anonymous> (tests/unit/orders.test.js:32:5)

El test que falla es el de la línea 32 de orders.test.js. 
Lo he revisado y el objeto order que paso tiene userId definido.
Ya he comprobado que no es un problema de async/await.

Analiza el código relevante y dime qué está pasando."
```

Claude Code leerá `src/services/orders.js` y el test, y diagnosticará la causa real.

Si tras el primer diagnóstico sigue sin funcionar:

```bash
claude "He aplicado tu fix pero el error persiste. Ahora el stack trace es:
[nuevo stack trace]
¿Qué más puede estar causando esto?"
```

**Lo que NO hacer**:

```bash
# sin contexto, Claude Code solo puede adivinar
claude "¿Por qué falla mi test?"
```

**Ejercicio**

Busca un error real que hayas tenido recientemente (o uno que tengas ahora). Usa el patrón: error exacto, contexto de reproducción, lo que ya has probado. Observa si Claude Code llega al mismo diagnóstico que tú o si encuentra algo que no habías considerado.

**Checkpoint**

> ¿Claude Code ha identificado la causa correcta? Si no, ¿qué parte del contexto faltaba para que llegara al diagnóstico correcto?

---

### Workflow 4 — Feature nueva

**Cuándo**: tienes una especificación (o una idea) y quieres ir de descripción a código listo para review.

**Demo**

El patrón: descripción funcional + restricciones técnicas + qué quieres de output.

```bash
claude "Implementa un endpoint para exportar pedidos en formato CSV.

Especificación:
- GET /api/orders/export
- Parámetros opcionales: dateFrom, dateTo (ISO 8601), status (pending/shipped/delivered)
- El CSV debe incluir: id, fecha, cliente, importe, estado
- Requiere autenticación (usa el middleware auth que ya existe)
- Si no hay pedidos en el rango, devuelve un CSV vacío con headers, no un 404

Restricciones técnicas:
- Sigue el patrón de las rutas existentes en src/routes/
- Usa el servicio OrderService para la consulta, no accedas a Mongoose directamente desde la ruta
- Incluye tests de integración para los casos: sin filtros, con filtro de fechas, sin resultados

Entregables: ruta, actualización del service, tests. Muéstrame el plan primero."
```

**Ejercicio**

Define una feature pequeña que necesites en alguno de tus proyectos. Usa el patrón: especificación funcional, restricciones técnicas, entregables esperados. Si no tienes nada a mano, implementa en el proyecto de ejercicio del módulo: un endpoint `GET /health` que devuelva el estado del servidor y la versión de la app.

**Checkpoint**

> ¿El código generado sigue las convenciones del proyecto? ¿Los tests cubren los casos edge que importan?

---

### Workflow 5 — Code review

**Cuándo**: quieres una segunda opinión sobre código antes de mergear, o quieres entender código que has heredado.

**Demo**

```bash
# review de un diff concreto
git diff main..feat/nueva-feature | claude "Haz un code review de este diff.
Foco en:
1. Bugs potenciales o edge cases no cubiertos
2. Problemas de seguridad (SQL injection, XSS, auth bypasses)
3. Violaciones de las convenciones del proyecto (lee el CLAUDE.md)
4. Performance: queries N+1, operaciones innecesarias
No menciones nitpicks de estilo si el linter ya los cubre."
```

```bash
# review de un archivo específico
claude "Revisa src/services/payments.js con foco en seguridad.
¿Hay algún escenario donde el pago podría procesarse sin validación correcta?"
```

**Interpretar el output**

Claude Code tiende a ser exhaustivo en los reviews. Prioriza las observaciones por impacto:
- **Bugs y seguridad**: actúa siempre
- **Lógica incorrecta**: actúa siempre
- **Convenciones**: actúa si el equipo lo requiere
- **Mejoras de legibilidad**: a criterio

Si algo del review no tiene sentido en tu contexto, pide que justifique:

```bash
claude "¿Por qué es un problema el punto 3? En este proyecto usamos ese patrón 
intencionalmente porque [razón]. ¿Sigue siendo un problema?"
```

**Ejercicio**

Toma un PR reciente (tuyo o de un compañero) o cualquier archivo que hayas modificado esta semana. Pasa el diff por Claude Code con el prompt de review. Identifica si hay algo que no habías visto y si hay algo que Claude Code haya marcado como problema que no lo sea en tu contexto.

**Checkpoint — Cierre parcial del Módulo 2**

Has cubierto la instalación, la configuración base y los cinco workflows fundamentales. Antes de continuar con MCP, skills y subagentes, confirma:

1. ¿Tienes Claude Code instalado y autenticado?
2. ¿Tienes un `CLAUDE.md` real en al menos un proyecto tuyo?
3. ¿Has ejecutado al menos uno de los cinco workflows en código real?

✓ Si las tres son sí, continúa con el submódulo 2.5 (MCP servers).

---

## 2.5 MCP servers

**Objetivo**: conectar Claude Code a herramientas externas reales (GitHub, bases de datos, gestores de tareas) y saber diagnosticar cuando una conexión MCP falla.

**Concepto**

MCP (Model Context Protocol) es el protocolo que permite a Claude Code conectarse con sistemas externos. Un MCP server es un proceso que actúa de intermediario: expone herramientas (funciones) y recursos (datos) que Claude Code puede usar durante una sesión.

Sin MCP, Claude Code solo puede leer y escribir archivos locales y ejecutar comandos de shell. Con MCP, puede hacer un `git push`, crear un issue en Linear, consultar una tabla de tu base de datos o leer mensajes de Slack — todo desde la misma sesión de terminal.

La arquitectura es simple:

```
Claude Code  ←→  MCP server  ←→  API externa / sistema
```

Cada MCP server es un proceso independiente que arranca cuando Claude Code lo necesita. Tú los configuras en `settings.json`; Claude Code los gestiona automáticamente.

> ⚠️ Verifica en docs.claude.com — el ecosistema de MCP servers evoluciona rápido. Nuevos servers oficiales y de comunidad aparecen con frecuencia.

**Demo**

**Configuración de MCP servers en `settings.json`**

```json
// ~/.claude/settings.json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "ghp_tutoken"
      }
    },
    "postgres": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-postgres",
               "postgresql://usuario:password@localhost:5432/mi_db"]
    },
    "linear": {
      "command": "npx",
      "args": ["-y", "@linear/mcp-linear"],
      "env": {
        "LINEAR_API_KEY": "lin_api_tutoken"
      }
    }
  }
}
```

> ⚠️ Verifica en docs.claude.com — los nombres de paquetes y la estructura de configuración cambian entre versiones.

**Servers útiles para un dev**

| Server | Paquete | Qué permite |
|---|---|---|
| GitHub | `@modelcontextprotocol/server-github` | Leer repos, PRs, issues; crear y comentar issues |
| PostgreSQL | `@modelcontextprotocol/server-postgres` | Queries de lectura a tu base de datos |
| SQLite | `@modelcontextprotocol/server-sqlite` | Leer y escribir en SQLite local |
| Linear | `@linear/mcp-linear` | Crear y actualizar issues, leer proyectos |
| Filesystem (extendido) | `@modelcontextprotocol/server-filesystem` | Acceso más granular al sistema de archivos |
| Fetch | `@modelcontextprotocol/server-fetch` | Hacer HTTP requests a APIs externas |

**Uso en conversación**

Una vez configurado el server de GitHub, Claude Code puede usarlo sin que tú hagas nada especial:

```bash
claude "Lista los PRs abiertos en este repo que lleven más de 5 días sin actividad"
```

```bash
claude "Crea un issue en GitHub con el título 'Fix: null pointer en OrderService' 
y añade la etiqueta 'bug'. El cuerpo debe incluir el stack trace que está en 
el archivo logs/error-2025-05-01.log"
```

**Cómo saber si un MCP está funcionando**

Ejecuta Claude Code con el flag verbose:

```bash
claude --verbose "¿Qué herramientas MCP tienes disponibles?"
```

Claude Code lista los servers activos al inicio de la sesión en modo verbose. Si un server falla al arrancar, verás el error en ese output.

Para debug más detallado:

```bash
# arranca el server MCP manualmente para ver si tiene errores propios
npx @modelcontextprotocol/server-github
```

Si el server arranca sin error, el problema está en la configuración del `settings.json`. Si falla, es un problema del propio server (dependencias, token inválido, etc.).

Señales de que un MCP no está funcionando:
- Claude Code dice que no tiene acceso a GitHub/Linear/etc. cuando debería tenerlo
- El output verbose no lista el server al inicio
- Claude Code intenta la operación pero devuelve error de permisos o autenticación

**Ejercicio**

1. Configura el MCP server de GitHub en tu `~/.claude/settings.json`
   - Crea un token en GitHub: Settings → Developer settings → Personal access tokens → Fine-grained tokens
   - Permisos mínimos: `contents: read`, `issues: write`, `pull-requests: read`
2. Verifica la configuración con `claude --verbose "¿Qué repos de GitHub puedes ver?"`
3. Ejecuta: `claude "Lista los últimos 5 commits del repo actual con autor y mensaje"`
4. Si tienes Linear o una base de datos local, configura uno de esos servers también

**Checkpoint**

> ¿El server de GitHub está activo y Claude Code puede listar commits o PRs de tu repo? Si ha fallado, ¿qué error has visto en el output verbose?

---

## 2.6 Skills y subagentes

**Objetivo**: entender cuándo crear un skill o usar subagentes para automatizar workflows complejos o repetitivos.

**Concepto**

Claude Code tiene dos mecanismos para ir más allá de la conversación puntual:

- **Skills**: instrucciones reutilizables que definen cómo abordar un tipo de tarea. Son archivos Markdown que Claude Code lee antes de ejecutar ese tipo de tarea.
- **Subagentes**: instancias paralelas de Claude Code que ejecutan subtareas de forma independiente y reportan resultados al agente principal.

La distinción clave:

| | Skill | Subagente |
|---|---|---|
| **Qué es** | Conjunto de instrucciones reutilizables | Instancia paralela de Claude Code |
| **Cuándo usarlo** | Tarea que haces frecuentemente y quieres que siempre siga el mismo proceso | Tarea que se puede dividir en partes independientes y paralelas |
| **Cómo se activa** | Claude Code lo lee si está en la carpeta `.claude/skills/` | Tú lo pides explícitamente en la instrucción |
| **Overhead** | Bajo — es solo un archivo Markdown | Medio — consume contexto adicional |

**Skills**

Un skill es un archivo `.md` en `.claude/skills/` que describe cómo hacer algo. Claude Code lo usa como instrucciones base cuando la tarea encaja con ese skill.

Estructura de un skill:

```markdown
# nombre-del-skill

## Cuándo usar este skill
[Descripción del tipo de tarea que activa este skill]

## Proceso
[Pasos que Claude Code debe seguir, en orden]

## Criterios de calidad
[Cómo saber si el resultado es correcto]

## Lo que NO hacer
[Errores comunes o restricciones específicas]
```

Ejemplo — skill de code review:

```markdown
# code-review

## Cuándo usar este skill
Cuando se pida revisar código, un PR o un diff.

## Proceso
1. Lee el diff o los archivos indicados
2. Identifica problemas por categoría: bugs, seguridad, performance, convenciones
3. Para cada problema: describe el issue, su severidad (alta/media/baja) y una solución concreta
4. Al final: un resumen de los puntos más importantes y si el código está listo para merge

## Criterios de calidad
- No marcar como problema algo que el linter ya cubre
- Cada observación debe tener una solución concreta, no solo la descripción del problema
- Severidad alta: solo bugs reales, problemas de seguridad y lógica incorrecta

## Lo que NO hacer
- No sugerir refactors grandes fuera del scope del PR
- No comentar sobre decisiones de arquitectura ya tomadas salvo que sean un bloqueante
```

**Cuándo crear un skill vs pedir en conversación**

Crea un skill cuando:
- Haces ese tipo de tarea más de una vez por semana
- Quieres que el proceso sea consistente entre sesiones
- El proceso tiene más de 3-4 pasos que siempre olvidas especificar

No necesitas skill cuando:
- Es una tarea puntual que no repetirás
- El contexto de la tarea cambia tanto que el skill sería demasiado genérico
- La tarea es simple y una frase en la conversación es suficiente

**Subagentes**

Un subagente es útil cuando tienes una tarea que se divide en partes independientes que podrían ejecutarse en paralelo. Claude Code puede instanciar subagentes para cada parte y agregar los resultados.

> ⚠️ Verifica en docs.claude.com — la API de subagentes y su sintaxis exacta cambian con frecuencia.

**Demo**

Ejemplo: subagente que revisa PRs abiertos y crea issues en Linear para los que necesitan atención.

Prompt en conversación:

```bash
claude "Actúa como un agente de revisión de PRs.

1. Usa el MCP de GitHub para listar los PRs abiertos en este repo
2. Para cada PR que lleve más de 3 días sin revisión:
   a. Lee el diff del PR
   b. Evalúa si hay algo que bloquee el merge (bugs obvios, tests que faltan, conflictos)
   c. Si hay un bloqueante, crea un issue en Linear con:
      - Título: 'PR #[número] necesita atención: [motivo]'
      - Descripción: resumen del PR y el bloqueante encontrado
      - Etiqueta: 'review-needed'
3. Al final, dame un resumen: cuántos PRs has revisado, cuántos issues has creado y por qué"
```

Para paralelizar explícitamente:

```bash
claude "Lanza un subagente por cada PR abierto en este repo. 
Cada subagente debe: leer el diff, evaluar si hay bloqueantes, 
y devolver su evaluación. Cuando todos terminen, agrega los resultados 
y crea los issues en Linear para los PRs que necesiten atención."
```

**Ejercicio**

1. Crea tu primer skill: un archivo `.claude/skills/code-review.md` con el proceso de review que quieres que Claude Code siga en tu proyecto. Adapta el ejemplo del demo a tus convenciones reales.
2. Pruébalo: `claude "Haz un code review del último commit usando el skill code-review"`
3. Si tienes GitHub MCP configurado, prueba el workflow de revisión de PRs del demo (aunque tengas pocos PRs abiertos — sirve con uno)

**Checkpoint**

> ¿El skill de code review ha seguido el proceso que definiste? ¿Hay algún paso que hayas tenido que ajustar porque no funcionaba como esperabas?

---

## 2.7 Puente al Claude Agent SDK

**Objetivo**: entender qué añade el Claude Agent SDK sobre Claude Code y cuándo el siguiente paso natural es aprenderlo.

**Concepto**

Claude Code es una herramienta interactiva: tú la diriges en conversación o con comandos puntuales. El Claude Agent SDK es una librería de programación: construyes agentes que se ejecutan de forma autónoma en producción, sin intervención humana en cada paso.

La diferencia no es de capacidad — ambos usan el mismo modelo. La diferencia es de control y despliegue:

| | Claude Code | Claude Agent SDK |
|---|---|---|
| **Modo** | Interactivo (tú diriges) | Autónomo (el código dirige) |
| **Despliegue** | Tu máquina, sesión activa | Servidor, cron, trigger de evento |
| **Control de flujo** | Conversación natural | Código Python/TypeScript |
| **Integración en sistemas** | Limitada (via MCP) | Nativa (llamas a APIs directamente) |
| **Debugging** | Conversacional | Logs, trazas, tests unitarios |
| **Casos de uso** | Desarrollo, exploración, tareas puntuales | Automatizaciones en producción, pipelines, SaaS |

**Qué añade el SDK**

1. **Agentes en producción**: un agente que se ejecuta cada noche, procesa datos y genera informes sin que tú estés presente
2. **Orquestación programática**: defines el flujo de decisiones en código, con manejo de errores, reintentos y logging estructurado
3. **Multi-agente coordinado**: agentes que se llaman entre sí con protocolos definidos, no solo paralelismo ad-hoc
4. **Integración en tu stack**: el agente es un módulo más de tu aplicación, testeable, versionable y desplegable como cualquier otro servicio

**Cuándo dar el salto al SDK**

Necesitas el SDK cuando:
- Quieres que algo se ejecute automáticamente sin que tú estés en la terminal
- El workflow tiene lógica condicional compleja que en conversación sería frágil
- Necesitas garantías de fiabilidad: reintentos, timeouts, alertas de fallo
- El agente es parte de un producto o servicio que entregas a otros

No necesitas el SDK (Claude Code es suficiente) cuando:
- La tarea es interactiva por naturaleza — necesitas ver los resultados y decidir el siguiente paso
- Es una automatización interna sin requisitos de fiabilidad en producción
- El equipo no tiene capacidad de mantener código de agentes

**Demo**

Comparación del mismo workflow en Claude Code vs SDK:

Claude Code (interactivo):
```bash
claude "Revisa los PRs abiertos, identifica los que llevan más de 5 días, 
y crea issues en Linear para cada uno"
```

Claude Agent SDK (autónomo, ejecutable en cron):
```python
import anthropic
from anthropic import Anthropic

client = Anthropic()

def review_stale_prs():
    response = client.messages.create(
        model="claude-opus-4-5",
        max_tokens=4096,
        tools=[github_tool, linear_tool],
        messages=[{
            "role": "user",
            "content": """Revisa los PRs abiertos del repo acme/api.
            Para los que lleven más de 5 días sin actividad:
            1. Analiza el diff
            2. Crea un issue en Linear con el diagnóstico
            Devuelve un JSON con: prs_revisados, issues_creados, errores"""
        }]
    )
    log_result(response)

if __name__ == "__main__":
    review_stale_prs()
```

El resultado es equivalente, pero el SDK permite desplegarlo en un cron, añadirle manejo de errores, logging a un sistema externo y tests unitarios.

**Recursos para continuar**

- Documentación oficial del SDK: [docs.claude.com](https://docs.claude.com)
- Repositorio oficial con ejemplos: busca `anthropic-sdk-python` o `anthropic-sdk-typescript` en GitHub
- Punto de entrada recomendado: empieza con un agente simple de un solo turno antes de pasar a multi-agente
- Onboarding de referencia: [Onboarding Claude I](https://github.com/sergiorfdb-stack/onboarding-claude) — los fundamentos de prompting y projects que aplican igualmente al SDK

> ⚠️ Verifica en docs.claude.com — el SDK está en desarrollo activo. La API, los nombres de clases y los patrones de orquestación multi-agente cambian entre versiones menores.

**Ejercicio**

No hay ejercicio de código aquí — el SDK es el siguiente programa. En cambio:

1. Lee la landing page de docs.claude.com y localiza la sección del Agent SDK
2. Identifica en tu trabajo una automatización que hoy haces manualmente y que podría ser un agente en producción
3. Escribe en un párrafo: qué haría el agente, cada cuánto se ejecutaría, qué sistemas tocaría, y por qué Claude Code solo no es suficiente para ese caso

**Checkpoint — Cierre del Módulo 2**

Has completado el Módulo 2. Antes del cierre del programa, confirma:

1. ¿Tienes al menos un MCP server configurado y funcionando?
2. ¿Has creado un skill propio en `.claude/skills/`?
3. ¿Puedes describir en una frase cuándo usarías el Agent SDK en lugar de Claude Code?

✓ Si las tres son sí, el programa de Onboarding Claude II está completo. Pasa al cierre.
