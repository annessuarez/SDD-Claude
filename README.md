# SDD — Orquestador de módulos de Odoo 20

Herramienta de **Spec-Driven Development** basada en [Claude Code](https://claude.com/claude-code).
Lee el enunciado, los apuntes y la documentación de una práctica, te hace preguntas sobre cómo quieres el
módulo y genera un **módulo de Odoo 20** listo para instalar.

## Requisitos

- [Claude Code](https://claude.com/claude-code)
- Python 3.8 o superior (sin librerías extra)

## Cómo se usa

1. Clona el repositorio:
   ```bash
   git clone https://github.com/annessuarez/SDD.git
   cd SDD
   ```
2. Copia en `entrada/`:
   - `enunciado.docx`: qué hay que hacer.
   - `apuntes.docx`: cómo se ha explicado en clase.
   - `documentacion.txt`: el formato de Odoo 20.
   - Cualquier material extra: PDF, PNG, JPG, DOCX, TXT…
3. Abre Claude Code en la carpeta y escribe **`/start`**.
4. Responde a las preguntas y confirma la especificación.
5. Recoge el resultado en `resultado/`.

## Qué hace `/start`

| Fase | Qué pasa |
|---|---|
| 1. Leer entrada | El subagente `lector-entrada` lee todos los ficheros y resume requisitos, convenciones y formato en `specs/contexto.md` |
| 2. Preguntas | El orquestador te pregunta por rondas: identidad del módulo, dudas del enunciado, modelos y campos, seguridad, datos y entregables |
| 3. Especificación | Escribe `specs/spec.md` y te la enseña para que la confirmes |
| 4. Generación | El subagente `generador-odoo` escribe el módulo y los documentos |
| 5. Revisión | El subagente `revisor-odoo` lo comprueba contra la spec. Si hay fallos, se corrigen (hasta 3 vueltas) |
| 6. Entrega | Genera el zip y te explica cómo instalarlo |

## Qué obtienes en `resultado/`

```
resultado/
├── <nombre_tecnico>/          # módulo de Odoo 20 instalable
├── README.md                  # si lo pides
├── ANALISIS.md                # análisis de requisitos, si lo pides
├── PRUEBAS.md                 # tabla de pruebas, si la pides
├── EXPLICACION.md             # explicación del código para la defensa, si la pides
├── INFORME_GENERACION.md      # qué se ha generado y qué RF cubre cada fichero
└── <Apellidos_Nombre_X>.zip   # si lo pides
```

## Scripts

| Script | Uso |
|---|---|
| `scripts/extraer_docx.py` | `python scripts/extraer_docx.py fichero.docx [--imagenes carpeta]` |
| `scripts/validar_modulo.py` | `python scripts/validar_modulo.py resultado/modulo --odoo 20` |
| `scripts/empaquetar.py` | `python scripts/empaquetar.py resultado/modulo resultado/Nombre.zip` |

El validador no necesita Odoo instalado. Comprueba:
- El manifiesto, el Python y el XML.
- Que no haya ids duplicados ni referencias rotas.
- Que no se use sintaxis antigua (`attrs`, `states`, `<tree>`).
- Los permisos de `ir.model.access.csv`.

> ⚠️ El código generado hay que **probarlo en Odoo** y entenderlo. La herramienta te ayuda a llegar antes,
> pero en la defensa tendrás que explicar cómo funciona.
