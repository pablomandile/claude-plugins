# pmandile-marketplace

Marketplace de plugins personal para **Claude Code**. Contiene el plugin
`pmandile-toolkit` con mis skills reutilizables.

## Instalar en una PC (una sola vez)

```bash
# 1) Agregar este marketplace desde git
/plugin marketplace add https://github.com/pablomandile/claude-plugins

# 2) Instalar el plugin
/plugin install pmandile-toolkit@pmandile-marketplace

# 3) Recargar (o reiniciar la sesión)
/reload-plugins
```

Una vez instalado, los skills están disponibles en **todos los proyectos** de esa PC
(y en los nuevos), con nombre namespaced: `/pmandile-toolkit:<skill>`.

## Probar local antes de pushear

```bash
/plugin marketplace add C:\Users\pghm\claude-plugins
/plugin install pmandile-toolkit@pmandile-marketplace
/reload-plugins
```

## Actualizar (tras cambios pusheados)

```bash
/plugin marketplace update pmandile-marketplace
```

## Skills incluidos
- **ci-linux-case-sensitivity** — diagnostica/corrige tests que fallan solo en CI/Linux
  y pasan en local, por case-sensitivity del filesystem (típico Laravel + Inertia
  `js/pages` vs `js/Pages`).

## Agregar un skill nuevo
Crear `plugins/pmandile-toolkit/skills/<nombre>/SKILL.md` (frontmatter con `name` y
`description`), commitear y pushear. Subir la `version` en
`plugins/pmandile-toolkit/.claude-plugin/plugin.json` para que las otras PCs reciban
la actualización.

## Estructura
```
claude-plugins/
├── .claude-plugin/
│   └── marketplace.json
└── plugins/
    └── pmandile-toolkit/
        ├── .claude-plugin/
        │   └── plugin.json
        └── skills/
            └── ci-linux-case-sensitivity/
                └── SKILL.md
```
