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
