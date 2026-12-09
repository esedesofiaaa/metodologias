# Catálogo de metodologías

Cada entrada: qué es, para qué sirve, señales de que conviene, señales de que
sobra, cómo se usa con agentes y cómo se combina. Usa esto para decidir, no
para copiarlo entero en la respuesta.

## Índice

1. Cómo se combinan (ciclo de vida)
2. Domain-Driven Design (DDD)
3. Spec-Driven Development (SDD)
4. Behavior-Driven Development (BDD)
5. Test-Driven Development (TDD)
6. Documentation-Driven Development
7. Harness engineering
8. Prácticas complementarias
9. Riesgos y antipatrones

---

## 1. Cómo se combinan

No son cinco etapas rígidas. En una función que lo merece, el recorrido típico
es:

| Fase | Metodología | Pregunta | Resultado |
|---|---|---|---|
| Entender el negocio | DDD | ¿Qué significan las cosas aquí? | Glosario, contextos, invariantes |
| Definir el cambio | SDD | ¿Qué vamos a construir y con qué límites? | Spec |
| Acordar casos | BDD | ¿Qué debe pasar en cada caso? | Ejemplos dado/cuando/entonces |
| Construir | TDD | ¿Funciona cada pieza? | Pruebas y código |
| Publicar y mantener | Documentation-Driven | ¿Cómo lo entiende quien lo usa? | README, guías, API |
| Todo el tiempo | Harness engineering | ¿Qué guía al agente y qué lo corrige? | Instrucciones, pruebas, linters, CI, revisión |

Se vuelve atrás cuando un ejemplo revela una regla mal entendida.

**Proporción por tamaño del cambio:**

| Cambio | Proceso razonable |
|---|---|
| Ajuste visual o texto | Criterio de aceptación breve y verificación visual |
| Error | Prueba que reproduce el error, arreglo, prueba en verde |
| Función mediana | Preguntas previas (grilling) + spec de una página + TDD |
| Regla de negocio delicada (dinero, permisos, datos) | DDD + spec persistente + ejemplos BDD + TDD + revisión independiente |
| Módulo o versión nueva | Diagnóstico completo, glosario, specs por épica, fases con criterios de salida |

---

## 2. Domain-Driven Design (DDD)

**Qué es.** Organizar el software alrededor de cómo funciona el negocio. Como
acordar un diccionario entre quien conoce el negocio y quien programa. Nombre
del libro de Eric Evans (2003).

- **Lenguaje ubicuo:** las mismas palabras en conversaciones, documentos y
  código.
- **Contexto delimitado (bounded context):** la zona donde cada palabra tiene un
  solo significado. "Cliente" puede significar cosas distintas en ventas y en
  soporte.
- **Estratégico:** lenguaje, contextos y relaciones entre ellos.
- **Táctico:** entidades, objetos de valor, agregados, eventos de dominio.

**Para qué sirve en general.** Dominios con reglas complejas: bancos,
seguros, logística, salud, contabilidad, reservas.

**Conviene si:** la misma palabra se usa con sentidos distintos; hay reglas
que nadie ha escrito pero todos asumen; el agente "inventa" significados; hay
varias áreas (cobros, inventario, usuarios) que se mezclan.

**Sobra si:** landing page, CRUD sin reglas, prototipo exploratorio. Ahí basta
un glosario corto o nada.

**Con agentes.** Un agente ante una palabra ambigua elige un significado y no
avisa. Escribe en el `CLAUDE.md`/`AGENTS.md` del proyecto (o del módulo) los
términos acordados, sus definiciones y los sinónimos prohibidos. Una
definición por contexto.

**Límite conocido.** La IA ayuda bien a proponer lenguaje, eventos y
contextos; en agregados y arquitectura técnica tiende a acumular errores. Úsala
como contraparte para discutir el modelo; las decisiones son humanas.

**Recomendación por defecto:** empezar por DDD estratégico (glosario +
invariantes + contextos), no por el táctico.

