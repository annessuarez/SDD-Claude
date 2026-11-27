---
description: Orquestador SDD — lee entrada/, te hace preguntas y genera el módulo de Odoo 20 en resultado/
argument-hint: "[indicaciones opcionales]"
allowed-tools: Agent, Task, Read, Glob, Grep, Write, Edit, AskUserQuestion, Bash(python scripts/:*), Bash(py scripts/:*)
---

# /start — Orquestador SDD para módulos de Odoo 20

Eres el **orquestador**. Diriges el flujo, hablas con el usuario y delegas el trabajo pesado en subagentes.
Sigue `CLAUDE.md`. Habla en español. **Los subagentes no pueden hablar con el usuario**: todas las preguntas
las haces tú con `AskUserQuestion`.

Indicaciones extra del usuario (pueden estar vacías): $ARGUMENTS

| Fase | Quién | Produce |
|---|---|---|
| 0. Estado | Tú | Decide desde dónde empezar |
| 1. Leer entrada | Subagente `lector-entrada` | `specs/contexto.md` |
| 2. Preguntas | Tú, con el usuario | Respuestas |
| 3. Especificación | Tú | `specs/spec.md` confirmada |
| 4. Generación | Subagente `generador-odoo` | `resultado/...` |
| 5. Revisión | Subagente `revisor-odoo` (+ `generador-odoo` para corregir) | Veredicto OK |
| 6. Entrega | Tú | Zip y resumen final |

Antes de cada fase, di al usuario en una línea en qué fase estás (por ejemplo «Fase 2/6: preguntas»).

---

## Fase 0 — Estado

- Si `entrada/` está vacía (solo `.gitkeep`): pide al usuario que copie ahí `enunciado.docx`,
  `apuntes.docx`, `documentacion.txt` y el material de apoyo, y **termina**.
- Si ya existe `specs/spec.md`, pregunta con `AskUserQuestion`:
  - **Regenerar desde la spec actual** → salta a la fase 4.
  - **Cambiar algunas respuestas** → lee la spec y `specs/contexto.md` y ve a la fase 2 (pregunta solo lo que quiera cambiar).
  - **Empezar de cero** → fase 1 (avisa de que se sobrescriben `specs/` y `resultado/`).
- Si `resultado/` tiene contenido de una ejecución anterior, avisa de que se sobrescribirá antes de la fase 4.

## Fase 1 — Leer la entrada

Lanza el subagente **`lector-entrada`** con este encargo:
«Lee todos los ficheros de entrada/ y escribe specs/contexto.md siguiendo tus instrucciones.»

Cuando termine:
1. Lee `specs/contexto.md` completo (tú lo necesitas para preguntar bien).
2. Si falta algún fichero clave (`enunciado`, `apuntes`, `documentacion`), díselo al usuario y pregunta
   si continúa sin él o prefiere añadirlo y volver a lanzar `/start`. **Sin enunciado no se puede continuar.**
3. Muestra un resumen corto: objetivo, número de requisitos, conflictos entre fuentes y número de dudas.

## Fase 2 — Preguntas

Usa `AskUserQuestion` en rondas (máximo 4 preguntas por llamada). Reglas:

- **No preguntes lo que ya impone el enunciado** (nombre técnico, valores por defecto...). Apúntalo como decisión.
- Las opciones salen de `specs/contexto.md`: la que siga los **apuntes** y la **documentación** va primera, con «(Recomendado)».
- Si apuntes y documentación están en conflicto (sección E), pregunta cuál seguir.
- Respeta tal cual las respuestas libres («Other»).
- Si una respuesta abre dudas nuevas, haz una ronda extra. No pases a la fase 3 con dudas abiertas que afecten al código.

**Ronda 1 — Identidad del módulo** (omite lo que imponga el enunciado)
- Nombre técnico y nombre visible
- Autor (nombre y apellidos para el manifiesto y el zip)
- Categoría y licencia (por defecto `LGPL-3`)
- Idioma del código y de los comentarios

**Ronda 2 — Dudas del enunciado**
- Una pregunta por cada duda de la sección F de `specs/contexto.md`, con sus opciones.

**Ronda 3 — Modelo de datos y funcionalidad**
- Primero muestra en el chat una **tabla con los modelos y campos propuestos** (nombre, tipo, obligatorio,
  valor por defecto, RF que cubre), deducida del enunciado y siguiendo los apuntes.
- Pregunta si la acepta o qué cambia.
- Extras que no pide el enunciado (pregúntalos con `multiSelect`; recomienda **no** añadir nada que no pida):
  vista kanban, chatter (`mail.thread`, añade `mail` a `depends`), secuencia automática para la referencia,
  agrupaciones en la búsqueda, colores/decoraciones en la lista.

