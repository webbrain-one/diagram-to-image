

# Diagrama a Imagen

[中文](README.zh.md)

`diagram-to-image` es una Habilidad de Agente que convierte diagramas de texto ASCII o Unicode en Markdown a imágenes PNG fieles de [draw.io](http://draw.io). Extrae bloques de diagrama candidatos, los clasifica, pregunta al usuario qué diagramas procesar, genera XML de [draw.io](http://draw.io), realiza verificaciones locales del XML y exporta los PNG a través del servidor MCP de [draw.io](http://draw.io).

## Prerrequisitos

Instala y habilita el servidor MCP de [draw.io](http://draw.io) desde [DayuanJiang/next-ai-draw-io](https://github.com/DayuanJiang/next-ai-draw-io/) antes de usar esta habilidad. Sin ese servidor MCP, la habilidad aún puede extraer bloques de diagrama y revisar el XML, pero no puede abrir una sesión de [draw.io](http://draw.io) ni exportar archivos PNG.

MCP configuration example from the upstream README:

```json
{
  "mcpServers": {
    "drawio": {
      "command": "npx",
      "args": ["@next-ai-drawio/mcp-server@latest"]
    }
  }
}
```

Claude Code CLI example:

```bash
claude mcp add drawio -- npx @next-ai-drawio/mcp-server@latest
```

También necesitarás:

- Python 3 para los scripts de extracción y validación local.
- Un entorno de ejecución de Agente como Codex o Claude Code.

## Instalación

### Instalación con un solo comando (recomendado)

```bash
npx @zju-zhanglu/diagram-to-image
```

El asistente interactivo te guía a través de dos opciones:

1. **Selección de Agente** — a qué entornos de Agente instalar (Codex, Claude Code o todos).
2. **Ámbito** — instalar globalmente (disponible en todos los proyectos) o solo para el proyecto actual.

### Instalación no interactiva

```bash
# Install to all agents, global scope (default)
npx @zju-zhanglu/diagram-to-image install --all

# Install to specific agents
npx @zju-zhanglu/diagram-to-image install --agent codex --agent claude-code

# Install to current project only
npx @zju-zhanglu/diagram-to-image install --all --scope project
```

### Automation via environment variables

```bash
DIAGRAM_TO_IMAGE_AGENTS=codex,claude-code DIAGRAM_TO_IMAGE_SCOPE=global \
  npm install -g @zju-zhanglu/diagram-to-image

DIAGRAM_TO_IMAGE_AGENTS=all DIAGRAM_TO_IMAGE_SCOPE=project \
  npm install @zju-zhanglu/diagram-to-image
```

### Agentes compatibles

- `codex`
- `claude-code`

### Ámbitos de instalación

| Ámbito | Ruta de Codex | Ruta de Claude Code |
| --- | --- | --- |
| `global` (predeterminado) | `$CODEX_HOME/skills/diagram-to-image` o `~/.codex/skills/diagram-to-image` | `$CLAUDE_HOME/skills/diagram-to-image` o `~/.claude/skills/diagram-to-image` |
| `project` | `./.codex/skills/diagram-to-image` | `./.claude/skills/diagram-to-image` |

### Desinstalación

```bash
# Remove from all agents, both global and project
npx @zju-zhanglu/diagram-to-image uninstall

# Remove from specific agents
npx @zju-zhanglu/diagram-to-image uninstall --agent codex

# Remove only from project scope
npx @zju-zhanglu/diagram-to-image uninstall --all --scope project
```

La desinstalación elimina el directorio `diagram-to-image/` de la ruta de habilidades del agente. NO desinstala el paquete npm — para eso, utiliza `npm uninstall -g @zju-zhanglu/diagram-to-image`.

## Uso

En un Agente con conciencia de habilidades, pregunta:

```text
/diagram-to-image convert @/absolute/path/to/doc.md
```

Para omitir la revisión manual, la solicitud original debe indicarlo explícitamente:

```text
/diagram-to-image convert @/absolute/path/to/doc.md and skip manual review.
```

## Flujo de trabajo

1. Extraer bloques de diagrama candidatos del Markdown.
2. Clasificar cada candidato como `architecture`, `flowchart` o `sequence`.
3. Mostrar los candidatos y esperar a que el usuario elija qué diagramas procesar.
4. Generar un XML de [draw.io](http://draw.io) de una página para cada diagrama seleccionado.
5. Revisar el XML con `references/xml-review-checklist.md`.
6. Ejecutar `scripts/lint_drawio_xml.py`.
7. Abrir el diagrama a través del servidor MCP de [draw.io](http://draw.io), esperar la aprobación manual o una omisión explícita, y luego exportar el PNG.
8. Devolver las rutas de los PNG y un breve resumen de verificación.

Por defecto, las salidas se escriben junto al archivo Markdown de entrada:

```text
INPUT_DIR/
└── diagram-images/
    ├── diagram-blocks.json
    ├── diagram-001.xml
    └── diagram-001.png
```

## Criterios de calidad

- Preservar etiquetas, jerarquía y relaciones importantes del original.
- Los diagramas de arquitectura deben mantener la jerarquía real de contenedores; no aplanar las estructuras anidadas en tarjetas no relacionadas.
- Usar rectángulos redondeados ligeros: `rounded=1;arcSize=1`.
- Usar `PingFang SC` para etiquetas en chino por defecto.
- Mantener el texto predeterminado en 13px o mayor.
- Mantener el lienzo ajustado, sin recortes ni márgenes en blanco grandes.
- Rutea los conectores lejos del texto y las formas importantes.

Consulta las reglas detalladas en:

- `SKILL.md`
- `references/architecture-layout-algorithm.md`
- `references/xml-review-checklist.md`

## Licencia

MIT. Consulta `LICENSE`.
