# Workflow de debug: de error a fix con commit

## Metadatos

| Campo | Valor |
|---|---|
| **Módulo** | 2 — Claude Code |
| **Submódulo** | 2.4 (Workflow 3 — Debug) |
| **Nivel** | Intermedio |
| **Tiempo estimado** | 40 minutos |
| **Referencia** | [Ver submódulo 2.4 — Workflow Debug](../../modules/02-claude-code.md#workflow-3----debug) |

---

## Objetivo

Pasar un bug real a Claude Code con contexto completo, iterar hasta solución y hacer commit del fix — dominando el patrón de debug que funciona y evitando el que no funciona.

---

## Prerrequisitos

- [ ] Haber completado el ejercicio EJ-01 (Claude Code instalado, autenticado, CLAUDE.md creado)
- [ ] Un proyecto con tests ejecutables (`npm test`, `pytest`, `go test`, o equivalente)
- [ ] Git configurado en el proyecto (para el commit final)

---

## Contexto

El patrón de debug con Claude Code falla cuando el contexto es vago ("no funciona") y funciona cuando incluyes el error exacto, cómo reproducirlo y qué ya has descartado. Este ejercicio entrena ese patrón con un bug concreto — el tuyo o el de ejemplo que se provee.

---

## Archivos de partida

**Opción A — Usa un bug real de tu proyecto** (recomendado)

Elige un bug que tengas abierto, un test que esté fallando, o un comportamiento inesperado que no hayas tenido tiempo de investigar. Sigue los pasos con ese bug.

**Opción B — Usa el bug de ejemplo**

Si no tienes un bug a mano, crea este proyecto mínimo:

```bash
mkdir debug-exercise && cd debug-exercise
git init
npm init -y
npm install express
```

Crea `src/app.js`:

```javascript
const express = require('express');
const app = express();
app.use(express.json());

function calculateDiscount(price, userType) {
  const discounts = {
    premium: 0.20,
    standard: 0.10,
  };
  return price - (price * discounts[userType]);
}

app.post('/checkout', (req, res) => {
  const { price, userType, coupon } = req.body;
  let finalPrice = calculateDiscount(price, userType);
  
  if (coupon === 'SAVE10') {
    finalPrice = finalPrice - 10;
  }
  
  if (finalPrice < 0) {
    finalPrice = 0;
  }
  
  res.json({ originalPrice: price, finalPrice, userType });
});

module.exports = app;
```

Crea `src/app.test.js`:

```javascript
const request = require('supertest');
const app = require('./app');

// npm install --save-dev jest supertest
// añade en package.json: "scripts": { "test": "jest" }

test('descuento premium correcto', async () => {
  const res = await request(app)
    .post('/checkout')
    .send({ price: 100, userType: 'premium' });
  expect(res.body.finalPrice).toBe(80);
});

test('descuento con cupón no lleva a negativo', async () => {
  const res = await request(app)
    .post('/checkout')
    .send({ price: 5, userType: 'standard', coupon: 'SAVE10' });
  expect(res.body.finalPrice).toBe(0);
});

test('usuario sin tipo definido no rompe la app', async () => {
  const res = await request(app)
    .post('/checkout')
    .send({ price: 100, userType: 'guest' });
  expect(res.status).toBe(200);
  expect(res.body.finalPrice).not.toBeNaN();
});
```

```bash
npm install --save-dev jest supertest
# añade "test": "jest" en scripts del package.json
npm test
```

El tercer test falla. Ese es el bug que vas a debugar.

---

## Pasos

**Paso 1 — Reproduce el error y copia el output exacto**

Ejecuta los tests y copia el stack trace completo:

```bash
npm test       # o pytest, go test, etc.
```

No parafrasees el error. Copia el texto exacto, incluyendo el stack trace.

**Paso 2 — Prepara el contexto completo**

Antes de abrir Claude Code, ten claro:
- El error exacto (copiado en el paso 1)
- Cómo reproducirlo (qué comando, qué input)
- Qué ya has descartado (aunque no hayas descartado nada, dilo)
- Qué comportamiento esperas vs qué obtienes

**Paso 3 — Pasa el bug a Claude Code con contexto completo**

```bash
claude "Tengo este error al ejecutar npm test:

[PEGA AQUÍ EL ERROR EXACTO Y EL STACK TRACE]

Contexto:
- El test que falla es [nombre del test]
- El comportamiento esperado es: [X]
- El comportamiento actual es: [Y]
- Ya he descartado: [lo que hayas comprobado, o 'nada todavía']

Analiza el código relevante y dime qué está causando el error."
```

No pidas el fix todavía. Primero el diagnóstico.

**Paso 4 — Evalúa el diagnóstico**

Lee la respuesta de Claude Code. Pregúntate:
- ¿El diagnóstico tiene sentido?
- ¿Hay algo que Claude Code no haya visto porque no tiene contexto de cómo se usa en producción?
- ¿El diagnóstico apunta a la causa raíz o a un síntoma?

Si no estás de acuerdo o falta contexto:

```bash
claude "El diagnóstico del punto [X] no es correcto porque [razón]. 
En este proyecto [contexto adicional]. ¿Cambia tu análisis?"
```

**Paso 5 — Pide el fix con restricciones**

Cuando el diagnóstico es correcto:

```bash
claude "El diagnóstico es correcto. Propón el fix.
Restricciones:
- No cambies la interfaz pública de [función/endpoint]
- El fix debe ser mínimo — no refactorices nada fuera del bug
- Asegúrate de que los tests existentes siguen pasando tras el fix"
```

**Paso 6 — Verifica el fix**

```bash
npm test   # o el comando equivalente
```

Si el test sigue fallando o aparece un error nuevo:

```bash
claude "He aplicado el fix pero el error persiste. Ahora el output es:

[NUEVO ERROR O STACK TRACE]

¿Qué está pasando ahora?"
```

Itera hasta que todos los tests pasen.

**Paso 7 — Commit del fix**

Una vez que los tests pasan:

```bash
git diff          # revisa qué ha cambiado
git add [archivos modificados]
git commit -m "fix: [descripción concisa del bug resuelto]"
```

No uses `git add .` sin revisar el diff primero — Claude Code puede haber modificado más archivos de los necesarios.

---

## Resultado esperado

Al completar el ejercicio:

- Todos los tests pasan (`npm test` devuelve verde)
- Hay un commit nuevo con el fix aplicado
- Puedes explicar en una frase cuál era la causa raíz del bug (no solo el síntoma)

---

## Troubleshooting

**Claude Code propone un fix que rompe otros tests**
→ Díselo: `"Este fix rompe el test [nombre]. El test es correcto — no lo modifiques. Encuentra un fix que no lo rompa."`.

**El diagnóstico de Claude Code es incorrecto en la segunda iteración también**
→ Añade más contexto: abre el modo interactivo (`claude`) y comparte el archivo relevante directamente: `"Lee src/app.js líneas 10-30 y explícame qué hace calculateDiscount cuando userType no está en el objeto discounts."`.

**Claude Code sugiere un refactor grande en lugar de un fix mínimo**
→ Redirige: `"El objetivo es solo corregir el bug, no refactorizar. ¿Cuál es el cambio mínimo que resuelve el problema sin tocar nada más?"`.

**No tengo tests en mi proyecto**
→ Pídele a Claude Code que verifique el fix de otra forma: `"No tenemos tests automatizados. Dime qué caso manual ejecutar para verificar que el fix funciona, y qué output exacto debo ver."`.

---

## Para ir más lejos

- Tras el fix, pide a Claude Code que escriba un test de regresión que habría capturado el bug antes: `"Escribe un test que habría detectado este bug. El test debe fallar con el código original y pasar con el fix."`
- Prueba el workflow con un bug de concurrencia o de estado compartido — son los más difíciles de diagnosticar y donde Claude Code aporta más valor
- Practica el workflow en un bug de un repo open source que uses: puedes contribuir el fix al proyecto si es correcto
