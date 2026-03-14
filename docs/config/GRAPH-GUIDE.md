# 🌳 Graph Guide - Canopy

## Visión General

Canopy usa un **grafo de conocimiento** para conectar notas, decisiones, patrones y documentación del proyecto.

---

## 1. Estructura del Grafo

### **Nodos (Entities)**

Cada nota es un nodo en el grafo:

```json
{
  "id": "architecture-decision",
  "type": "decision",
  "title": "Architecture Decision",
  "permalink": "architecture-decision",
  "tags": ["architecture", "decisions"],
  "category": "decisions",
  "createdAt": "2026-03-14T10:00:00.000Z",
  "updatedAt": "2026-03-14T12:00:00.000Z"
}
```

---

### **Aristas (Relaciones)**

Las conexiones entre notas:

```json
{
  "source": "repository-pattern",
  "target": "architecture-decision",
  "type": "supports",
  "metadata": {
    "createdAt": "2026-03-14T11:00:00.000Z"
  }
}
```

---

## 2. Tipos de Relaciones

### **supports**

Una nota soporta o justifica otra.

```markdown
---
title: PostgreSQL Choice
related:
  - architecture-decision
relationType: supports
---

PostgreSQL supports our architecture because:
- ACID compliance
- JSON support
```

---

### **depends_on**

Una nota depende de otra.

```markdown
---
title: User Authentication
related:
  - database-schema
relationType: depends_on
---

Authentication depends on database schema.
```

---

### **references**

Una nota referencia otra.

```markdown
---
title: Implementation Guide
related:
  - repository-pattern
relationType: references
---

This guide references the repository pattern.
```

---

### **implements**

Una nota implementa un patrón o decisión.

```markdown
---
title: UserRepository
related:
  - repository-pattern
relationType: implements
---

UserRepository implements the repository pattern.
```

---

### **extends**

Una nota extiende o agrega a otra.

```markdown
---
title: Advanced Repository Pattern
related:
  - repository-pattern
relationType: extends
---

This extends the basic repository pattern.
```

---

### **related_to**

Relación genérica entre notas.

```markdown
---
title: Caching Strategy
related:
  - database-optimization
relationType: related_to
---

Caching is related to database optimization.
```

---

### **blocks**

Una nota bloquea a otra.

```markdown
---
title: Missing Tests
related:
  - production-deployment
relationType: blocks
---

Missing tests block production deployment.
```

---

### **blocked_by**

Una nota está bloqueada por otra.

```markdown
---
title: Production Deployment
related:
  - missing-tests
relationType: blocked_by
---

Deployment is blocked by missing tests.
```

---

### **parent_of / child_of**

Relación jerárquica.

```markdown
---
title: Database Design
related:
  - user-table
relationType: parent_of
---

Database design is parent of user table design.
```

---

### **has_task**

Una nota tiene una tarea asociada.

```markdown
---
title: Sprint Goals
related:
  - implement-auth
relationType: has_task
---

Sprint goals include implementing auth.
```

---

### **documented_in**

Una nota está documentada en otra.

```markdown
---
title: API Design
related:
  - api-documentation
relationType: documented_in
---

API design is documented in API docs.
```

---

### **serves**

Una nota sirve a un propósito.

```markdown
---
title: Authentication Service
related:
  - user-security
relationType: serves
---

Auth service serves user security.
```

---

### **leads_to**

Una nota lleva a otra.

```markdown
---
title: Database Migration
related:
  - schema-update
relationType: leads_to
---

Migration leads to schema update.
```

---

## 3. Crear Relaciones

### **Vía CLI**

```bash
# Crear relación
canopy link "repository-pattern" --to "architecture-decision" --type "supports"

# Crear relación bidireccional
canopy link "user-auth" --to "database-schema" --type "depends_on" --bidirectional

# Eliminar relación
canopy unlink "note-a" --from "note-b"
```

---

### **Vía Frontmatter**

```markdown
---
title: Repository Pattern
related:
  - architecture-decision
relationType: supports
---
```

---

### **Vía WikiLinks**

```markdown
# Repository Pattern

This pattern supports [[architecture-decision]].

It depends on [[database-schema]].
```

---

## 4. Consultar el Grafo

### **Ver Grafo Completo**

```bash
# Ver grafo
canopy graph view

# Exportar grafo
canopy graph export --format json

# Exportar en formato Mermaid
canopy graph export --format mermaid > graph.md
```

---

### **Buscar Nodos Relacionados**

```bash
# Ver relacionados de una nota
canopy graph related "architecture-decision"

# Ver relacionados por tipo
canopy graph related "architecture-decision" --type "supports"

# Ver relacionados por profundidad
canopy graph related "architecture-decision" --depth 2
```

---

### **Analizar Grafo**

