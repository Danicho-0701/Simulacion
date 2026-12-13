![alt text](https://example.com)# PROYECTO 8 — Microservicio de pagos con circuit breaker
**Estudiante:** FERNANDEZ CHAVEZ DANIEL OMAR
**Materia:** Simulación (MOD600) — UBI La Paz

## Contexto
La empresa *PayBolivia* tiene un microservicio de pagos que se comunica con un proveedor externo de tarjetas de crédito. El proveedor tiene una disponibilidad del 97%, lo que significa que el 3% de las requests fallan.

## Problema
Se implementó un *circuit breaker* con umbral de 5 fallos consecutivos y timeout de 30 segundos. Sin embargo, el equipo de SRE sospecha que el umbral es demasiado bajo y causa aperturas innecesarias del circuito durante ráfagas normales de tráfico.

## Pregunta de decisión
¿Se debe aumentar el umbral del circuit breaker de 5 a 10 fallos consecutivos, o el timeout de 30 segundos es insuficiente y debe aumentarse a 60 segundos?

## Variables clave
| Variable | Distribución sugerida | Parámetro |
|----------|----------------------|-----------|
| Tiempo entre llegadas de transacciones | Exponencial | λ = 1.5 req/s |
| Tiempo de respuesta del proveedor (éxito) | Normal | μ = 350ms, σ = 80ms |
| Probabilidad de fallo del proveedor | Bernoulli | p = 0.03 |
| Umbral del circuit breaker | Determinístico | 5 (actual) vs 10 (propuesto) |
| Timeout del circuit breaker | Determinístico | 30s (actual) vs 60s (propuesto) |

## Métrica objetivo
- Tasa de circuitos abiertos innecesarios < 2%
- Tiempo de recuperación tras fallo real < 10s

## Entregable de decisión
Recomendar: (a) Mantener configuración actual, (b) Aumentar umbral a 10, (c) Aumentar timeout a 60s, o (d) Combinar ambas mejoras.