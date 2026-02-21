# 🤖 OpenCode Agents

**Repositorio de configuración de agentes para OpenCode.**

Este repo contiene la definición de agentes especializados para desarrollo asistido por IA.

---

## 📋 Agentes Disponibles

| Agente | Rol | Descripción |
|--------|-----|-------------|
| **orchestrator** | Primary | Coordina el workflow de desarrollo |
| **spec** | Sub-agent | Product Owner / Especificaciones |
| **architect** | Sub-agent | Decisiones de arquitectura |
| **dev-backend** | Sub-agent | Implementación backend |
| **dev-frontend** | Sub-agent | Implementación frontend |
| **tester** | Sub-agent | Unit tests |
| **qa** | Sub-agent | Integration testing |
| **reviewer** | Sub-agent | Code review |

---

## 📁 Estructura

```
opencode-agents/
├── agents/               # Definición de agentes
│   ├── orchestrator.md
│   ├── spec.md
│   ├── architect.md
│   ├── backend.md
│   ├── frontend.md
│   ├── tester.md
│   ├── qa.md
│   └── reviewer.md
├── config.yaml          # Configuración global
└── README.md           # Este archivo
```

---

## 🚀 Uso

### Instalación Global

Copiar estos archivos a `~/.config/opencode/`:

```bash
# Crear directorio si no existe
mkdir -p ~/.config/opencode/agents

# Copiar agentes
cp *.md ~/.config/opencode/agents/

# Copiar configuración
cp config.yaml ~/.config/opencode/
```

### Uso en Proyecto

Crear estructura `.opencode/` en cada proyecto:

```bash
mkdir -p .opencode/context .opencode/skills
```

Archivos de contexto por proyecto:
- `product.md` - Especificaciones (mantenido por spec)
- `architecture.md` - Arquitectura (mantenido por architect)
- `decisions.md` - Decisiones (mantenido por orchestrator)

---

## 🔄 Workflow de Desarrollo

```
Jira Ticket → spec → architect → dev-* → tester → qa → reviewer
```

1. **spec** analiza requisitos y crea especificaciones
2. **architect** diseña la solución técnica
3. **dev-backend/dev-frontend** implementan
4. **tester** crea unit tests
5. **qa** verifica integración
6. **reviewer** valida todo

---

## 📝 Mantenimiento

Este repo es solo para mantener sincronizados los archivos `.md` de los agentes.

**Para actualizar:**
1. Modificar archivos en este repo
2. Hacer push a GitHub
3. Copiar a `~/.config/opencode/` donde corresponda

---

## 🔗 Links

- **OpenCode:** https://opencode.ai
- **Documentación:** https://docs.opencode.ai

---

*Configuración mantenida por: Iris* 🌈
