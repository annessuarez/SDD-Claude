# SDD

Herramienta de **Spec-Driven Development** basada en [Claude Code](https://claude.com/claude-code), con un orquestador que coordina subagentes.

## Requisitos

- [Claude Code](https://claude.com/claude-code)
- Python 3.8+ (solo para leer `.docx`; no necesita librerías extra)

## Cómo se usa

1. Clona el repositorio y entra en la carpeta:
   ```bash
   git clone https://github.com/annessuarez/SDD.git
   cd SDD
   ```
2. Copia los ficheros del enunciado (PDF, DOCX, PNG, JPG, MD, TXT) en la carpeta `enunciado/`.
3. Abre Claude Code en la carpeta y ejecuta:

| Comando | Qué hace |
|---|---|
| `/empezar` | Lee `enunciado/`, te pregunta cómo quieres la estructura del código y guarda la especificación en `specs/` |
| `/exportar` | Genera en `salida/` todos los ficheros de código definidos en la especificación |

## Estructura

```
SDD/
├── .claude/
│   ├── commands/      # /empezar, /exportar
│   └── agents/        # orquestador y subagentes
├── enunciado/         # tus ficheros de entrada
├── specs/             # especificación generada
├── salida/            # código generado
└── CLAUDE.md          # reglas del flujo SDD
```

## Estado

🚧 En construcción, paso a paso.
