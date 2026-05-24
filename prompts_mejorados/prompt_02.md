# Prompt Mejorado 02 — Saga Orchestration y Consistencia Eventual en FTGO

## Objetivo

Diseñar workflows distribuidos resilientes para FTGO utilizando Saga Orchestration, comunicación asíncrona y compensating transactions.

---

# Prompt Inicial

```text
Diseña una saga para manejar pedidos y pagos en FTGO.
```

---

# Problemas Detectados en el Prompt Inicial

| Problema | Impacto |
|---|---|
| No define bounded contexts | Coordinación ambigua |
| No especifica eventos de dominio | Workflow incompleto |
| No menciona eventual consistency | Riesgo conceptual |
| No explica compensaciones | Manejo de fallos insuficiente |
| No define resiliencia | Baja tolerancia a fallos |
| No diferencia orchestration vs choreography | Falta de trade-offs |
| No incluye observabilidad | Difícil monitoreo distribuido |

---

# Prompt Refinado

```text
Diseña un workflow distribuido para FTGO (Food To Go) utilizando Saga Orchestration y Event-Driven Architecture.

La solución debe mantenerse alineada exclusivamente al dominio FTGO evitando agregar complejidad innecesaria fuera de:
- pedidos
- pagos
- restaurantes
- delivery
- notificaciones

La arquitectura debe incluir:

- Order Service
- Payment Service
- Restaurant Service
- Delivery Service
- Notification Service
- Saga Orchestrator
- Apache Kafka

Definir bounded contexts para:
- Ordering Context
- Payment Context
- Restaurant Context
- Delivery Context
- Notification Context

El workflow principal debe incluir:

OrderCreated
→ PaymentProcessed
→ RestaurantConfirmed
→ DeliveryAssigned
→ OrderCompleted

El workflow compensatorio debe incluir:

PaymentFailed
→ OrderCancelled
→ OrderCompensated

La solución debe:

- evitar 2PC
- utilizar eventual consistency
- implementar compensating transactions
- manejar retries automáticos
- utilizar idempotent event processing
- incorporar dead letter queues
- incluir timeout management
- implementar fault isolation

Explicar:

- cómo el Saga Orchestrator coordina el workflow
- cómo se detectan fallos parciales
- cómo se ejecutan compensaciones
- cómo se mantiene consistencia eventual
- cómo se implementa observabilidad distribuida

Incluir:
- distributed tracing
- centralized logging
- correlation IDs
- workflow monitoring

Comparar:
- Saga Orchestration vs Saga Choreography
- Saga Pattern vs 2PC

Justificar todas las decisiones utilizando patrones descritos en Microservices Patterns de Chris Richardson incluyendo:
- Saga Pattern
- Async Messaging
- Compensating Transactions
- Event-driven Collaboration
- Database per Service
```

---

# Mejoras Introducidas

| Mejora | Beneficio |
|---|---|
| Workflow distribuido explícito | Mayor claridad operacional |
| Eventos de dominio definidos | Mejor coordinación async |
| Compensaciones explícitas | Resiliencia distribuida |
| Inclusión de eventual consistency | Correcta alineación distribuida |
| Comparación orchestration vs choreography | Trade-offs arquitectónicos |
| Estrategias de resiliencia | Mejor tolerancia a fallos |
| Observabilidad distribuida | Mejor monitoreo operacional |
| Restricción FTGO explícita | Evita inventar dominio |

---

# Resultado Esperado

El prompt refinado debe producir:

- workflows distribuidos claros
- coordinación explícita mediante Saga Orchestrator
- eventos desacoplados mediante Kafka
- compensating transactions resilientes
- manejo de fallos parciales
- consistencia eventual
- trazabilidad distribuida
- observabilidad operacional
- trade-offs arquitectónicos correctamente justificados

---

# Relación con Artefactos del Proyecto

| Artefacto | Relación |
|---|---|
| PRD.md | Arquitectura objetivo |
| FSD.md | Workflows distribuidos |
| ADR-0002 | Saga Orchestration |
| c4_container.mmd | Kafka y Saga Orchestrator |

---

# Aprendizajes Obtenidos

El refinamiento iterativo del prompt permitió:

- mejorar claridad de workflows distribuidos
- incorporar consistencia eventual explícita
- definir compensating transactions
- justificar trade-offs arquitectónicos
- fortalecer resiliencia operacional
- mejorar observabilidad distribuida
- alinear la solución a patrones Richardson
- mantener coherencia con el dominio FTGO

---