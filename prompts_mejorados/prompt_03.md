# Prompt Mejorado 03 — Diagramas C4 y Bounded Contexts para FTGO

## Objetivo

Diseñar diagramas arquitectónicos C4 para FTGO representando bounded contexts, microservicios, comunicación asíncrona y workflows distribuidos alineados a una arquitectura event-driven.

---

# Prompt Inicial

```text
Genera diagramas C4 para una arquitectura de microservicios FTGO.
```

---

# Problemas Detectados en el Prompt Inicial

| Problema | Impacto |
|---|---|
| No define nivel C4 requerido | Diagramas ambiguos |
| No especifica bounded contexts | Arquitectura incompleta |
| No menciona Kafka | Falta async messaging |
| No define eventos | Workflows invisibles |
| No especifica Saga Orchestrator | Coordinación distribuida ausente |
| No menciona Database per Service | Persistencia incorrecta |
| No incluye observabilidad | Baja madurez operacional |
| No restringe dominio FTGO | Riesgo de sobreingeniería |

---

# Prompt Refinado

```text
Diseña diagramas C4 Context y C4 Container para FTGO (Food To Go) utilizando Mermaid.

La arquitectura debe mantenerse alineada exclusivamente al dominio FTGO evitando introducir funcionalidades ajenas al sistema original.

El diagrama C4 Context debe incluir:

Actores:
- Customer
- Restaurant Manager
- Delivery Driver
- Administrator

Sistema principal:
- FTGO Distributed Platform

Sistemas externos:
- External Payment Gateway
- Notification Provider

El diagrama C4 Container debe incluir:

- API Gateway
- Order Service
- Payment Service
- Restaurant Service
- Delivery Service
- Notification Service
- Saga Orchestrator
- Apache Kafka Event Broker

Definir bounded contexts:
- Ordering Context
- Payment Context
- Restaurant Context
- Delivery Context
- Notification Context
- Identity Context

El diagrama debe representar:

- comunicación REST síncrona
- comunicación asíncrona basada en eventos
- Database per Service
- workflows distribuidos
- Saga Orchestration
- compensating transactions
- observabilidad distribuida

Incluir eventos:
- OrderCreated
- PaymentProcessed
- PaymentFailed
- RestaurantConfirmed
- DeliveryAssigned
- OrderCompleted
- OrderCompensated

Mostrar explícitamente:
- Kafka como broker de eventos
- relaciones productor/consumidor
- persistencia desacoplada
- observability services
- correlation tracing

La arquitectura debe alinearse a patrones de Microservices Patterns de Chris Richardson incluyendo:
- API Gateway Pattern
- Saga Pattern
- Database per Service
- Event-driven Collaboration
- Strangler Fig Migration

Evitar:
- shared database
- 2PC
- monolitos distribuidos
- acoplamiento fuerte
- complejidad innecesaria fuera del dominio FTGO.
```

---

# Mejoras Introducidas

| Mejora | Beneficio |
|---|---|
| Separación Context vs Container | Claridad arquitectónica |
| Inclusión bounded contexts | Mejor modelado DDD |
| Eventos explícitos | Arquitectura event-driven clara |
| Inclusión Kafka | Comunicación async real |
| Database per Service | Bajo acoplamiento |
| Saga Orchestrator | Coordinación distribuida visible |
| Observabilidad distribuida | Madurez operacional |
| Restricción FTGO | Evita sobreingeniería |

---

# Resultado Esperado

El prompt refinado debe producir:

- diagramas C4 coherentes
- bounded contexts desacoplados
- workflows distribuidos visibles
- comunicación async mediante Kafka
- Saga Orchestrator explícito
- Database per Service
- integración REST + eventos
- observabilidad distribuida
- trazabilidad arquitectónica consistente

---

# Relación con Artefactos del Proyecto

| Artefacto | Relación |
|---|---|
| PRD.md | Arquitectura objetivo |
| FSD.md | Workflows distribuidos |
| ADR-0001 | Strangler Fig Migration |
| ADR-0002 | Saga Orchestration |
| c4_context.mmd | Context Diagram |
| c4_container.mmd | Container Diagram |

---

# Aprendizajes Obtenidos

El refinamiento iterativo del prompt permitió:

- mejorar claridad arquitectónica
- representar bounded contexts explícitamente
- incorporar workflows distribuidos visibles
- reflejar comunicación event-driven real
- fortalecer trazabilidad distribuida
- mejorar observabilidad arquitectónica
- alinear diagramas con Richardson
- mantener coherencia estricta con FTGO

---