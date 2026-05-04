# Onboarding Claude II

Programa formativo guiado para perfiles técnicos que quieren dominar **Cowork** y **Claude Code** en su trabajo real.

Continuación directa de [Onboarding Claude I](https://github.com/sergiorfdb-stack/onboarding-claude). Si no lo has completado, empieza por ahí.

## Qué cubre este programa

1. **Cowork** — app de escritorio de Anthropic para automatizar archivos y tareas locales
2. **Claude Code** — CLI agentic de Anthropic para desarrollo de software

El recorrido es secuencial: Cowork primero, Claude Code después. Cada módulo combina concepto mínimo, ejemplo concreto, ejercicio práctico y checkpoint de validación.

## Prerequisitos

- Haber completado [Onboarding Claude I](https://github.com/sergiorfdb-stack/onboarding-claude)
- Cuenta Claude.ai **Pro** o **Team** activa
- Conocimiento de terminal, Git y al menos un lenguaje de programación (Node.js o Python recomendado)

## Estructura

```
onboarding-claude-ii/
├── prompts/
│   └── system-prompt.md   ← system prompt del tutor (artefacto principal)
├── modules/               ← contenido por módulo (Cowork, Claude Code)
├── exercises/             ← ejercicios prácticos por herramienta
├── docs/                  ← referencias, changelog, notas
├── assets/                ← imágenes, diagramas
└── CLAUDE.md              ← instrucciones para Claude Code en este repo
```

## Cómo usar el system prompt

El archivo `prompts/system-prompt.md` contiene el system prompt listo para pegar en un **Claude.ai Project**.

1. Crea un proyecto nuevo en claude.ai
2. Abre la configuración del proyecto → "Instructions"
3. Pega el contenido de `prompts/system-prompt.md`
4. (Opcional) Sube el contenido del repo Onboarding I como knowledge del proyecto para máxima coherencia
5. Inicia conversación — el tutor te guiará desde el principio

## Autor

Sergio Ramos — consultor de estrategia e IA.
Proyecto de uso formativo: clientes técnicos y documentación de referencia interna.
