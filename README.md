# 🤖 OpenCode Agents

Configuración de agentes para OpenCode - workflow de desarrollo asistido por IA.

## Agentes Disponibles

- **orchestrator** - Coordina el workflow de desarrollo
- **spec** - Product Owner / Especificaciones  
- **architect** - Decisiones de arquitectura
- **dev-backend** - Implementación backend
- **dev-frontend** - Implementación frontend
- **tester** - Unit tests
- **qa** - Integration testing
- **reviewer** - Code review

## Estructura

```
~/.config/opencode/
├── agents/           # Definición de agentes
│   ├── orchestrator.md
│   ├── spec.md
│   ├── architect.md
│   ├── backend.md
│   ├── frontend.md
│   ├── tester.md
│   ├── qa.md
│   └── reviewer.md
└── config.yaml      # Configuración global
```

## Instalación

```bash
# Clonar en ~/.config/opencode
git clone https://github.com/irishelpful1995/opencode-agents.git ~/.config/opencode
```

## Uso

```bash
opencode run orchestrator "Crear nueva feature"
opencode run spec "Especificar requisitos"
```

---

*Configuración mantenida por: Iris* 🌈
