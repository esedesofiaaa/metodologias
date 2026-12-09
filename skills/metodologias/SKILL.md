---
name: metodologias
description: >
  Aplica metodologías de desarrollo apalancado por IA (Domain-Driven Design,
  Spec-Driven Development, BDD, TDD, Documentation-Driven Development, harness
  engineering y prácticas afines) a un proyecto real, según el momento en que
  esté: diagnosticar y planear qué metodología usar en cada flujo (explicando
  para qué sirve y por qué aquí), redactar artefactos (glosario, specs,
  ejemplos dado/cuando/entonces, plan de pruebas) o evaluar una spec, un
  cambio o una fase contra sus criterios con un veredicto y evidencia.
  Úsala siempre que se hable de specs, épicas, criterios de aceptación,
  lenguaje del dominio, glosario, qué metodología seguir, cómo organizar el
  trabajo con agentes, preparar una V2 o una iteración, revisar o aprobar lo
  que hizo otro chat o agente, o "evalúa este cambio", aunque no se nombre
  ninguna metodología. Trigger con: "/metodologias", "diagnostica la
  metodología", "escribe la spec", "evalúa la fase".
user-invocable: true
---

# Metodologías de desarrollo con IA

Esta skill convierte metodologías conocidas en decisiones concretas para **un
proyecto concreto**. No es un curso: cada recomendación debe salir de lo que
el proyecto tiene, le falta y está por construir.

La idea de fondo: un agente produce código plausible muy rápido, así que el
cuello de botella pasa a ser **acordar qué se quiere** (lenguaje, alcance,
ejemplos) y **verificar lo que salió** (pruebas, revisión, evidencia). Cada
metodología ataca una parte de eso; ninguna sirve para todo.

## Tres modos, uno por invocación

El modo depende del momento del proyecto, no de hacerlo todo a la vez. Haz
solo un modo por invocación: mezclarlos lleva a escribir specs antes de que la
persona decida y a evaluar el propio trabajo como si fuera ajeno.

| Momento del proyecto | Modo | Resultado |
|---|---|---|
| Hay algo hecho o una idea, y la pregunta es "¿cómo seguimos?" | **1. Diagnóstico y plan** | Qué hay, qué falta, qué metodología usar en cada flujo y por qué |
| Ya se decidió qué hacer y falta escribirlo | **2. Artefactos** | Glosario, spec, ejemplos, plan de pruebas o docs, aprobados antes de escribirse |
| Otro chat, agente o persona terminó algo | **3. Evaluación** | Veredicto con evidencia contra criterios acordados |

Si el pedido no deja claro el modo, deduce el momento con lo que encuentres
(¿hay specs?, ¿hay commits nuevos que revisar?) y dilo en una línea antes de
seguir. Pregunta solo si dos modos son igual de plausibles.

Lee la guía del modo elegido antes de actuar:

- Modo 1 → `references/diagnostico.md`
- Modo 2 → `references/artefactos.md`
- Modo 3 → `references/evaluacion.md`
- Cualquier modo, cuando necesites el detalle de una metodología (cuándo
  conviene, cuándo sobra, cómo se combina) → `references/metodologias.md`
- Si preguntan por cursos, certificaciones, autores o tendencias →
  `references/fuentes.md` (tiene fecha: avisa si ya pasó tiempo)

## Contexto antes de opinar

Antes de recomendar nada, mira el proyecto real. Lo que dice la documentación
puede estar viejo; lo que dice el código y las pruebas, no.

1. **Memoria del proyecto, si existe.** Un vault con notas Brief, State y
   Decisions (protocolo `vault-project`) contiene decisiones ya tomadas y
   preguntas abiertas: respétalas y no las reabras sin motivo. Si el Context
   Pack dice `DESYNCED`, menciónalo.
2. **Tablero, si existe.** `tasks.json`, `.harness/` u otro board: estado,
   criterios de aceptación y qué está bloqueado.
3. **Repositorio.** Estructura, `git status`, últimos commits, README,
   AGENTS.md o CLAUDE.md, CI, licencia.
