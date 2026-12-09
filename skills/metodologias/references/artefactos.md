# Modo 2 — Artefactos

Objetivo: redactar lo que la persona ya decidió (glosario, spec, ejemplos,
plan de pruebas, documentación) para que un agente lo implemente y otro lo
pueda evaluar.

## Antes de escribir

1. **Confirma que hay decisión.** Si el artefacto depende de una elección
   abierta (por ejemplo, entre tres modelos de datos), detente y plantea la
   elección; no la tomes.
2. **Haz grilling si faltan datos:** preguntas de una en una, empezando por la
   que más cambia el resultado. Para cuando las respuestas dejen de cambiar el
   artefacto.
3. **Ubicación: el vault.** Los artefactos van a
   `~/Documents/Vault/Proyectos/<Proyecto>/Specs/`:
   - `Glosario.md` — términos e invariantes.
   - `SPEC-NN <nombre>.md` — una por cambio o épica.
   - `Plan de pruebas.md` — si se pide aparte.

   Usa frontmatter `type: spec` (o `glossary`, `test-plan`), `project:` y
   `updated:`, y enlaza al proyecto con `[[<Proyecto>]]`. Para el README o la
   instalación de un proyecto que se publicará, pregunta si va al repo.
   Si el proyecto no tiene vault, pregunta dónde guardar.
4. **Muestra el borrador en el chat primero.** Escribe el archivo solo con el
   visto bueno; si después cambia algo, muestra la diferencia.
5. **Deja el rastro.** Recuerda que el Map y el State deben enlazar la nota
   nueva para que otros chats la encuentren; propónlo para el próximo handoff
   de `vault-project` en vez de editar esas notas.

## Plantillas

### Glosario e invariantes

```markdown
# Glosario — <proyecto o contexto>

| Término | Significa | No confundir con | Ejemplo |
|---|---|---|---|

## Invariantes
- INV-01: <regla que siempre debe cumplirse, verificable>
  - Se comprueba con: <prueba o consulta>
```

Una tabla por contexto si una palabra cambia de significado entre módulos.

### Spec de una página

```markdown
# <ID> — <nombre del cambio>

Estado: propuesta | aprobada | implementada | reemplazada
Nivel: spec-first | spec-anchored
Fecha y commit base:

## Problema
Qué duele hoy, en una o dos frases, sin solución.

## Objetivo
Qué será cierto cuando esté hecho.

## Alcance
- Incluye:
- No incluye:

## Reglas y términos
(referencias al glosario e invariantes que aplican)

## Ejemplos (dado / cuando / entonces)
- E1: Dado …, cuando …, entonces …
- Casos borde: …

## Criterios de aceptación
- [ ] CA-1 (verificable: comando, prueba o comprobación manual descrita)

## Decisiones
- <decisión> — por qué (o enlace al registro de decisiones)

## Preguntas abiertas
## Riesgos y datos sensibles
## Cómo se evalúa
(qué revisará el modo 3: pruebas, comandos, pantallas)
```

Regla de tamaño: si no cabe en una página, probablemente son dos specs.

La spec no lleva estado de tareas, bitácora de sesiones ni rutas de archivos a
modificar: eso cambia y la ensucia. Esos datos van al tablero.

### Ejemplos BDD

Uno por comportamiento, con datos ficticios y montos que permitan verificar a
mano. Incluye al menos un caso borde por regla (cero, negativo, límite,
redondeo, moneda distinta, fecha de corte, duplicado).

### Plan de pruebas

```markdown
| Regla o ejemplo | Tipo de prueba | Ejerce el código real | Archivo |
|---|---|---|---|
| E1 | unitaria / integración / e2e | sí / no (por qué) | |
```

La columna "ejerce el código real" evita el falso verde de probar una copia de
la lógica.

### Documentación de uso

README con: qué es, para quién, requisitos, instalación desde cero, primera
ejecución con datos de ejemplo, actualización y respaldo, licencia. Escríbelo
antes de construir el instalador: si cuesta explicarlo, cuesta usarlo.

## Instrucciones para otro chat o agente

Cuando el artefacto lo implementará otro chat, entrégale un mensaje corto que
apunte al archivo, no una copia del contenido:

- dónde está la spec y qué fase toca;
- qué no debe hacer (publicar, desplegar, reescribir historial, tocar datos
  reales) sin aprobación;
- qué evidencia debe devolver para la evaluación: commits, pruebas corridas
  con su salida y desviaciones de la spec.

Enviar el mensaje es actuar en nombre de la persona: pide permiso antes.