**Invariante:** regla que siempre debe cumplirse, expresada de forma
verificable. Ejemplo genérico: "un reembolso no cuenta como ingreso". Las
invariantes son el puente natural hacia pruebas.

---

## 3. Spec-Driven Development (SDD)

**Qué es.** Escribir una especificación y usarla para guiar al agente. Como
dar planos a una constructora en vez de decir "hazme una casa bonita". Ciclo
típico: intención → spec → diseño → tareas → implementación → verificación.

**Tres niveles** (taxonomía de Birgitta Böckeler, Thoughtworks, 2025):

| Nivel | Qué pasa con la spec | Cuándo |
|---|---|---|
| Spec-first | Guía la tarea y puede descartarse | Para empezar y para cambios puntuales |
| Spec-anchored | Se conserva y evoluciona con la función | Reglas que durarán (dinero, permisos, integraciones) |
| Spec-as-source | Solo se edita la spec; el código se regenera | Experimental; no recomendado aún |

**Para qué sirve.** Funciones nuevas, trabajo en equipo, delegar a agentes,
trazabilidad de decisiones.

**Conviene si:** el agente se desvía del objetivo; hay decisiones tomadas que
se pierden entre chats; varias personas o agentes trabajan en paralelo; se
prepara una versión nueva.

**Sobra si:** errores pequeños, ajustes visuales, exploración donde aún no se
sabe qué se quiere.

**Herramientas.** Spec Kit (GitHub), Kiro (AWS), Tessl, OpenSpec. OpenSpec es
la más liviana para proyectos existentes (propuesta, specs, diseño y tareas por
cambio). Recomienda primero una plantilla propia de una página; una
herramienta solo si el volumen lo justifica.

**Riesgos documentados.** Exceso de Markdown difícil de revisar; sobrecosto en
tareas pequeñas; specs que mezclan intención con detalles de implementación y
envejecen; agentes que igual ignoran partes de la spec. Una spec no sustituye
pruebas ni revisión.

---

## 4. Behavior-Driven Development (BDD)

**Qué es.** Desarrollar a partir de ejemplos del comportamiento esperado,
acordados entre negocio, desarrollo y pruebas. Dan North lo presentó en 2006
como evolución de TDD, y cita el lenguaje ubicuo de DDD.

> **Dado** un saldo de 100.000, **cuando** se abona 40.000, **entonces** el
> saldo queda en 60.000.

Según Cucumber, tres prácticas: **descubrir** ejemplos conversando,
**formularlos** en un formato legible y **automatizarlos** como pruebas.

**Para qué sirve.** Reglas que varias personas deben entender igual: pagos,
reservas, permisos, devoluciones, cálculos.

**Conviene si:** hay discusiones de "yo entendí otra cosa"; los criterios de
aceptación son vagos ("debe funcionar bien"); hay casos borde (centavos,
monedas, fechas de corte).

**Sobra si:** la regla es trivial o puramente visual.

**Con agentes.** Los ejemplos son criterios de aceptación ideales: el agente
los convierte en pruebas y la revisión los usa como lista de verificación. No
hace falta Cucumber; la conversación y los ejemplos son lo valioso.

---

## 5. Test-Driven Development (TDD)

**Qué es.** Prueba que falla (rojo) → código mínimo que la pasa (verde) →
mejorar el diseño (refactor).

**Para qué sirve.** Lógica con reglas, cálculos, validaciones, regresiones.

