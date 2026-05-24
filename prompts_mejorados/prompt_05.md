# Prompt Mejorado 05 — Migración Incremental FTGO usando Strangler Fig Pattern

## Objetivo

Diseñar una estrategia de migración incremental para FTGO utilizando Strangler Fig Pattern con el objetivo de evolucionar un monolito tradicional hacia una arquitectura distribuida basada en microservicios.

---

# Prompt Inicial

```text
Migra un monolito a microservicios.
```

---

# Problemas Detectados en el Prompt Inicial

| Problema | Impacto |
|---|---|
| No define dominio FTGO | Arquitectura genérica |
| No explica estrategia de migración | Riesgo operacional |
| No define bounded contexts | Descomposición ambigua |
| No menciona coexistencia híbrida | Migración incompleta |
| No define integración async | Baja escalabilidad |
| No incluye trade-offs | Decisiones sin justificación |
| No considera resiliencia | Riesgo de fallos distribuidos |

---

# Prompt Refinado

```text
Diseña una estrategia de migración incremental para FTGO (Food To Go) utilizando Strangler Fig Pattern.

La solución debe mantenerse estrictamente alineada al dominio FTGO incluyendo únicamente:
- pedidos
- pagos
- restaurantes
- delivery
- notificaciones

La arquitectura actual corresponde a un monolito tradicional altamente acoplado.

La estrategia de modernización debe evolucionar progresivamente hacia una arquitectura distribuida basada en:

- microservicios desacoplados
- bounded contexts
- Apache Kafka
- Saga Orchestration
- Event-Driven Architecture
- Database per Service

Definir bounded contexts para:
- Ordering Context
- Payment Context
- Restaurant Context
- Delivery Context
- Notification Context
- Identity Context

La migración debe:
- minimizar downtime
- reducir riesgo operacional
- permitir coexistencia híbrida temporal
- evitar Big Bang Migration
- soportar despliegues independientes
- desacoplar workflows progresivamente

Definir fases de migración para:
1. Order Service
2. Payment Service
3. Kafka Integration
4. Saga Orchestration
5. Delivery Service
6. Observabilidad distribuida

Explicar:
- cómo desacoplar el monolito progresivamente
- cómo integrar microservicios nuevos
- cómo manejar coexistencia híbrida
- cómo evitar fallos globales
- cómo migrar workflows distribuidos
- cómo mantener consistencia eventual

La solución debe incorporar:
- asynchronous messaging
- retries automáticos
- idempotent event processing
- distributed tracing
- centralized logging
- fault isolation
- dead letter queues

Comparar:
- Strangler Fig vs Big Bang Migration
- Monolito vs Microservicios

La propuesta debe alinearse a patrones descritos en Microservices Patterns de Chris Richardson incluyendo:
- Strangler Fig Pattern
- API Gateway Pattern
- Database per Service
- Saga Pattern
- Event-driven Collaboration

Evitar:
- shared database
- 2PC
- migraciones masivas
- acoplamiento fuerte
- complejidad innecesaria fuera del dominio FTGO.
```

---

# Mejoras Introducidas

| Mejora | Beneficio |
|---|---|
| Estrategia incremental explícita | Menor riesgo operacional |
| Inclusión bounded contexts | Mejor descomposición de dominio |
| Coexistencia híbrida | Migración controlada |
| Integración Kafka | Async workflows desacoplados |
| Saga Orchestration | Coordinación distribuida resiliente |
| Trade-offs arquitectónicos | Decisiones justificadas |
| Observabilidad distribuida | Mejor monitoreo operacional |
| Restricción FTGO | Evita sobreingeniería |

---

# Resultado Esperado

El prompt refinado debe producir:

- roadmap de migración incremental
- bounded contexts desacoplados
- estrategia Strangler Fig coherente
- integración progresiva de microservicios
- workflows distribuidos resilientes
- coexistencia híbrida controlada
- comunicación event-driven
- resiliencia distribuida
- observabilidad operacional
- trazabilidad arquitectónica alineada a Richardson

---

# Relación con Artefactos del Proyecto

| Artefacto | Relación |
|---|---|
| PRD.md | Arquitectura objetivo |
| FSD.md | Workflows distribuidos |
| ADR-0001 | Strangler Fig Migration |
| ADR-0002 | Saga Orchestration |
| c4_container.mmd | Microservicios y Kafka |

---

# Aprendizajes Obtenidos

El refinamiento iterativo del prompt permitió:

- mejorar estrategia de modernización
- reducir riesgo operacional
- fortalecer desacoplamiento progresivo
- incorporar migración híbrida controlada
- mejorar resiliencia distribuida
- integrar observabilidad operacional
- alinear decisiones a patrones Richardson
- mantener coherencia estricta con FTGO

---