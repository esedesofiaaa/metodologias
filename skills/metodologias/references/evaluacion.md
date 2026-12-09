# Modo 3 — Evaluación

Objetivo: decir si una spec, un cambio o una fase cumple lo acordado, con
evidencia que la persona pueda comprobar. Solo lectura: se pueden correr
pruebas y comandos que no modifican nada; no se edita, commitea ni despliega.

## Qué se evalúa

| Punto | Pregunta central |
|---|---|
| Spec antes de programar | ¿Se puede implementar y verificar sin adivinar? |
| Cambio terminado | ¿Hace lo que dice la spec, sin romper lo que había? |
| Cierre de fase | ¿Se cumplen todos los criterios de salida? |

## Pasos

1. **Fija el objeto.** Rango de commits, rama, archivos o spec exactos. Si la
   petición dice "revisa lo que hizo el otro chat", obtén el rango real con
   git; no evalúes un resumen.
2. **Fija la vara.** La spec, los criterios de aceptación o los criterios de
   salida de la fase. Si no existen, dilo: sin vara solo se puede dar una
   revisión general, no un veredicto.
3. **Recoge evidencia propia.** Diff, pruebas y chequeo de tipos corridos por
   ti, consultas de solo lectura. Lo que afirma el otro chat es una pista, no
   evidencia.
4. **Revisa por criterio**, uno por uno, y además:
   - pruebas existentes borradas, debilitadas u omitidas;
   - pruebas nuevas que no ejercen el código de producción;
   - cambios fuera del alcance de la spec;
   - datos personales, secretos o rutas de infraestructura nuevos en el repo;
   - migraciones sin prueba de reversa o sin respaldo previo;
   - documentación que ya no coincide.
5. **Emite el veredicto.**

## Checklist de una spec

- El problema está separado de la solución.
- Alcance con exclusiones explícitas.
- Términos del glosario usados con el mismo significado.
- Ejemplos con casos borde y datos ficticios.
- Criterios de aceptación verificables (cada uno dice cómo se comprueba).
- Decisiones abiertas marcadas como abiertas.
- Cabe en una página o está dividida.

## Formato del veredicto

```
**Veredicto:** Aprobado | Aprobado con observaciones | Bloqueado
**Objeto:** <commits / spec / fase>   **Vara:** <spec o criterios>
**Confianza:** Alta/Media/Baja

| Criterio | Resultado | Evidencia |
|---|---|---|
| CA-1 | Cumple / No cumple / No verificable | comando, salida o archivo:línea |

**Bloqueantes** (si hay): qué falla y por qué importa.
**Observaciones:** mejoras no bloqueantes.
**No revisado:** lo que quedó fuera y por qué.
```

"Bloqueado" se reserva para fallas que harían daño o invalidan el objetivo:
criterio incumplido, regresión, datos expuestos, riesgo de pérdida de datos.
Lo cosmético es observación.

## Independencia

- Si esta misma conversación escribió la spec o el plan, dilo en el veredicto:
  quien escribe el plan tiende a ver cumplido lo que esperaba ver.
- Para seguridad, datos sensibles o publicación, recomienda además una
  revisión independiente (otro agente con solo el código y la spec, o una
  auditoría de seguridad).
- El veredicto no autoriza commits, despliegues ni publicación. Decide la
  persona.
