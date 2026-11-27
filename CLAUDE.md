# SDD — Herramienta de Spec-Driven Development

Este repositorio es una herramienta de **desarrollo guiado por especificaciones** que funciona sobre Claude Code.
El flujo convierte un enunciado (PDF, DOCX, imágenes, texto) en una especificación acordada con el usuario,
y después en código generado.

## Flujo

1. **Enunciado** → el usuario deja los ficheros del ejercicio/proyecto en `enunciado/`.
2. **`/empezar`** → se leen los ficheros de `enunciado/`, se hacen preguntas al usuario sobre cómo quiere
   la estructura del código y se guarda todo en `specs/`.
3. **`/exportar`** → a partir de `specs/`, se genera el código completo en `salida/`.

## Carpetas

| Carpeta | Para qué sirve | ¿Se edita a mano? |
|---|---|---|
| `enunciado/` | Ficheros de entrada (pdf, docx, png, jpg, md, txt) | Sí, el usuario |
| `specs/` | Especificación generada y decisiones del usuario | Lo genera `/empezar` |
| `salida/` | Código generado | Lo genera `/exportar` |
| `.claude/commands/` | Comandos de la herramienta | Solo al desarrollar la herramienta |
| `.claude/agents/` | Subagentes (orquestador y especialistas) | Solo al desarrollar la herramienta |

## Reglas generales

- Habla siempre en **español** con el usuario.
- **Nunca inventes requisitos**: si algo no aparece en el enunciado ni lo ha decidido el usuario, pregúntalo.
- `enunciado/` es de **solo lectura**: no modifiques ni borres nada ahí.
- La fuente de verdad para generar código es `specs/`, no la conversación.
- El orquestador (`.claude/agents/orquestador.md`) decide qué fase toca y a qué subagente se delega.
