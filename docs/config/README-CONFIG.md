# ⚡ Configuración Rápida - Canopy

## 🎯 Objetivo

Canopy es el sistema de documentación y conocimiento del ecosistema Overstory, usando Markdown + grafos semánticos.

---

## 📋 1. Archivos Creados

| Archivo | Propósito |
|---------|-----------|
| `docs/config/README-CONFIG.md` | Esta guía rápida |
| `docs/config/GRAPH-GUIDE.md` | Guía del grafo de conocimiento |
| `docs/config/config.yaml.example` | Ejemplo de configuración |
| `docs/config/.env.example` | Plantilla de variables de entorno |

---

## 🚀 2. Configuración en 3 Pasos

### **Paso 1: Instalar Canopy**

```bash
# Canopy viene integrado en proyectos Overstory
# Verificar instalación
canopy --version

# O instalar globalmente
bun install -g @os-eco/canopy
```

---

### **Paso 2: Inicializar Canopy**

```bash
# Inicializar en proyecto existente
canopy init

# Esto crea:
# - .canopy/
#   - config.yaml
#   - notes/
#   - graph/
```

---

### **Paso 3: Configurar Basic Memory**

```bash
# Canopy usa Basic Memory como backend
# Instalar Basic Memory
uv tool install basic-memory

# Inicializar memoria
memory init
```

---

## 🎯 3. Comandos Principales

### **Gestión de Notas**

```bash
# Crear nota
canopy note create "Architecture Decision" --directory decisions

# Leer nota
canopy note read "architecture-decision"

# Editar nota
canopy note edit "architecture-decision"

# Mover nota
canopy note move "architecture-decision" --to decisions/final

# Eliminar nota
canopy note delete "architecture-decision"
```

---

### **Búsqueda y Descubrimiento**

```bash
# Búsqueda full-text
canopy search "database patterns"

# Búsqueda semántica
canopy semantic-search "connection pooling"

# Búsqueda por tags
canopy search --tags database,performance

# Búsqueda por categoría
canopy search --category decisions
```

---

### **Grafo de Conocimiento**

```bash
# Ver grafo
canopy graph view

# Exportar grafo
canopy graph export --format json

# Analizar grafo
canopy graph analyze

# Ver nodos relacionados
canopy graph related "architecture-decision"
```

---

### **Timeline y Actividad**

```bash
# Ver timeline de actividad
canopy timeline --since "7 days ago"

# Ver notas recientes
canopy recent --limit 10

# Ver notas por categoría
canopy timeline --category decisions
```

---

### **Contexto y Sesiones**

```bash
# Iniciar sesión
canopy session start "Sprint Planning"

# Guardar contexto
canopy context save "sprint-goals"

# Restaurar contexto
canopy context restore "sprint-goals"

# Exportar sesión
canopy session export --format markdown
```

---

## 📊 4. Estructura de Directorios

```
project/
├── .canopy/
│   ├── config.yaml          # Configuración
│   ├── notes/
│   │   ├── decisions/
│   │   │   ├── architecture-decision.md
│   │   │   └── database-choice.md
│   │   ├── patterns/
│   │   │   ├── repository-pattern.md
│   │   │   └── observer-pattern.md
│   │   └── meetings/
│   │       └── sprint-planning-1.md
│   └── graph/
│       ├── graph.json       # Grafo exportado
│       └── analysis.json    # Análisis del grafo
├── .memory/
│   └── notes/               # Basic Memory notes
└── docs/
    └── config/
        └── README-CONFIG.md
```

---

## 🎯 5. Formato de Notas

### **Nota Básica**

```markdown
---
title: Architecture Decision
permalink: architecture-decision
tags:
  - architecture
  - decisions
category: decisions
created: 2026-03-14T10:00:00.000Z
---

# Architecture Decision

## Context
We need to choose a database for the project.

## Decision
PostgreSQL is the chosen database.

## Consequences
- ACID compliance
- JSON support
- Strong community
```

---

### **Nota con Relaciones**

```markdown
---
title: Repository Pattern
permalink: repository-pattern
tags:
  - patterns
  - database
category: patterns
related:
  - architecture-decision
  - database-choice
---

# Repository Pattern

## Description
Abstract database access behind a repository interface.

## Related Decisions
- [[architecture-decision]]
- [[database-choice]]

## Implementation
See `src/database/repository.ts`
```

---

### **Nota de Reunión**

```markdown
---
title: Sprint Planning #1
permalink: sprint-planning-1
tags:
  - meetings
  - sprint
category: meetings
date: 2026-03-14
attendees:
  - Alice
  - Bob
---

# Sprint Planning #1

## Goals
- Implement user authentication
- Set up database

## Action Items
- [ ] Alice: Set up PostgreSQL
- [ ] Bob: Create user schema
```

---

## 💡 6. Casos de Uso

### **Decisiones de Arquitectura**

```bash
# Crear decisión
canopy note create "Database Choice" \
  --directory decisions \
  --tags database,architecture

# Relacionar con otras decisiones
canopy link "database-choice" --to "architecture-decision" --type "supports"

# Buscar decisiones relacionadas
canopy search "database" --category decisions
```

---

### **Patrones de Diseño**

```bash
# Crear patrón
canopy note create "Repository Pattern" \
  --directory patterns \
  --tags patterns,database

# Agregar ejemplos
canopy edit "repository-pattern" --append "## Examples\n\nSee src/database/"

# Buscar patrones
canopy search --tags patterns
```

---

### **Documentación de Reuniones**

```bash
# Crear nota de reunión
canopy note create "Sprint Planning #1" \
  --directory meetings \
  --tags meetings,sprint

# Agregar attendees
canopy edit "sprint-planning-1" --append "## Attendees\n\n- Alice\n- Bob"

# Exportar acta
canopy export "sprint-planning-1" --format pdf
```

---

## 🔗 7. Integración con Ecosistema

### **Overstory Integration**

```yaml
# .canopy/config.yaml
overstory:
  enabled: true
  syncAgents: true
  syncDecisions: true
```

---

### **Mulch Integration**

```bash
# Exportar expertise a Canopy
ml prime > .canopy/notes/expertise.md

# Importar decisiones de Canopy a Mulch
canopy export --category decisions --format mulch > .mulch/records/decisions.json
```

---

### **Sapling Integration**

```bash
# Usar Canopy como contexto para Sapling
canopy context save "current-sprint"
sapling run "Implement feature" --context .canopy/notes/
```

---

## 🛠️ 8. Troubleshooting

### **Error: `Canopy not initialized`**

```bash
# Inicializar Canopy
canopy init

# Verificar configuración
cat .canopy/config.yaml
```

---

### **Error: `Basic Memory not found`**

```bash
# Instalar Basic Memory
uv tool install basic-memory

# Verificar instalación
memory --version
```

---

### **Error: `Note not found`**

```bash
# Listar notas disponibles
canopy list

# Buscar nota
canopy search "title"
```

---

### **Error: `Graph export failed`**

```bash
# Verificar permisos
ls -la .canopy/graph/

# Re-crear grafo
canopy graph rebuild
```

---

## ✅ 9. Checklist Final

- [ ] **1. Instalar Canopy** globalmente o en proyecto
- [ ] **2. Inicializar Canopy** con `canopy init`
- [ ] **3. Instalar Basic Memory** con `uv tool install basic-memory`
- [ ] **4. Crear primera nota** con `canopy note create`
- [ ] **5. Configurar integración** con Overstory/Mulch
- [ ] **6. Exportar grafo** con `canopy graph export`

---

**¡Listo! Tu configuración de Canopy está activa.** 🚀

**Última actualización:** 2026-03-14