```bash
# Análisis completo
canopy graph analyze

# Ver nodos centrales (hubs)
canopy graph analyze --find hubs

# Ver nodos aislados
canopy graph analyze --find isolated

# Ver densidad del grafo
canopy graph analyze --metrics
```

---

## 5. Visualizar el Grafo

### **Mermaid Diagram**

```bash
# Exportar a Mermaid
canopy graph export --format mermaid > graph.md
```

```mermaid
graph TD
  A[Architecture Decision] -->|supports| B[PostgreSQL Choice]
  A -->|supports| C[Repository Pattern]
  C -->|implements| D[UserRepository]
  C -->|implements| E[PostRepository]
  B -->|depends_on| F[Database Schema]
```

---

### **Graphviz DOT**

```bash
# Exportar a DOT
canopy graph export --format dot > graph.dot

# Renderizar con Graphviz
dot -Tpng graph.dot -o graph.png
```

---

### **Interactive View**

```bash
# Abrir visor interactivo
canopy graph view --interactive

# Abrir en navegador
canopy graph view --browser
```

---

## 6. Análisis del Grafo

### **Métricas Disponibles**

```bash
canopy graph analyze --metrics
```

**Output:**
```
Graph Metrics:
- Nodes: 25
- Edges: 42
- Density: 0.134
- Average Degree: 3.36
- Clustering Coefficient: 0.45
- Diameter: 5
- Connected Components: 1

Hub Nodes:
1. architecture-decision (degree: 8)
2. database-schema (degree: 6)
3. repository-pattern (degree: 5)

Isolated Nodes:
- meeting-notes-2026-01-15 (no connections)
```

---

### **Encontrar Patrones**

```bash
# Encontrar patrones comunes
canopy graph analyze --find patterns

# Encontrar cuellos de botella
canopy graph analyze --find bottlenecks

# Encontrar clusters
canopy graph analyze --find clusters
```

---

## 7. Mantener el Grafo

### **Validar Relaciones**

```bash
# Validar grafo
canopy graph validate

# Encontrar relaciones rotas
canopy graph validate --find broken

# Reparar grafo
canopy graph repair
```

---

### **Limpiar Grafo**

```bash
# Encontrar nodos huérfanos
canopy graph find orphans

# Eliminar nodos huérfanos
canopy graph cleanup --remove orphans

# Compactar grafo
canopy graph compact
```

---

### **Backup y Restore**

```bash
# Exportar backup
canopy graph backup > graph-backup.json

# Importar backup
canopy graph restore graph-backup.json

# Ver historial de backups
canopy graph backups list
```

---

## 8. Integración con Ecosistema

### **Overstory**

```yaml
# .canopy/config.yaml
overstory:
  syncDecisions: true
  syncAgents: true
  
  # Mapeo de agentes a notas
  agentMapping:
    builder: notes/builder-guide.md
    reviewer: notes/review-checklist.md
```

---

### **Mulch**

```bash
# Exportar expertise a Canopy
ml prime > .canopy/notes/expertise.md

# Importar decisiones a Mulch
canopy export --category decisions --format mulch > .mulch/records/decisions.json
```

---

### **Sapling**

```bash
# Usar Canopy como contexto
canopy context save "current-sprint"
sapling run "Implement feature" --context .canopy/notes/
```

---

## 9. Ejemplos de Uso

### **Documentar Decisión de Arquitectura**

```bash
# Crear decisión
canopy note create "Database Choice" \
  --directory decisions \
  --tags database,architecture

# Crear patrón relacionado
canopy note create "Repository Pattern" \
  --directory patterns \
  --tags patterns,database

# Relacionar
canopy link "repository-pattern" --to "database-choice" --type "implements"

# Ver grafo
canopy graph view
```

---

### **Documentar Sprint**

```bash
# Crear nota de sprint
canopy note create "Sprint 1 Goals" \
  --directory sprints \
  --tags sprint,goals

# Crear tareas
canopy note create "Implement Auth" \
  --directory tasks \
  --tags task,auth

# Relacionar
canopy link "sprint-1-goals" --to "implement-auth" --type "has_task"

# Ver timeline
canopy timeline --category sprints
```

---

## 10. Troubleshooting

### **Error: `Graph not found`**

```bash
# Inicializar grafo
canopy graph init

# Rebuild grafo
canopy graph rebuild
```

---

### **Error: `Broken relationship`**

```bash
# Encontrar relaciones rotas
canopy graph validate --find broken

# Reparar
canopy graph repair
```

---

### **Error: `Circular dependency`**

```bash
# Encontrar ciclos
canopy graph analyze --find cycles

# Romper ciclo manualmente
canopy unlink "note-a" --from "note-b"
```

---

**Última actualización:** 2026-03-14