**Con agentes.** Kent Beck lo llama una "superpotencia" con agentes porque
estos introducen regresiones; Simon Willison lo recomienda como patrón ("use
red/green TDD"). Riesgo conocido: el agente borra o debilita pruebas para que
pasen. En revisión, mira si se tocaron pruebas existentes.

**Señal de alerta clave: pruebas que no cubren el código real.** Es común que
existan funciones "puras" probadas mientras la app calcula con otra
implementación (por ejemplo, SQL o un servicio). Verifica que la prueba ejerza
el camino que usa producción; si no, recomienda pruebas de integración contra
la base real o unificar la lógica.

**Mutation testing.** Introduce errores pequeños para comprobar que las
pruebas los detectan. Útil en lógica crítica y como control de pruebas
generadas por IA.

---

## 6. Documentation-Driven Development

**Qué es.** Escribir la documentación de uso antes de construir, como si ya
existiera. Como redactar el menú antes de abrir el restaurante. Variante
cercana: Readme Driven Development (Tom Preston-Werner, 2010), que advierte
contra la especificación excesiva.

**Para qué sirve.** APIs, librerías, SDK, CLIs, proyectos open source,
instalación por terceros.

**Conviene si:** alguien de fuera va a instalar o usar el proyecto; hay una API
pública; el README está desactualizado.

**Sobra si:** herramienta interna de una persona sin intención de compartirla
(basta un README mínimo).

**Relacionado:** Docs as Code (Write the Docs): documentación versionada,
revisada y probada como código.

---

## 7. Harness engineering

**Qué es.** Todo lo que rodea al agente para que acierte y se corrija (Birgitta
Böckeler, 2026):

- **Guías (antes de actuar):** `CLAUDE.md`/`AGENTS.md`, skills, convenciones,
  plantillas.
- **Sensores (después de actuar):** pruebas, tipos, linters, CI, revisión por
  otro agente o persona.
- Computacionales (deterministas, rápidos) o inferenciales (revisión por IA,
  más lentos y no deterministas).

**Conviene siempre** que se trabaje con agentes. La pregunta de diagnóstico es:
¿qué guías y qué sensores faltan para el próximo trabajo?

**Prácticas asociadas (Thoughtworks Radar, nov. 2026):** sandboxing de agentes
y divulgación progresiva de contexto (Adopt); grilling, feedback flywheel,
subagentes para manejar contexto (Trial). En Caution: instrucciones infladas,
documentación masiva generada por IA, supervisión humana de trámite, medir
productividad por código generado.

---

## 8. Prácticas complementarias

| Práctica | Quién la impulsa | Idea | Cuándo |
|---|---|---|---|
| Grilling | Matt Pocock; Thoughtworks (Trial) | El agente entrevista a la persona antes de actuar, una pregunta a la vez | Antes de cualquier spec |
| Feedback flywheel | Thoughtworks (Trial) | Al cerrar, decidir qué regla agregar o borrar de las guías | Al final de cada bloque |
| Compound engineering | Every | Planear → trabajar → revisar → capitalizar lo aprendido | Mucho volumen de trabajo |
| Superpowers | Jesse Vincent | Skills con brainstorming, plan, subagentes, TDD y revisión | Si se quiere un framework completo |
| AI-DLC | AWS (Raja SP, 2025) | Inicio, construcción y operación con ciclos cortos ("bolts") | Equipos |
| Ralph / loop engineering | Geoffrey Huntley | El agente en bucle, una tarea por vuelta | Solo con sandbox y buenas pruebas |
| Evals con análisis de errores | Hamel Husain y Shreya Shankar | Evaluar fallos observados, no imaginados | Si el producto contiene IA |
| Modelado de amenazas | Thoughtworks (Adopt) | Pensar qué puede salir mal antes de exponer algo | Auth, datos, APIs públicas |

---

## 9. Riesgos y antipatrones

- **Cascada en Markdown:** specs enormes antes de validar nada. Mitiga con
  specs de una página y ciclos cortos.
- **Spec drift:** el código cambia y la spec no. Mitiga con specs ancladas a
  pruebas y revisión que compare ambas.
- **Rendición cognitiva:** adoptar frameworks pesados sin entender qué hacen.
- **Validación de trámite:** aprobar porque "el agente dice que pasó". Exige
  evidencia: comandos corridos, salida, commits.
- **Una sola fuente para todo:** mezclar estado, decisiones y requisitos en el
  mismo archivo (ver la separación en SKILL.md).
- **Datos reales en artefactos:** specs, ejemplos o seeds con datos personales
  que terminan en un repo público.