4. **Verificación real.** Corre las pruebas y el chequeo de tipos si es barato
   y no modifica nada. Comprueba qué cubren: una prueba en verde de una función
   que la app no usa no protege nada.

Ninguno de los cuatro es obligatorio: un proyecto sin vault ni board sigue
siendo diagnosticable con el repo.

## Reglas que aplican en los tres modos

- **Solo lectura salvo aprobación.** Los modos 1 y 3 no editan código, notas
  ni tableros. El modo 2 escribe archivos únicamente después de que la persona
  apruebe el contenido y la ubicación. La razón: la persona usa esta skill
  para pensar y para auditar; si la skill además cambia cosas, deja de poder
  confiar en el diagnóstico.
- **Nada de documentos sin pedirlo.** Por defecto, el diagnóstico y la
  evaluación van en el chat. Antes de crear un archivo nuevo, di cuál sería,
  dónde y para qué, y espera el sí.
- **Documentación en el vault, código en el repo.** Todo lo que escribe esta
  skill (glosario, specs, ejemplos, plan de pruebas) va a
  `Proyectos/<Proyecto>/Specs/` en el vault, junto al resto del contexto del
  proyecto. Así la documentación queda separada del código y enlazada con
  Brief, State y Decisions. La única excepción a consultar con la persona es
  la documentación para usuarios externos (README, instalación) de un proyecto
  que se publicará, porque quien lo descargue no tendrá el vault.
- **Privacidad antes que comodidad.** Specs, glosarios y ejemplos se escriben
  con datos ficticios aunque vivan en el vault: así se pueden reutilizar o
  publicar sin limpiar. Nada de datos personales, credenciales ni detalles de
  infraestructura en el repo.
- **Calibración (protocolo Syphancy v1.5).** Usa los niveles Alta / Media /
  Baja / Sin base suficiente que define la skill `syphancy` (su versión ligera
  vive en el `CLAUDE.md` global). No hace falta invocar esa skill: basta
  aplicar los niveles. Lo propio de esta skill es distinguir siempre lo
  verificado (lo corriste o lo leíste en el código) de lo inferido y de lo que
  dice una nota.
- **Proporcionalidad.** Recomienda la menor cantidad de proceso que resuelva el
  problema. Un ajuste visual no necesita DDD; una regla contable sí necesita
  ejemplos y pruebas. Si la persona pregunta si debe usar las cinco
  metodologías, la respuesta casi siempre es: en distintas fases sí, en cada
  tarea no.
- **Explicar con propósito.** Cuando nombres una metodología por primera vez en
  un diagnóstico, explícala en tres partes cortas: qué es (con una analogía o
  ejemplo), para qué sirve en general (casos fuera de este proyecto) y por qué
  se recomienda aquí (qué problema concreto del diagnóstico resuelve). Sin
  código ni instalación, salvo que lo pidan.

## Separación de responsabilidades

Un error común es meter todo en un solo lugar. Recomienda esta separación y
adáptala a lo que el proyecto ya usa:

| Qué | Dónde | Por qué |
|---|---|---|
| Qué debe pasar (alcance, reglas, ejemplos) | Spec en `Specs/` del vault | Es lo que el agente implementa y lo que se evalúa |
| En qué estado va cada tarea | Tablero (`tasks.json`, `.harness/`) | Cambia todos los días; no debe ensuciar la spec |
| Por qué se decidió | Decisions del vault | Persiste entre chats |
| Cómo se instala y se usa | README del repo (si se publica) | Es para quien llega de fuera |

Si el proyecto no tiene vault, pregunta dónde guardar antes de proponer el
repo.

## Cerrar

Termina cada modo con lo que sigue y quién lo decide. El Context Pack del
vault no carga las notas de `Specs/`: para que otro chat las encuentre, el Map
y el Open Work del State deben enlazarlas. Esos enlaces, las decisiones y el
estado se registran con el handoff de `vault-project` (con su aprobación), no
editando Brief, Map, State ni Decisions a mano.
