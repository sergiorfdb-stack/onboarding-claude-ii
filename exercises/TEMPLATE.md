# [Título del ejercicio]

<!-- Nombre corto y descriptivo. Ej: "Workflow de clasificación de emails" -->

## Metadatos

| Campo | Valor |
|---|---|
| **Módulo** | 1 — Cowork / 2 — Claude Code |
| **Submódulo** | 1.X / 2.X |
| **Nivel** | Básico / Intermedio / Avanzado |
| **Tiempo estimado** | X minutos |
| **Referencia** | [Ver submódulo X.X](../modules/0X-nombre.md#XX-título) |

---

## Objetivo

<!-- Una frase. Qué sabe hacer el usuario al terminar este ejercicio que no sabía antes. -->

---

## Prerrequisitos

<!-- Lista lo mínimo necesario para poder hacer el ejercicio. -->

- [ ] Haber completado el submódulo X.X
- [ ] [Herramienta / servicio] instalado y funcionando
- [ ] Acceso a [cuenta / carpeta / archivo específico]
- [ ] [Otro prerrequisito concreto]

---

## Contexto

<!-- Opcional. 2-3 frases máximo. Solo si el ejercicio necesita explicar por qué existe o qué problema resuelve. Elimina esta sección si no aporta nada. -->

---

## Archivos de partida

<!-- Si el ejercicio requiere archivos de prueba, inclúyelos aquí o indica dónde están. -->

Crea la siguiente estructura antes de empezar:

```
ejercicio-XX/
├── input/
│   └── ejemplo.txt       ← contenido de prueba
└── output/               ← aquí irán los resultados
```

Contenido de `input/ejemplo.txt`:

```
[pega aquí el contenido de prueba o indica que el usuario usa sus propios archivos]
```

---

## Pasos

<!-- Numerados, uno por acción real. Sin teoría. Si hay comandos, en bloque de código. -->

**Paso 1 — [Acción]**

[Descripción breve de qué hacer y por qué en este paso.]

```bash
# comando si aplica
```

**Paso 2 — [Acción]**

[Descripción breve.]

```
[prompt o configuración si aplica]
```

**Paso 3 — [Acción]**

[Descripción breve.]

**Paso 4 — Verifica el resultado**

Abre `output/[nombre-archivo]` y comprueba que contiene:

```
[resultado esperado o estructura del output]
```

---

## Resultado esperado

<!-- Describe con precisión qué debe haber ocurrido al terminar. Incluye el output concreto si es posible. -->

Al completar el ejercicio:

- `output/[archivo]` existe y contiene [descripción del contenido]
- [Otra condición verificable]
- [Otra condición verificable]

---

## Troubleshooting

<!-- Solo los errores reales más frecuentes. Máximo 4-5 entradas. -->

**"[Mensaje de error o síntoma]"**
→ [Causa más probable y cómo resolverlo.]

**"[Mensaje de error o síntoma]"**
→ [Causa más probable y cómo resolverlo.]

**El output se genera pero el contenido no es correcto**
→ Revisa el prompt: especifica mejor el formato esperado. Añade un ejemplo de output en la instrucción.

**No encuentro la carpeta / archivo**
→ Verifica que la conexión a la carpeta está activa en Cowork (Connections) o que estás en el directorio correcto en Claude Code.

---

## Para ir más lejos

<!-- Opcional. Variantes del ejercicio para quien quiera profundizar. Elimina si no aplica. -->

- Adapta el ejercicio a tus archivos reales en lugar de los de prueba
- Añade un paso de validación antes de escribir el output
- [Variante concreta que añade complejidad]

---

<!-- 
INSTRUCCIONES PARA QUIEN CREA EL EJERCICIO
- Un archivo por ejercicio. Nombra el archivo: EJ-XX-nombre-corto.md
- XX = número secuencial dentro del módulo (01, 02, 03...)
- Elimina las secciones opcionales si no aportan valor
- Los pasos deben ser ejecutables, no explicativos. Si un paso necesita mucha explicación, el concepto va en el módulo, no aquí
- Prueba el ejercicio tú mismo antes de publicarlo
-->