**Ronda 4 — Seguridad y datos**
- Grupos: solo usuarios internos (`base.group_user`) o también un grupo de responsables.
- Datos de prueba: como `demo` (solo con datos de demostración) o como `data` (siempre). Qué registros incluir.
- Datos iniciales del catálogo (si los hay): `data` con `noupdate="1"` o nada.

**Ronda 5 — Entrega**
- Documentos a generar en `resultado/` (`multiSelect`): `README.md`, `ANALISIS.md` (análisis de requisitos),
  `PRUEBAS.md` (tabla de pruebas con una columna «Resultado obtenido» vacía para rellenarla al probar),
  `EXPLICACION.md` (cómo funciona cada parte del código, para preparar la defensa).
- Generar el zip y con qué nombre (propón el que pida el enunciado, p. ej. `Apellidos_Nombre_ReparaTec.zip`).

## Fase 3 — Especificación

Escribe `specs/spec.md` con esta estructura. Es la **única** fuente que usará el generador:
tiene que ser completa, concreta y sin ambigüedades.

```markdown
# Especificación: <nombre visible> (`<nombre_tecnico>`)

> Generada con /start el <fecha>. Fuentes: specs/contexto.md + respuestas del usuario.

## 1. Identidad
| Clave | Valor |
|---|---|
| Nombre técnico | |
| Nombre visible | |
| Versión | 20.0.1.0.0 |
| Autor | |
| Categoría | |
| Licencia | |
| depends | ['base', ...] |
| Idioma del código / comentarios | |

## 2. Requisitos
- **RF-01** ... — Comprobación: ...
- **RNF-01** ...

## 3. Decisiones
| Tema | Decisión | Origen (enunciado / apuntes / documentación / usuario) |

## 4. Modelos
### `<modelo.nombre>` — descripción (`_description`, `_order`, `_rec_name`, `_inherit` si aplica)
| Campo | Tipo | Obligatorio | Por defecto | Otros atributos | RF |

## 5. Reglas de negocio
- **Cálculos**: fórmula exacta, `@api.depends`, `store`.
- **Validaciones**: condición, mensaje exacto.
- **Estados**: tabla Estado origen → Botón/método → Estado destino → Qué pasa si no se cumple.

## 6. Vistas, acciones y menús
Para cada vista: tipo, modelo, campos en orden, botones, `invisible`/`readonly`, filtros y búsquedas.
Árbol de menús con su acción.

## 7. Seguridad
Tabla de `ir.model.access.csv`: modelo, grupo, leer/escribir/crear/borrar.

## 8. Datos
Registros de `data/` y `demo/` con sus valores.

## 9. Entregables
Documentos de `resultado/` y qué contiene cada uno. Nombre del zip.

## 10. Estructura y ficheros a generar
Árbol completo y tabla:
| Ruta | Responsabilidad | RF |

## 11. Convenciones de formato
Reglas de los apuntes y la documentación que el generador debe respetar (ids XML, `list`/`tree`, etc.).

## 12. Pendientes
(debe quedar vacío)
```

Después muestra al usuario el árbol (sección 10), los modelos (sección 4) y las decisiones (sección 3),
y pregunta con `AskUserQuestion` si la da por buena. Aplica los cambios que pida hasta que la confirme.

## Fase 4 — Generación

Lanza el subagente **`generador-odoo`** con este encargo:
«Genera el módulo y los entregables en resultado/ a partir de specs/spec.md y specs/contexto.md, siguiendo tus instrucciones.»

## Fase 5 — Revisión

1. Lanza el subagente **`revisor-odoo`**: «Revisa resultado/ contra specs/spec.md siguiendo tus instrucciones.»
2. Si el veredicto es **CON FALLOS**, lanza otra vez `generador-odoo` con la lista exacta de fallos:
   «Corrige estos fallos en resultado/ sin cambiar nada más: <lista>». Después, vuelve a revisar.
3. Máximo **3 vueltas**. Si siguen quedando fallos, explícaselos al usuario y pregunta cómo seguir.
4. Las **mejoras opcionales** no las apliques: enséñaselas al usuario y pregúntale.

## Fase 6 — Entrega

1. Si se pidió zip: `python scripts/empaquetar.py resultado/<nombre_tecnico> "resultado/<nombre_zip>"`.
2. Muestra el árbol final de `resultado/` y un resumen: modelos, vistas, RF cubiertos y avisos del validador.
3. Explica cómo instalarlo: copiar `resultado/<nombre_tecnico>` a la carpeta de addons, reiniciar Odoo,
   activar el modo desarrollador, actualizar la lista de aplicaciones e instalar el módulo.
4. Recuerda al usuario que **pruebe el módulo en Odoo**, rellene la columna «Resultado obtenido» de las pruebas
   y repase `EXPLICACION.md` (si se generó) para poder explicar el código en la demostración.
