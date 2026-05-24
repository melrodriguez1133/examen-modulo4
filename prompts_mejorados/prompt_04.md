# Prompt Mejorado 04 — Resiliencia y Observabilidad Distribuida en FTGO

## Objetivo

Diseñar estrategias de resiliencia y observabilidad para una arquitectura distribuida FTGO basada en microservicios, Kafka y Saga Orchestration.

---

# Prompt Inicial

```text
Agrega resiliencia y monitoreo a una arquitectura de microservicios.
```

---

# Problemas Detectados en el Prompt Inicial

| Problema | Impacto |
|---|---|
| No define dominio FTGO | Arquitectura ambigua |
| No especifica workflows distribuidos | Resiliencia incompleta |
| No define estrategias concretas | Solución superficial |
| No incluye observabilidad distribuida | Baja trazabilidad |
| No menciona Kafka | Async workflows ausentes |
| No considera compensaciones | Manejo de fallos insuficiente |
| No incluye idempotencia | Riesgo de inconsistencias |

---

# Prompt Refinado

```text
Diseña estrategias de resiliencia y observabilidad distribuida para FTGO (Food To Go) utilizando una arquitectura basada en microservicios desacoplados, Apache Kafka y Saga Orchestration.

La solución debe mantenerse estrictamente alineada al dominio FTGO incluyendo únicamente:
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

Definir estrategias de resiliencia para workflows distribuidos relacionados con:

OrderCreated
→ PaymentProcessed
→ RestaurantConfirmed
→ DeliveryAssigned
→ OrderCompleted

y workflows compensatorios:

PaymentFailed
→ OrderCancelled
→ OrderCompensated

La solución debe incluir:

- retries automáticos
- timeout management
- circuit breakers
- dead letter queues (DLQ)
- fault isolation
- idempotent event processing
- compensating transactions
- fallback workflows

Implementar observabilidad distribuida mediante:

- distributed tracing
- centralized logging
- correlation IDs
- metrics collection
- operational dashboards
- workflow monitoring

Explicar:
- cómo detectar fallos parciales
- cómo evitar fallos cascada
- cómo rastrear workflows distribuidos
- cómo manejar eventos duplicados
- cómo mantener eventual consistency

La solución debe alinearse a patrones descritos en Microservices Patterns de Chris Richardson incluyendo:
- Saga Pattern
- Async Messaging
- Event-driven Collaboration
- Compensating Transactions
- Database per Service

Evitar:
- shared database
- transacciones 2PC
- acoplamiento fuerte
- complejidad innecesaria fuera del dominio FTGO.
```

---

# Mejoras Introducidas

| Mejora | Beneficio |
|---|---|
| Estrategias resilientes explícitas | Mayor tolerancia a fallos |
| Observabilidad distribuida | Mejor monitoreo operacional |
| Manejo de eventos duplicados | Mayor consistencia |
| DLQ y retries | Recuperación automática |
| Correlation IDs | Mejor trazabilidad |
| Restricción FTGO | Evita sobreingeniería |
| Integración Kafka | Async workflows reales |

---

# Resultado Esperado

El prompt refinado debe producir:

- arquitectura resiliente
- workflows fault tolerant
- observabilidad distribuida completa
- retries controlados
- manejo de eventos duplicados
- trazabilidad operacional
- compensating transactions
- consistencia eventual
- monitoreo distribuido

---

# Relación con Artefactos del Proyecto

| Artefacto | Relación |
|---|---|
| PRD.md | NFRs resiliencia |
| FSD.md | Manejo de errores |
| ADR-0002 | Saga Orchestration |
| c4_container.mmd | Kafka y observabilidad |

---

# Aprendizajes Obtenidos

El refinamiento iterativo del prompt permitió:

- fortalecer resiliencia distribuida
- mejorar observabilidad operacional
- reducir riesgo de fallos cascada
- incorporar trazabilidad distribuida
- mejorar manejo de eventos async
- reforzar consistencia eventual
- mantener alineación estricta con FTGO

---