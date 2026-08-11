# Convenciones del equipo

## Nomenclatura de títulos

Verbo en infinitivo + objeto específico + contexto entre paréntesis si aplica.

Ejemplos:
- `Diseñar el wireframe del menú principal (desktop y mobile)`
- `Implementar el CRUD de documentos (subir, reemplazar, eliminar, categorizar)`
- `Integrar servicio de texto a voz (text-to-speech) en español`

Verbos estándar del equipo (usar siempre el mismo verbo para el mismo tipo de trabajo):

| Verbo | Significa |
|---|---|
| Diseñar | Trabajo de UX/arquitectura antes de codear |
| Implementar | Escribir código funcional |
| Definir | Documentar una decisión o regla, sin necesariamente codear |
| Configurar | Ajustar herramientas/infraestructura ya existentes |
| Integrar | Conectar un servicio externo (API, modelo, etc.) |
| Construir | Levantar una vista/componente/flujo completo |
| Validar | Probar y confirmar que algo cumple un criterio |
| Documentar | Dejar constancia escrita para el equipo |

## Plantilla de descripción para Tasks

```markdown
**Historia relacionada:** US-XX — nombre de la historia

**Contexto:**
Por qué existe esta task dentro de la historia (2-3 líneas).

**Qué hay que hacer:**
Explicación de 2-4 líneas de la task.

**Definition of Done:**
- [ ] Criterio concreto y verificable 1
- [ ] Criterio concreto y verificable 2
- [ ] Criterio concreto y verificable 3

**Notas técnicas / dependencias:**
(opcional) Herramientas a usar, decisiones ya tomadas, tasks de las que depende.
```

> **Estado del Definition of Done:** las tasks actuales tienen el título y la descripción base ya cargados, pero el DoD se llena en la planeación de cada sprint (cuando se sabe con certeza qué se va a construir esa semana y con qué herramienta). No dejar tasks "in progress" sin DoD definido.

## Campos del Project

| Campo | Valores | Se llena cuándo |
|---|---|---|
| Type | Épica / Historia / Task | Al crear el issue |
| Priority | P0 / P1 / P2 | Al crear el issue (viene del backlog) |
| Story Points | Fibonacci (1,2,3,5,8,13) | Solo en Historias, al crear el issue |
| Sprint | Iteración correspondiente | En la planeación de sprint |
| Status | Según el flujo del board | Se actualiza durante el sprint |
