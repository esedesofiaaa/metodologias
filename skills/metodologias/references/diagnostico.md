# Modo 1 — Diagnóstico y plan

Objetivo: decir qué tiene el proyecto, qué le falta y qué metodología usar en
cada flujo de trabajo, explicando para qué sirve y por qué aquí. No se edita
nada.

## Pasos

1. **Reúne contexto** (ver "Contexto antes de opinar" en SKILL.md). Anota la
   fecha y el commit (`git rev-parse --short HEAD`) en que diagnosticas: el
   diagnóstico caduca.
2. **Identifica los flujos de trabajo próximos.** Salen de las preguntas
   abiertas, del backlog, de las decisiones recientes y de lo que la persona
   dijo que quiere hacer. Ejemplos de flujos: una función nueva, una
   migración de datos, publicar como open source, despliegue, integración
   externa, corrección de errores, rediseño visual.
3. **Revisa la práctica metodológica que ya existe**, aunque no tenga nombre:

   | Metodología | Señales de que ya existe | Huecos típicos |
   |---|---|---|
   | DDD | Términos definidos en decisiones, nombres consistentes en código y base de datos | Glosario disperso, sinónimos, reglas implícitas |
   | SDD | Historias con criterios de aceptación, decisiones registradas | Spec mezclada con estado, archivos y bitácora |
   | BDD | Criterios con casos concretos | Criterios vagos o sin casos borde |
   | TDD | Pruebas que pasan | Pruebas que no ejercen el código de producción; sin CI |
   | Documentation-Driven | README, docs | Docs desactualizados respecto a la infraestructura actual |
   | Harness | AGENTS.md, CLAUDE.md, hooks, linters | Sensores ausentes en las zonas de riesgo |

4. **Busca riesgos que bloquean el plan**, aunque no sean "metodología":
   respaldos, datos personales en el repo o en su historial, secretos,
   cambios sin commit de otra sesión, documentación que contradice la
   realidad. Van primero en el plan.
5. **Asigna metodología por flujo** con el criterio de proporcionalidad de
   `metodologias.md`. Para cada una explica: qué es, para qué sirve en general
   y qué problema concreto del diagnóstico resuelve aquí.
6. **Ordena en fases con criterios de salida verificables.** Una fase termina
   cuando algo comprobable es cierto ("las pruebas corren contra la base real
   en CI"), no cuando "se trabajó en ello".
7. **Lista las decisiones que son de la persona** (alcance, licencia, modelo de
   datos entre opciones, herramientas) sin decidirlas.

## Formato de salida (en el chat)

```
**Conclusión** — una o dos frases: qué metodología encaja y cuál es el mayor
riesgo antes de empezar. Confianza: Alta/Media/Baja.

## Lo que ya tienes
(práctica existente por metodología, con evidencia: archivo, comando o nota)

## Huecos y riesgos
(primero lo que bloquea; cada uno con evidencia y si fue verificado o inferido)

## Metodología por flujo
| Flujo | Qué usar | Por qué aquí |

## Explicación breve
(solo de las metodologías que la persona no conoce o pidió: qué es, para qué
sirve en general, por qué aquí)

## Fases propuestas
| Fase | Se aprueba cuando |

## Decisiones tuyas
(lista corta)

**Límites del diagnóstico:** qué no se pudo revisar.
```

Ajusta la longitud a la pregunta. Un diagnóstico de un proyecto grande puede
ser extenso; uno de una función, cinco líneas.

## Qué no hacer

- No escribir specs, glosarios ni tareas en archivos: eso es el modo 2 y
  requiere que la persona elija.
- No recomendar todas las metodologías para todo.
- No reabrir decisiones registradas salvo que la evidencia las contradiga; en
  ese caso, señala la contradicción y deja la decisión a la persona.
- No repetir datos personales o financieros en el diagnóstico más allá de lo
  necesario; describe ubicaciones ("el seed de cuentas contiene montos
  reales"), no los valores.
