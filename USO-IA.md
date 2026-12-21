# Uso de IA


Registro del uso de inteligencia artificial generativa (ChatGPT, Claude, Copilot, etc.) en el desarrollo del proyecto. 
**Política:** Está permitido usar IA, pero no declarar su uso es una falta que afecta negativamente la nota del responsable/responsables de un issue (-0.5 en la nota personal del corte por cada omisión).

**Excepción de revisión:** un Pull Request que cambia únicamente este archivo (`USO-IA.md`) no necesita aprobación de un compañero ni concepto de aprobación y se puede fusionar directamente. Si el Pull Request cambia además cualquier otro archivo, se revisa como siempre.


## Cómo declarar un uso
<details> <summary> Click aquí para expandir </summary>

Con cada nueva rama que creen, tendrán una copia de este archivo USO-IA.md. Este es el archivo que deben editar.

Este archivo se edita como cualquier otro documento del proyecto: en la **rama del Issue correspondiente**, agregan una fila a la tabla de abajo antes de pedir la revisión del Pull Request. No editen ni borren filas de otras personas.

Hagan una sección por Issue (creen la sección si es la primera vez que se usa IA en ese Issue), con una fila por cada uso. Ejemplo:

## Ejemplo

## Issue #18 — Presupuesto Detallado y BOM (Bill of Materials)

| Fecha | Herramienta | Documento/parte (permalink) | Para qué se usó | Qué se hizo con el resultado | Corrección/verificación humana | Responsable |
|---|---|---|---|---|---|---|
| 2026-11-01 | ChatGPT | [Presupuesto_Detallado.md#L10-L25](https://github.com/DisenoBiomedico-2/<repo>/blob/<sha>/02_DHF_Proceso_Diseno/.../Presupuesto_Detallado.md#L10-L25) | Redactar la justificación técnica de 3 componentes de la BOM | Se usó como borrador y se reescribió con el lenguaje del equipo | Se verificó que cada precio coincidiera con la cotización adjunta en el issue | anaperez |

El permalink se obtiene desde la vista `code` del archivo: seleccionar la línea o rango →
`...` → **Copy permalink**. Si hay más tareas o se crearon más documentos dentro como parte del issue o de la rama, simplemente añadan otra fila por cada uso de IA. 

## Ejemplo

## Issue #26 — Protocolos de Pruebas Técnicas (Verificación)

| Fecha | Herramienta | Documento/parte (permalink) | Para qué se usó | Qué se hizo con el resultado | Corrección/verificación humana | Responsable |
|---|---|---|---|---|---|---|
| 2026-11-15 | ChatGPT | [Protocolo-Pruebas-Mecanicas.md#L18-L36](https://github.com/DisenoBiomedico-2/<repo>/blob/<sha>/02_DHF_Proceso_Diseno/.../Protocolo-Pruebas-Mecanicas.md#L18-L36) | Crear el borrador de las pruebas | Se usó como borrador y se reestructuró según normas | Se verificó que las pruebas pueden realizarse con los equipos existentes en la U | anaperez |
| 2026-11-16 | ChatGPT | [Protocolo-Pruebas-Electronicas.md](https://github.com/DisenoBiomedico-2/<repo>/blob/<sha>/02_DHF_Proceso_Diseno/.../Protocolo-Pruebas-Electronicas.md) | Crear el documento de las pruebas | Se usó como punto de inicio y se ajustó según la realidad del dispositivo | Se verificó que las pruebas estuvieran de acuerdo con la normativa | anaperez |

</details>

-- Agreguen sus secciones/filas debajo de esta línea --
---
## Issue #(número) — (título del issue)

| Fecha | Herramienta | Documento/parte (permalink) | Para qué se usó | Qué se hizo con el resultado | Corrección/verificación humana | Responsable |
|---|---|---|---|---|---|---|
| YYYY-MM-DD | (ej. ChatGPT, Claude Sonnet 5) | [ruta#Lx-Ly](permalink) | (qué se le pidió a la IA) | (ej. "se usó como borrador y se reescribió", "se usó tal cual", "se verificó contra la norma X") | (qué se verificó o corrigió a mano antes de incorporarlo) | (usuario de GitHub) |
| | | | | | | |
