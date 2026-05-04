# MCP GitHub: conectar, verificar y consultar PRs

## Metadatos

| Campo | Valor |
|---|---|
| **Módulo** | 2 — Claude Code |
| **Submódulo** | 2.5 |
| **Nivel** | Intermedio |
| **Tiempo estimado** | 30 minutos |
| **Referencia** | [Ver submódulo 2.5](../../modules/02-claude-code.md#25-mcp-servers) |

---

## Objetivo

Configurar el MCP server de GitHub, verificar que Claude Code puede acceder a tus repos, listar PRs abiertos y obtener un resumen del más reciente — todo desde la terminal sin abrir el navegador.

---

## Prerrequisitos

- [ ] Haber completado el ejercicio EJ-01 (Claude Code instalado y autenticado)
- [ ] Cuenta de GitHub con al menos un repositorio
- [ ] Node.js >= 18 (ya verificado en EJ-01)
- [ ] Permisos para crear Personal Access Tokens en tu cuenta de GitHub

---

## Archivos de partida

No se necesitan archivos de prueba. El ejercicio trabaja con tus repos reales de GitHub.

Si no tienes repos propios con PRs, puedes usar un repo público que contribuyas o al que tengas acceso de lectura. Para la parte de listar PRs, cualquier repo con PRs abiertos sirve.

---

## Pasos

**Paso 1 — Crea un Personal Access Token en GitHub**

1. Ve a GitHub → Settings → Developer settings → Personal access tokens → **Fine-grained tokens**
2. Haz clic en "Generate new token"
3. Configura:
   - **Token name**: `claude-code-mcp`
   - **Expiration**: 90 días (o el mínimo que tu política de seguridad permita)
   - **Repository access**: "All repositories" o selecciona los repos específicos que quieres exponer
4. **Permisos necesarios** (mínimos para este ejercicio):
   - `Contents`: Read-only
   - `Pull requests`: Read-only
   - `Metadata`: Read-only (se activa automáticamente)
5. Haz clic en "Generate token" y **copia el token ahora** — no lo podrás ver de nuevo

> **Seguridad**: no guardes el token en texto plano en un archivo del repo. Úsalo solo en variables de entorno o en `settings.json` que esté en `.gitignore`.

**Paso 2 — Añade el MCP server de GitHub a `settings.json`**

Abre o crea el archivo de settings global:

- macOS/Linux: `~/.claude/settings.json`
- Windows: `%USERPROFILE%\.claude\settings.json`

Añade la sección `mcpServers`:

```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "ghp_TUTOKEN_AQUI"
      }
    }
  }
}
```

Sustituye `ghp_TUTOKEN_AQUI` por el token copiado en el paso 1.

Si ya tienes otras claves en `settings.json` (model, permissions, etc.), añade solo el bloque `mcpServers` sin borrar lo demás.

> ⚠️ Verifica en docs.claude.com — el nombre del paquete `@modelcontextprotocol/server-github` y la estructura de configuración pueden cambiar entre versiones.

**Paso 3 — Verifica que el MCP arranca correctamente**

```bash
claude --verbose "¿Qué herramientas MCP tienes disponibles?"
```

En el output verbose, al inicio de la sesión, verás la lista de MCP servers que Claude Code ha cargado. Busca una línea que mencione `github` o `@modelcontextprotocol/server-github`.

Si el server aparece en la lista → el MCP está activo. Continúa al paso 4.

Si no aparece o hay un error → ve al troubleshooting.

**Paso 4 — Primera consulta: ¿qué repos puedes ver?**

```bash
claude "¿A qué repositorios de GitHub tienes acceso? Lista los primeros 10."
```

Verifica que la lista incluye repos que son tuyos o a los que tienes acceso. Si la lista está vacía o no corresponde a tu cuenta, hay un problema de autenticación — ve al troubleshooting.

**Paso 5 — Lista los PRs abiertos de un repo**

Sustituye `[owner/repo]` por un repo real donde tengas PRs abiertos (o donde sepas que hay actividad):

```bash
claude "Lista los PRs abiertos en el repo [owner/repo]. 
Para cada PR muestra: número, título, autor, fecha de creación y número de comentarios."
```

Si no tienes PRs abiertos en repos propios, usa uno público activo. Lo importante es verificar que Claude Code puede hacer la consulta y formatear el resultado.

**Paso 6 — Resumen del PR más reciente**

```bash
claude "Del repo [owner/repo], toma el PR abierto más reciente y dame:
1. Qué problema resuelve o qué feature añade (en una frase)
2. Los archivos principales que modifica
3. Si hay comentarios de review, un resumen de los puntos que se están discutiendo
4. Tu evaluación: ¿parece listo para merge o hay algo que resolver primero?"
```

Lee el resumen y compara con lo que sabes del PR. ¿Ha entendido el scope correctamente?

---

## Resultado esperado

Al completar el ejercicio:

- El output de `claude --verbose` muestra el MCP server de GitHub como activo
- Claude Code lista correctamente repos de tu cuenta de GitHub
- Claude Code genera un resumen coherente del PR más reciente de un repo con actividad
- No has abierto el navegador para obtener esa información

---

## Troubleshooting

**El server de GitHub no aparece en el output verbose**

Verifica que el JSON en `settings.json` es válido (sin comas sobrantes, sin comillas mal cerradas):

```bash
# macOS/Linux
cat ~/.claude/settings.json | python3 -m json.tool

# Windows PowerShell
Get-Content "$env:USERPROFILE\.claude\settings.json" | python -m json.tool
```

Si el JSON tiene errores, te mostrará la línea del problema.

**"Bad credentials" o error 401 al consultar GitHub**

El token es incorrecto, ha expirado o fue copiado con espacios extra. Genera uno nuevo en GitHub y actualiza `settings.json`.

**"Resource not accessible by personal access token" (error 403)**

El token no tiene los permisos necesarios para ese repo. Si es un repo de organización, puede requerir que la organización autorice el token. Ve a GitHub → Settings del token → verifica que los permisos de `Pull requests` están como Read-only.

**Claude Code dice que no tiene herramientas de GitHub disponibles (sin error visible)**

El MCP server arrancó pero no se conectó. Prueba arrancando el server manualmente para ver el error:

```bash
GITHUB_PERSONAL_ACCESS_TOKEN=ghp_TUTOKEN npx @modelcontextprotocol/server-github
```

Si hay un error de dependencias o de red, lo verás directamente.

**La lista de repos no incluye repos de mi organización**

Los fine-grained tokens tienen acceso por repo o por cuenta personal. Para repos de organización, necesitas que el token tenga acceso explícito a esos repos, o usar un classic token con scope `repo`. Verifica el tipo de acceso al generar el token.

---

## Para ir más lejos

- Pide a Claude Code que compare dos PRs del mismo repo y te diga cuál tiene más riesgo de introducir regresiones
- Configura también el MCP de Linear (si lo usas) y pide a Claude Code que cruce los PRs sin issue asociado con el backlog de Linear
- Crea un skill `.claude/skills/pr-review.md` que defina cómo Claude Code debe revisar PRs en tu proyecto y pruébalo con el PR más reciente
