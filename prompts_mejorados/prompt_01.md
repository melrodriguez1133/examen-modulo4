# Prompt Mejorado 01 — Arquitectura Distribuida FTGO

## Objetivo

Diseñar una arquitectura distribuida moderna para FTGO (Food To Go) alineada a patrones de microservicios, workflows distribuidos y comunicación orientada a eventos.

---

# Prompt Inicial

```text
Diseña una arquitectura para FTGO utilizando microservicios.
```

---

# Problemas Detectados en el Prompt Inicial

| Problema | Impacto |
|---|---|
| No define bounded contexts | Arquitectura ambigua |
| No especifica workflows distribuidos | Falta coordinación operacional |
| No menciona resiliencia | Riesgo de fallos distribuidos |
| No define comunicación async | Arquitectura incompleta |
| No especifica trazabilidad | Baja alineación arquitectónica |
| No incluye restricciones FTGO | Riesgo de inventar dominio |
| No menciona patrones Richardson | Baja fundamentación técnica |

---

# Prompt Refinado

```text
Diseña una arquitectura distribuida para FTGO (Food To Go) basada en microservicios desacoplados utilizando principios de Domain-Driven Design y Event-Driven Architecture.

La solución debe mantenerse estrictamente alineada al dominio FTGO evitando introducir funcionalidades ajenas al sistema original.

La arquitectura debe incluir:

- API Gateway
- Order Service
- Payment Service
- Restaurant Service
- Delivery Service
- Notification Service
- Saga Orchestrator
- Apache Kafka como event broker

La propuesta debe utilizar:

- Saga Orchestration
- Database per Service
- asynchronous messaging
- eventual consistency
- compensating transactions
- distributed observability
- fault isolation
- retries automáticos
- dead letter queues
- idempotent event processing

Definir bounded contexts para:
- Ordering
- Payment
- Restaurant
- Delivery
- Notification
- Identity

Incluir eventos de dominio:
- OrderCreated
- PaymentProcessed
- PaymentFailed
- RestaurantConfirmed
- DeliveryAssigned
- OrderCompleted
- OrderCompensated

Explicar:
- workflows distribuidos
- manejo de fallos parciales
- resiliencia operacional
- trade-offs arquitectónicos
- observabilidad distribuida

La solución debe alinearse explícitamente a patrones descritos en Microservices Patterns de Chris Richardson incluyendo:
- Saga Pattern
- API Gateway Pattern
- Database per Service
- Event-driven collaboration
- Strangler Fig Migration

Evitar:
- 2PC
- acoplamiento fuerte
- shared database
- arquitectura monolítica
- complejidad innecesaria fuera del dominio FTGO.
```

---

# Mejoras Introducidas

| Mejora | Beneficio |
|---|---|
| Inclusión de bounded contexts | Mejor separación de dominio |
| Definición de eventos | Arquitectura event-driven explícita |
| Inclusión de Saga | Coordinación distribuida resiliente |
| Estrategias de resiliencia | Mayor tolerancia a fallos |
| Observabilidad distribuida | Mejor monitoreo operacional |
| Restricción FTGO | Evita inventar dominio |
| Trazabilidad Richardson | Fundamentación arquitectónica |

---

# Resultado Esperado

El prompt refinado debe producir:

- arquitectura distribuida coherente
- bounded contexts desacoplados
- workflows distribuidos resilientes
- eventos de dominio claros
- coordinación mediante Saga Orchestration
- comunicación async mediante Kafka
- estrategias de resiliencia operacional
- observabilidad distribuida
- trazabilidad arquitectónica explícita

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

- reducir ambigüedad arquitectónica
- mejorar trazabilidad distribuida
- explicitar bounded contexts
- incorporar resiliencia operacional
- alinear la solución con FTGO
- fundamentar decisiones mediante patrones Richardson

---