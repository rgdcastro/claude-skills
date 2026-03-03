# Claude Code Skills Marketplace

A collection of custom skills for Claude Code.

## Available Plugins

| Plugin | Description |
|--------|-------------|
| **feature-mockup-planner** | Generate interactive HTML mockups and phased project plans from feature specs for developer handoff |

## Installation

### Option 1: Add as a marketplace (recommended)

```bash
# In Claude Code, run:
/plugin marketplace add rgdcastro/claude-skills
```

Then install individual plugins:

```bash
/plugin install feature-mockup-planner@claude-skills
```

### Option 2: Browse and install

```bash
# In Claude Code:
/plugin > Discover
# Search for the plugin name
```

## Contributing

Each plugin follows the standard Claude Code plugin structure:

```
plugins/
  plugin-name/
    .claude-plugin/
      plugin.json       # Plugin metadata (required)
    skills/
      skill-name/
        SKILL.md        # Skill definition (required)
    README.md           # Documentation
    LICENSE             # License file
```

## License

MIT License - see individual plugin LICENSE files for details.
