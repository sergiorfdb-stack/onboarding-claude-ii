# Renombrado masivo de archivos con Cowork

## Metadatos

| Campo | Valor |
|---|---|
| **Módulo** | 1 — Cowork |
| **Submódulo** | 1.4 |
| **Nivel** | Básico |
| **Tiempo estimado** | 20 minutos |
| **Referencia** | [Ver submódulo 1.4](../../modules/01-cowork.md#14-primer-workflow-guiado-automatizar-una-tarea-real) |

---

## Objetivo

Ejecutar tu primer workflow completo en Cowork: leer una carpeta de archivos con nombres inconsistentes y renombrarlos automáticamente siguiendo una convención definida.

---

## Prerrequisitos

- [ ] Haber completado el submódulo 1.3 (carpeta local conectada en Cowork)
- [ ] Cowork instalado y autenticado con cuenta Pro o Team
- [ ] La carpeta de prueba del ejercicio conectada en Cowork (la creas en el siguiente paso)

---

## Contexto

El renombrado masivo es una tarea frecuente en entornos técnicos: archivos exportados de sistemas con nombres generados automáticamente, fotos sin convención, informes descargados con fechas en formato inconsistente. Hacerlo a mano en una carpeta grande es lento y propenso a errores. Este ejercicio muestra cómo Cowork puede encargarse en segundos.

---

## Archivos de partida

Crea la siguiente estructura en tu máquina antes de empezar:

```
cowork-ej01/
├── archivos/
│   ├── INFORME_2024_enero_v2_FINAL.pdf
│   ├── informe-febrero-2024.pdf
│   ├── Informe Marzo 2024.pdf
│   ├── informe_abril_2024_borrador.pdf
│   ├── INFORME Mayo 2024 v1.pdf
│   └── informe-junio-2024-DEFINITIVO.pdf
└── renombrados/       ← carpeta vacía donde irán los resultados
```

Los nombres de los archivos no necesitan ser archivos reales — pueden estar vacíos. En macOS/Linux:

```bash
mkdir -p cowork-ej01/archivos cowork-ej01/renombrados
cd cowork-ej01/archivos
touch "INFORME_2024_enero_v2_FINAL.pdf" \
      "informe-febrero-2024.pdf" \
      "Informe Marzo 2024.pdf" \
      "informe_abril_2024_borrador.pdf" \
      "INFORME Mayo 2024 v1.pdf" \
      "informe-junio-2024-DEFINITIVO.pdf"
```

En Windows (PowerShell):

```powershell
New-Item -ItemType Directory -Path "cowork-ej01\archivos", "cowork-ej01\renombrados"
Set-Location "cowork-ej01\archivos"
"", "", "", "", "", "" | ForEach-Object -Begin { $names = @(
    "INFORME_2024_enero_v2_FINAL.pdf",
    "informe-febrero-2024.pdf",
    "Informe Marzo 2024.pdf",
    "informe_abril_2024_borrador.pdf",
    "INFORME Mayo 2024 v1.pdf",
    "informe-junio-2024-DEFINITIVO.pdf"
)} -Process { $null } -End { $names | ForEach-Object { New-Item -ItemType File -Name $_ } }
```

---

## Pasos

**Paso 1 — Conecta la carpeta `cowork-ej01` en Cowork**

En la barra lateral de Cowork → "Connections" → "File System" → "Add folder". Selecciona la carpeta `cowork-ej01` completa (no solo `archivos/`). Así Cowork tiene acceso tanto a la carpeta de input como a la de output.

**Paso 2 — Define la convención de nombres**

La convención objetivo es:

```
informe-YYYY-MM.pdf
```

Ejemplos:
- `INFORME_2024_enero_v2_FINAL.pdf` → `informe-2024-01.pdf`
- `Informe Marzo 2024.pdf` → `informe-2024-03.pdf`
- `informe-junio-2024-DEFINITIVO.pdf` → `informe-2024-06.pdf`

**Paso 3 — Escribe el prompt en Cowork**

Copia este prompt en el chat de Cowork:

```
Tengo una carpeta llamada "archivos" dentro de "cowork-ej01" con 6 archivos PDF.
Los nombres son inconsistentes: mezclan mayúsculas, guiones bajos, guiones, sufijos
como "FINAL", "borrador", "v2", y los meses están escritos en texto en lugar de número.

Haz lo siguiente:
1. Lista todos los archivos de la carpeta "cowork-ej01/archivos/" y muéstramelos.
2. Para cada archivo, propón el nuevo nombre siguiendo esta convención:
   informe-YYYY-MM.pdf
   Donde YYYY es el año y MM es el mes en formato numérico con dos dígitos (01-12).
3. Muéstrame la tabla de equivalencias (nombre original → nombre nuevo) antes de hacer nada.
   Espera mi confirmación.
4. Solo tras mi confirmación: copia los archivos a "cowork-ej01/renombrados/" con el nuevo nombre.
   No borres los originales.
```

**Paso 4 — Revisa la tabla de equivalencias**

Cowork debe mostrarte algo como:

```
| Nombre original                        | Nombre nuevo          |
|----------------------------------------|-----------------------|
| INFORME_2024_enero_v2_FINAL.pdf        | informe-2024-01.pdf   |
| informe-febrero-2024.pdf               | informe-2024-02.pdf   |
| Informe Marzo 2024.pdf                 | informe-2024-03.pdf   |
| informe_abril_2024_borrador.pdf        | informe-2024-04.pdf   |
| INFORME Mayo 2024 v1.pdf               | informe-2024-05.pdf   |
| informe-junio-2024-DEFINITIVO.pdf      | informe-2024-06.pdf   |
```

Verifica que los nombres propuestos son correctos. Si algo está mal, corrígelo en el chat antes de confirmar. Escribe "adelante" o "confirmo" cuando estés listo.

**Paso 5 — Verifica el resultado**

Abre la carpeta `cowork-ej01/renombrados/` y comprueba que contiene los 6 archivos con los nombres nuevos. Los originales en `archivos/` deben seguir intactos.

---

## Resultado esperado

Al completar el ejercicio:

- `cowork-ej01/renombrados/` contiene exactamente 6 archivos con nombres en formato `informe-YYYY-MM.pdf`
- Los archivos originales en `cowork-ej01/archivos/` no han sido modificados ni eliminados
- Cowork ha esperado tu confirmación en el paso 3 antes de ejecutar la copia

---

## Troubleshooting

**Cowork dice que no puede encontrar la carpeta**
→ La carpeta `cowork-ej01` no está conectada. Ve a Connections → File System y añádela. Asegúrate de conectar la carpeta raíz, no una subcarpeta.

**Cowork renombra los archivos en lugar de copiarlos**
→ El prompt no especificaba "copia". Añade explícitamente "copia a `renombrados/`, no muevas ni borres los originales" y repite el paso 3.

**La tabla de equivalencias tiene meses incorrectos**
→ Corrige en el chat antes de confirmar: "El archivo X debe ir a `informe-2024-03.pdf`, no `informe-2024-02.pdf`." Cowork actualizará la tabla.

**Cowork no espera confirmación y ejecuta directamente**
→ La instrucción "Espera mi confirmación" a veces no funciona si el prompt es muy largo. Divide en dos mensajes: primero pide la tabla, y en un segundo mensaje pide la ejecución.

---

## Para ir más lejos

- Repite el ejercicio con archivos reales de tu carpeta de descargas o proyectos
- Añade una convención más compleja: incluir el nombre del cliente o el tipo de documento en el nombre final
- Pide a Cowork que además genere un `renombrados/log.md` con la tabla de equivalencias para dejar trazabilidad del cambio
