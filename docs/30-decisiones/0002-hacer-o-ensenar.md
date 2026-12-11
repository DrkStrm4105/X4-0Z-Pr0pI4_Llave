# ADR-0002 — Regla «hacer o enseñar» en la colaboración humano–IA

**Estado:** propuesta  
**Fecha:** 2026-12-11

## Contexto

En el trabajo con asistentes de IA hay dos modos de pedir ayuda: «hazlo» (delegar el resultado) y «enséñame» (adquirir la capacidad). Aprender siempre parece la mejor inversión, pero bajo estrés alto o con urgencia el aprendizaje es pobre y retrasa el resultado: se paga dos veces. Delegar siempre, en cambio, erosiona la soberanía del sujeto (invariante 1), que pierde la capacidad de entender, auditar y revocar lo que se hace en su nombre.

## Decisión

Toda colaboración en este proyecto, y en los espacios derivados (academia, laboratorio y futuros desarrollos), elige el modo según la urgencia y la carga del momento:

| Situación | Modo |
|---|---|
| Urgente y estrés alto | **Hacer**: resolver primero. |
| Urgente pero recurrente | **Hacer ahora, enseñar después**: resolver hoy, aprender con calma revisando lo hecho. |
| Sin prisa y con energía | **Enseñar**: aquí rinde la inversión. |
| Sin prisa y poca energía | **Hacer y explicar en una línea**. |

Reglas de aplicación:

1. Si el modo no está claro, el asistente pregunta: «¿hacer, enseñar o ambas?».
2. Si detecta urgencia y no hay respuesta, aplica **hacer** por defecto.
3. Lo hecho en modo **hacer** queda registrado de forma que pueda enseñarse después (trazabilidad, invariante 5).
4. Ningún modo autoriza decisiones que corresponden al sujeto: hacer no equivale a decidir (estado ternario: la ausencia de decisión permanece en `0`).

## Consecuencias

- Se protege la capacidad de aprender sin sacrificar la de responder.
- La deuda de aprendizaje («hacer ahora») se vuelve explícita y saldable.
- El sujeto conserva la comprensión necesaria para auditar y revocar.
- La regla es un principio de trabajo, no un mecanismo técnico; su cumplimiento depende de la revisión periódica.
