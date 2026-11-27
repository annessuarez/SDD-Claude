# SDD — Orquestador para módulos de Odoo 20

Este repositorio es una herramienta de **desarrollo guiado por especificaciones (SDD)** sobre Claude Code.
Convierte el material de una práctica (enunciado, apuntes y documentación) en un **módulo de Odoo 20**
instalable, después de acordar con el usuario cómo tiene que ser.

## Comando

**`/start`** ([.claude/commands/start.md](.claude/commands/start.md)) es el orquestador. Ejecuta las fases en orden:

```
entrada/ ──► lector-entrada ──► specs/contexto.md
                                     │
                  preguntas al usuario (orquestador)
                                     ▼
                               specs/spec.md  (confirmada por el usuario)
                                     │
                 generador-odoo ◄──► revisor-odoo   (hasta 3 vueltas)
                                     ▼
                                 resultado/
```

## Ficheros de entrada (`entrada/`)

| Fichero | Rol | Qué aporta |
|---|---|---|
| `enunciado.docx` | ENUNCIADO | **Qué** construir: requisitos, pruebas, entregables |
| `apuntes.docx` | APUNTES | **Cómo** se hace en clase: estructura, estilo, patrones |
| `documentacion.txt` | DOCUMENTACIÓN | **Formato** técnico de Odoo 20 |
| Cualquier otro (pdf, png, jpg, docx, txt...) | APOYO | Capturas, diagramas, ejemplos |

Los nombres se reconocen sin distinguir mayúsculas ni tildes.

## Prioridad cuando las fuentes no coinciden

1. Lo que decide el usuario en `/start` (queda en `specs/spec.md`).
2. Lo que **impone el enunciado**.
3. El **formato** de `documentacion.txt`.
4. El **estilo** de `apuntes.docx`.
5. El conocimiento general de Odoo (solo si nada de lo anterior lo cubre).

## Reglas generales

- Habla siempre en **español** con el usuario.
- **No inventes requisitos**: si algo no está en las fuentes ni lo ha decidido el usuario, pregúntalo.
- `entrada/` es de **solo lectura**.
- Los subagentes no hablan con el usuario: las preguntas las hace siempre el orquestador.
- Antes de dar el módulo por terminado, `python scripts/validar_modulo.py resultado/<modulo> --odoo 20`
  tiene que salir sin errores.

## Carpetas

| Carpeta | Contenido |
|---|---|
| `entrada/` | Ficheros del usuario (no se suben al repositorio) |
| `specs/` | `contexto.md` (lo leído) y `spec.md` (lo acordado) |
| `resultado/` | Módulo generado, documentos de entrega y zip |
| `.claude/commands/` | `/start` (orquestador) |
| `.claude/agents/` | `lector-entrada`, `generador-odoo`, `revisor-odoo` |
| `scripts/` | `extraer_docx.py`, `validar_modulo.py`, `empaquetar.py` |
