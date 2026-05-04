# CLAUDE.md — Onboarding Claude II

## Qué es este proyecto
Repositorio de contenidos para el programa formativo **Onboarding Claude II**.
Cubre Cowork y Claude Code de forma secuencial para perfiles técnicos.
Es la continuación de https://github.com/sergiorfdb-stack/onboarding-claude

## Estructura
- `prompts/` → system prompt listo para pegar en Claude.ai Projects
- `modules/` → contenido por módulo (Cowork, Claude Code)
- `exercises/` → ejercicios prácticos por herramienta
- `docs/` → referencias, changelog, notas
- `assets/` → imágenes, diagramas

## Cómo trabajar aquí
- Idioma del contenido: español
- Código, comandos y nombres de archivo: siempre en inglés
- Un archivo por módulo en `modules/`
- Cada ejercicio tiene su propio archivo en `exercises/`
- El system prompt en `prompts/system-prompt.md` es el artefacto principal

## Convenciones
- Commits en inglés: `feat:`, `fix:`, `docs:`, `refactor:`
- No edites `prompts/system-prompt.md` sin anotar el cambio en `docs/changelog.md`
- Si añades ejercicios, sigue la plantilla en `exercises/TEMPLATE.md`

## Contexto del autor
Proyecto de Sergio Ramos — consultor de estrategia e IA.
Uso: formación de clientes técnicos + documentación de referencia interna.

## Lo que NO hacer
- No crear carpetas nuevas sin actualizar este CLAUDE.md
- No mezclar contenido de Cowork y Claude Code en el mismo archivo de módulo
- No modificar el system prompt sin backup previo
