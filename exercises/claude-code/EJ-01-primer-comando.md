# Primer comando: explorar un codebase y crear CLAUDE.md

## Metadatos

| Campo | Valor |
|---|---|
| **Módulo** | 2 — Claude Code |
| **Submódulo** | 2.2 y 2.3 |
| **Nivel** | Básico |
| **Tiempo estimado** | 30 minutos |
| **Referencia** | [Ver submódulo 2.2](../../modules/02-claude-code.md#22-instalación-y-autenticación) · [Ver submódulo 2.3](../../modules/02-claude-code.md#23-configuración-base) |

---

## Objetivo

Ejecutar el primer comando real de Claude Code en un proyecto propio, usar su output para entender el codebase y generar un `CLAUDE.md` útil desde cero.

---

## Prerrequisitos

- [ ] Claude Code instalado (`npm install -g @anthropic-ai/claude-code`)
- [ ] Autenticado con `claude login` (cuenta Pro o Team)
- [ ] Un proyecto tuyo accesible desde terminal (cualquier repo — trabajo, personal, open source)
- [ ] `claude --version` devuelve una versión sin error

---

## Contexto

El primer uso de Claude Code en un proyecto real siempre revela algo: o bien Claude entiende el código mejor de lo esperado, o bien hace falta darle más contexto. El `CLAUDE.md` es la respuesta a esa segunda situación. Este ejercicio cierra ese loop: explora, observa qué falta, y construye el `CLAUDE.md` que corrige las lagunas.

---

## Archivos de partida

Usa un proyecto tuyo real. No crees uno de prueba — el valor del ejercicio está en ver cómo Claude Code se comporta con código que conoces bien y puedes evaluar.

Si no tienes ningún proyecto a mano, clona cualquier repo open source pequeño que conozcas:

```bash
git clone https://github.com/expressjs/express
cd express
```

---

## Pasos

**Paso 1 — Navega al proyecto**

```bash
cd /ruta/a/tu/proyecto
```

Verifica que es un repo git y tiene código real:

```bash
git status
ls -la
```

**Paso 2 — Primera exploración: qué sabe Claude Code sin contexto**

```bash
claude "Analiza este codebase y dame:
1. Qué hace la aplicación en una frase
2. El stack tecnológico completo
3. Los 5 archivos más importantes y por qué
4. El flujo de una operación típica de principio a fin
5. Qué partes tienen más deuda técnica o parecen más frágiles"
```

Lee el output con atención. Evalúa:
- ¿Ha descrito correctamente el propósito del proyecto?
- ¿Ha identificado el stack real?
- ¿Los archivos que menciona son realmente los más importantes?
- ¿Ha pasado algo por alto que tú sabes que es crítico?

Anota mentalmente las lagunas — las usarás en el paso 4.

**Paso 3 — Segunda exploración: un flujo concreto**

Elige una feature o flujo que conozcas bien y pídele que lo trace:

```bash
claude "Traza el flujo completo de [autenticación / creación de un pedido / 
carga de un fichero / lo que sea relevante en tu proyecto] desde que entra 
la request hasta que sale la respuesta. Muestra los archivos y las líneas 
de código relevantes en cada paso."
```

Verifica si ha seguido el flujo correctamente o si ha inventado pasos que no existen.

**Paso 4 — Crea el CLAUDE.md con ayuda de Claude Code**

Pídele que genere un borrador basándose en lo que ha aprendido:

```bash
claude "Basándote en tu análisis del codebase, genera un CLAUDE.md para este 
proyecto con estas secciones:
- Qué es este proyecto (una o dos frases)
- Comandos esenciales (cómo correr tests, lint, build)
- Estructura del proyecto (mapa de carpetas con descripción)
- Convenciones de código (lo que no se deduce del linter)
- Lo que NO hacer (archivos sensibles, patrones prohibidos, decisiones ya tomadas)

Si hay algo que no puedes inferir del código, indícalo con [COMPLETAR]."
```

**Paso 5 — Edita y completa el CLAUDE.md**

Revisa el borrador generado. Corrige lo que sea incorrecto y completa los `[COMPLETAR]` con información real:

- ¿Los comandos de test y lint son correctos?
- ¿Faltan convenciones que el equipo sigue pero no están en el código?
- ¿Hay módulos críticos en producción que Claude no ha marcado como sensibles?

Guarda el archivo en la raíz del proyecto.

**Paso 6 — Verifica que CLAUDE.md mejora el comportamiento**

```bash
claude "Lee el CLAUDE.md y dime qué has entendido del proyecto. 
¿Hay algo en él que contradiga lo que habías inferido del código?"
```

Si Claude Code detecta contradicciones entre el `CLAUDE.md` y el código, revisa cuál de los dos es incorrecto.

---

## Resultado esperado

Al completar el ejercicio:

- Existe `CLAUDE.md` en la raíz del proyecto, con al menos 4 secciones completas y sin `[COMPLETAR]` sin resolver
- Claude Code ha identificado correctamente el stack y el flujo principal en el paso 2
- Has identificado al menos una cosa que Claude Code pasó por alto y que has añadido al `CLAUDE.md`

---

## Troubleshooting

**Claude Code describe el proyecto de forma incorrecta o muy superficial**
→ El proyecto tiene poco código o estructura poco convencional. Ayuda con contexto inicial: `claude "Este es un proyecto de [dominio]. El punto de entrada principal es [archivo]. Ahora analiza..."`.

**`claude login` falla con error de red**
→ Verifica conexión. Si estás detrás de un proxy corporativo, puede necesitar configuración de variables de entorno (`HTTP_PROXY`, `HTTPS_PROXY`).

**Claude Code no encuentra los archivos de test o lint**
→ Indícale dónde están: `claude "Los tests están en la carpeta __tests__/ y se corren con pytest, no con npm test. El linter es flake8."`.

**El CLAUDE.md generado tiene comandos incorrectos**
→ Normal — Claude infiere los comandos del `package.json` o equivalente, pero puede equivocarse. Corrígelos manualmente y añade una nota en el `CLAUDE.md`: "Usa siempre X, nunca Y".

---

## Para ir más lejos

- Añade una sección "Contexto de negocio" al `CLAUDE.md` con información que no está en el código: por qué existe el proyecto, quién lo usa, qué módulos son críticos en producción
- Comparte el `CLAUDE.md` con otro miembro del equipo y pídele que lo revise — suele revelar convenciones implícitas que solo tú conocías
- Prueba el workflow de exploración en un repo que no conozcas y mide cuánto tiempo tardas en entenderlo vs sin Claude Code
