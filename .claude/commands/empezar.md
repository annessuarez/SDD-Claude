---
description: Lee el enunciado y te pregunta cómo quieres la estructura del código
argument-hint: "[indicaciones opcionales, p. ej. 'en Java con Maven']"
allowed-tools: Read, Glob, Write, AskUserQuestion, Bash(python scripts/extraer_docx.py:*), Bash(py scripts/extraer_docx.py:*)
---

# /empezar — Del enunciado a la especificación

Sigue las reglas de `CLAUDE.md`. Habla en español. Ve fase a fase y no te saltes ninguna.

Indicaciones extra del usuario (pueden estar vacías): $ARGUMENTS

---

## Fase 0 — Comprobar el estado

1. Si ya existe `specs/spec.md`, pregunta con `AskUserQuestion` qué quiere hacer:
   - **Actualizarla**: lee la spec actual y en la Fase 3 pregunta solo lo nuevo o lo que quiera cambiar.
   - **Empezar de cero**: se sobrescribirá al final (avisa de que se pierde la anterior).
   - **Cancelar**: termina.

## Fase 1 — Leer el enunciado

1. Lista todos los ficheros de `enunciado/` con `Glob` (patrón `enunciado/**/*`). Ignora `.gitkeep`.
2. Si no hay ficheros, di al usuario que copie el enunciado en `enunciado/` y **termina**.
3. Lee cada fichero según su tipo:

| Extensión | Cómo leerlo |
|---|---|
| `.pdf` | `Read`. Si tiene más de 10 páginas, léelo por tramos con el parámetro `pages` (máx. 20 por llamada) hasta terminar. |
| `.png`, `.jpg`, `.jpeg`, `.gif`, `.webp` | `Read` (verás la imagen). Describe diagramas, tablas, mockups o capturas que contenga. |
| `.docx` | `python scripts/extraer_docx.py "<ruta>" --imagenes specs/.cache/imagenes`. Después lee con `Read` cada imagen extraída que aparezca en la salida. |
| `.md`, `.txt`, `.sql`, `.json`, `.xml`, `.csv`, código fuente | `Read`. |
| Otros (`.doc`, `.odt`, `.pptx`, `.zip`...) | No los leas. Avisa al usuario de que no están soportados y sugiere convertirlos a PDF o DOCX. |

4. Lee **todos** los ficheros antes de pasar a la siguiente fase. No resumas a medias.

## Fase 2 — Resumen del enunciado

Escribe `specs/enunciado.md` con esta estructura:

```markdown
# Resumen del enunciado

## Ficheros leídos
- `enunciado/xxx.pdf` — qué contiene en una línea

## Objetivo
Qué hay que construir, en 2-4 frases.

## Requisitos detectados
- **RF-01** Descripción. _(fuente: xxx.pdf, pág. 2)_
- **RNF-01** Requisito no funcional (rendimiento, tecnología impuesta, entrega...). _(fuente: ...)_

## Restricciones impuestas por el enunciado
Tecnologías, versiones, formato de entrega, nombres obligatorios... Solo lo que dice el enunciado.

## Dudas y ambigüedades
- Lo que el enunciado no deja claro y habrá que preguntar.
```

Muestra al usuario un resumen breve (objetivo + número de requisitos + dudas) y continúa.

## Fase 3 — Preguntas sobre la estructura del código

Usa `AskUserQuestion` en **rondas** (máximo 4 preguntas por llamada). Reglas:

- **No preguntes lo que el enunciado ya impone.** Si exige Java 17 y Maven, apúntalo como decisión y no lo preguntes.
- Las opciones tienen que salir del enunciado y del contexto (p. ej. si es una asignatura de Acceso a Datos, ofrece JDBC, JPA/Hibernate, ficheros...). Pon tu recomendación la primera, con "(Recomendado)".
- Si el usuario elige "Other" o da una respuesta abierta, respétala tal cual.
- Si una respuesta abre nuevas dudas, haz una ronda extra.

Temas que hay que cubrir (adáptalos y omite los que no apliquen):

**Ronda 1 — Base tecnológica**
- Lenguaje y versión
- Herramienta de construcción / gestor de dependencias (Maven, Gradle, npm, pip...)
- Tipo de aplicación (consola, escritorio, web, API REST, librería)
- Framework principal, si aplica

**Ronda 2 — Arquitectura**
- Patrón (capas MVC, DAO + servicio, hexagonal, script simple...)
- Organización de paquetes/carpetas (por capa o por funcionalidad)
- Paquete o namespace raíz (p. ej. `com.empresa.proyecto`)
- Persistencia (BD relacional, fichero, en memoria...) y cómo se accede

**Ronda 3 — Calidad y estilo**
- Tests (ninguno, unitarios, unitarios + integración) y framework
- Idioma del código y comentarios (español / inglés)
- Nivel de documentación (Javadoc/docstrings, README)
- Manejo de errores y logs

**Ronda 4 — Entrega** (solo si aplica)
- Ficheros extra (script SQL, datos de ejemplo, docker-compose, `.gitignore`...)
- Formato de entrega que pida el enunciado

## Fase 4 — Escribir la especificación

Escribe `specs/spec.md` con esta estructura. Es la **única** fuente que usará `/exportar`, así que tiene que ser completa y concreta:

```markdown
# Especificación: <nombre del proyecto>

> Generada con /empezar el <fecha>. Fuente: specs/enunciado.md

## 1. Resumen
Qué se construye y para qué.

## 2. Requisitos funcionales
- **RF-01** ... — Criterio de aceptación: ...

## 3. Requisitos no funcionales
- **RNF-01** ...

## 4. Decisiones técnicas
| Tema | Decisión | Origen |
|---|---|---|
| Lenguaje | Java 17 | Enunciado |
| Persistencia | JDBC + MySQL | Usuario |

## 5. Modelo de datos
Entidades, atributos, tipos y relaciones (y tablas si hay BD).

## 6. Estructura del proyecto
Árbol completo de carpetas y ficheros que se van a generar.

## 7. Ficheros a generar
| Ruta | Responsabilidad | Requisitos que cubre |
|---|---|---|
| src/main/java/.../Main.java | Punto de entrada y menú | RF-01 |

## 8. Convenciones
Idioma, nombres, estilo, comentarios, tests, manejo de errores.

## 9. Pendientes
Lo que el usuario no ha decidido todavía (debería quedar vacío).
```

## Fase 5 — Confirmar

1. Muestra al usuario el árbol de la sección 6 y la tabla de decisiones de la sección 4.
2. Pregunta con `AskUserQuestion` si la da por buena o quiere cambiar algo.
3. Si quiere cambios, aplícalos en `specs/spec.md` y vuelve a confirmar.
4. Cuando esté conforme, dile que el siguiente paso es **`/exportar`** para generar el código en `salida/`.

**No generes código en este comando.** Solo `specs/enunciado.md` y `specs/spec.md`.
