# Functional Specification Document (FSD)

| Campo | Valor |
|---|---|
| Producto | FTGO Modernization |
| Documento | Functional Specification Document |
| Versión | v1.0 |
| Fecha | 23/05/2026 |
| Autor | Abad Melani Rodriguez Gonzales  |
| Estado | Final |

---

# 1. Introducción

El presente documento describe la especificación funcional de la modernización arquitectónica de FTGO (Food To Go), una plataforma de pedidos de comida basada originalmente en una arquitectura monolítica.

La solución propuesta adopta una arquitectura distribuida basada en microservicios, workflows orientados a eventos y coordinación distribuida mediante Saga Orchestration.

El objetivo principal es definir el comportamiento funcional del sistema, sus workflows distribuidos, bounded contexts, eventos de dominio y estrategias de resiliencia alineadas a patrones modernos de arquitectura distribuida.

---

# 2. Arquitectura Funcional

La solución utiliza una arquitectura basada en microservicios desacoplados organizados mediante bounded contexts.

La comunicación síncrona será realizada mediante APIs REST expuestas a través de un API Gateway centralizado, mientras que la comunicación asíncrona será implementada utilizando Apache Kafka como broker de eventos.

La coordinación distribuida será gestionada mediante Saga Orchestration evitando transacciones ACID distribuidas.

## Componentes Principales

- API Gateway
- Order Service
- Payment Service
- Restaurant Service
- Delivery Service
- Notification Service
- Saga Orchestrator
- Kafka Event Broker

## Principios Arquitectónicos

- loose coupling
- asynchronous messaging
- eventual consistency
- fault isolation
- independent deployability
- resilience
- observability

---

# 3. Bounded Contexts

| Bounded Context | Responsabilidad |
|---|---|
| Ordering Context | Gestión del ciclo de vida de pedidos |
| Payment Context | Procesamiento y validación de pagos |
| Restaurant Context | Gestión de restaurantes y menús |
| Delivery Context | Coordinación logística de entregas |
| Notification Context | Envío de notificaciones |
| Identity Context | Autenticación y autorización |

---

# 4. Casos de Uso

---

## UC-01 — Crear Pedido

### Objetivo

Permitir que un cliente cree una orden distribuida dentro del sistema FTGO.

### Bounded Context

Ordering Context

### Servicios Involucrados

- API Gateway
- Order Service
- Payment Service
- Kafka
- Saga Orchestrator

### Flujo Principal

1. El cliente envía la solicitud de creación de pedido.
2. API Gateway valida autenticación.
3. Order Service valida disponibilidad básica.
4. Order Service crea orden en estado PENDING.
5. Order Service publica evento OrderCreated.
6. Saga Orchestrator inicia workflow distribuido.
7. Payment Service consume el evento.

### Eventos Asociados

- OrderCreated
- PaymentProcessed
- PaymentFailed

### Reglas de Negocio

- No se permiten pedidos vacíos.
- El restaurante debe encontrarse activo.
- El cliente debe estar autenticado.

### Manejo de Errores

- Timeout en Payment Service.
- Reintentos automáticos.
- Publicación de PaymentFailed.
- Compensating transaction.

### Observabilidad

- Correlation IDs.
- Distributed tracing.
- Centralized logging.

---

## UC-02 — Procesar Pago

### Objetivo

Procesar pagos distribuidos asociados a órdenes activas.

### Bounded Context

Payment Context

### Servicios Involucrados

- Payment Service
- External Payment Gateway
- Kafka
- Saga Orchestrator

### Flujo Principal

1. Payment Service consume OrderCreated.
2. El sistema valida información financiera.
3. Se ejecuta procesamiento contra gateway externo.
4. El sistema registra resultado.
5. Se publica PaymentProcessed o PaymentFailed.

### Eventos Asociados

- PaymentProcessed
- PaymentFailed
- PaymentRetried

### Reglas de Negocio

- El pago debe ser idempotente.
- Solo órdenes PENDING pueden procesarse.
- El máximo de retries será configurable.

### Manejo de Errores

- Retry automático.
- Circuit breaker.
- DLQ para eventos inválidos.
- Timeout management.

### Observabilidad

- Logs distribuidos.
- Métricas operacionales.
- Trazabilidad transaccional.

---

## UC-03 — Confirmar Restaurante

### Objetivo

Permitir que restaurantes confirmen órdenes para iniciar preparación.

### Bounded Context

Restaurant Context

### Servicios Involucrados

- Restaurant Service
- Kafka
- Saga Orchestrator

### Flujo Principal

1. Restaurant Service consume PaymentProcessed.
2. El restaurante valida disponibilidad.
3. El sistema confirma preparación.
4. Se publica RestaurantConfirmed.

### Eventos Asociados

- RestaurantConfirmed
- RestaurantRejected

### Reglas de Negocio

- El restaurante debe estar habilitado.
- El menú debe contener productos disponibles.
- El pedido debe encontrarse pagado.

### Manejo de Errores

- Timeout operacional.
- Rechazo operacional.
- Compensating transaction.

### Observabilidad

- Distributed tracing.
- Event monitoring.
- Correlation tracking.

---

## UC-04 — Asignar Delivery

### Objetivo

Asignar repartidores disponibles a órdenes confirmadas.

### Bounded Context

Delivery Context

### Servicios Involucrados

- Delivery Service
- Kafka
- Notification Service

### Flujo Principal

1. Delivery Service consume RestaurantConfirmed.
2. El sistema busca drivers disponibles.
3. El sistema asigna repartidor.
4. Se publica DeliveryAssigned.
5. Notification Service informa al cliente.

### Eventos Asociados

- DeliveryAssigned
- DeliveryRejected
- DeliveryCompleted

### Reglas de Negocio

- El repartidor debe encontrarse activo.
- El pedido debe estar confirmado.
- Solo un driver puede asignarse por orden.

### Manejo de Errores

- Retry de asignación.
- Timeout operacional.
- Fallback de reasignación.

### Observabilidad

- Tracking distribuido.
- Logs centralizados.
- Métricas operacionales.

---

## UC-05 — Compensar Transacción Distribuida

### Objetivo

Mantener consistencia eventual mediante transacciones compensatorias coordinadas por Saga Orchestrator.

### Bounded Context

Ordering Context

### Servicios Involucrados

- Saga Orchestrator
- Order Service
- Payment Service
- Delivery Service
- Kafka

### Flujo Principal

1. Saga Orchestrator detecta fallo distribuido.
2. El workflow inicia acciones compensatorias.
3. Payment Service ejecuta reversión lógica.
4. Order Service cancela orden.
5. Se publica OrderCompensated.

### Eventos Asociados

- PaymentFailed
- OrderCancelled
- OrderCompensated

### Reglas de Negocio

- Las compensaciones deben ser idempotentes.
- Solo workflows inconsistentes pueden compensarse.
- La consistencia final será eventual.

### Manejo de Errores

- Retry compensatorio.
- Dead Letter Queue.
- Timeout distribuido.
- Fallback operacional.

### Observabilidad

- Distributed tracing.
- Correlation IDs.
- Centralized logging.
- Workflow monitoring.

---

# 5. Workflows Distribuidos

## Workflow Principal

```text
OrderCreated
→ PaymentProcessed
→ RestaurantConfirmed
→ DeliveryAssigned
→ OrderCompleted
```

---

## Workflow Compensatorio

```text
PaymentFailed
→ OrderCancelled
→ OrderCompensated
```

---

# 6. Eventos de Dominio

| Evento | Productor | Consumidor |
|---|---|---|
| OrderCreated | Order Service | Payment Service |
| PaymentProcessed | Payment Service | Restaurant Service |
| PaymentFailed | Payment Service | Saga Orchestrator |
| RestaurantConfirmed | Restaurant Service | Delivery Service |
| DeliveryAssigned | Delivery Service | Notification Service |
| OrderCompleted | Saga Orchestrator | Notification Service |
| OrderCancelled | Saga Orchestrator | Notification Service |
| OrderCompensated | Saga Orchestrator | Order Service |

---

# 7. Integraciones

| Integración | Tipo |
|---|---|
| Payment Gateway | REST |
| Notification Provider | REST |
| Kafka Broker | Async Messaging |
| API Gateway | HTTP REST |

---

# 8. Reglas de Negocio

| ID | Regla |
|---|---|
| BR-01 | Solo usuarios autenticados pueden crear órdenes |
| BR-02 | Solo pedidos pagados pueden confirmarse |
| BR-03 | Los pagos deben ser idempotentes |
| BR-04 | Solo un repartidor puede asignarse por pedido |
| BR-05 | Las compensaciones deben mantener consistencia eventual |

---

# 9. Validaciones

| Validación | Descripción |
|---|---|
| Pedido vacío | No permitido |
| Restaurante inactivo | Rechazar orden |
| Pago inválido | Publicar PaymentFailed |
| Driver no disponible | Retry automático |
| Evento duplicado | Validación idempotente |

---

# 10. Manejo de Errores

La solución implementará mecanismos distribuidos de resiliencia:

- retries automáticos
- timeout management
- circuit breakers
- dead letter queues
- compensating transactions
- fallback workflows
- idempotent event processing

---

# 11. Estrategias de Resiliencia

| Estrategia | Objetivo |
|---|---|
| Retry | Recuperación automática |
| Circuit Breaker | Evitar fallos cascada |
| DLQ | Aislar eventos inválidos |
| Idempotencia | Evitar duplicación |
| Fault Isolation | Contener fallos |
| Saga Compensation | Mantener consistencia eventual |

---

# 12. Observabilidad

La arquitectura implementará capacidades de observabilidad distribuidas incluyendo:

- distributed tracing
- centralized logging
- metrics collection
- operational dashboards
- correlation IDs
- workflow monitoring

Estas capacidades permitirán monitorear workflows distribuidos y detectar fallos operacionales.

---

# 13. Trazabilidad

| Caso de Uso | User Story | Evento | ADR |
|---|---|---|---|
| UC-01 | US-01 | OrderCreated | ADR-0002 |
| UC-02 | US-03 | PaymentProcessed | ADR-0002 |
| UC-03 | US-02 | RestaurantConfirmed | ADR-0002 |
| UC-04 | US-05 | DeliveryAssigned | ADR-0002 |
| UC-05 | US-13 | OrderCompensated | ADR-0002 |

---

# 14. Anexos

## Referencias Arquitectónicas

- Saga Pattern
- Event-Driven Architecture
- Database per Service
- API Gateway Pattern
- Strangler Fig Pattern

## Referencias Técnicas

- Microservices Patterns — Chris Richardson
- Clean Architecture — Robert C. Martin
- Apache Kafka Documentation

## Artefactos Relacionados

- PRD.md
- ADR-0001
- ADR-0002
- c4_context.mmd
- c4_container.mmd

---

# 15. Registro de Cambios

| Versión | Fecha | Autor | Cambio |
|---|---|---|---|
| v0.1 | 23/05/2026 | Abad Rodriguez | Versión inicial |
| v0.2 | 23/05/2026 | Abad Rodriguez | Casos de uso agregados |
| v0.3 | 23/05/2026 | Abad Rodriguez | Eventos y resiliencia agregados |
| v1.0 | 23/05/2026 | Abad Rodriguez | Documento finalizado |

---

# Checklist mínimo

- [x] ≥ 5 casos de uso detallados.
- [x] Workflows distribuidos documentados.
- [x] Eventos de dominio definidos.
- [x] Bounded contexts alineados.
- [x] Estrategias de resiliencia incluidas.
- [x] Observabilidad distribuida documentada.
- [x] Trazabilidad PRD → FSD → ADR.
- [x] Integraciones y validaciones definidas.

---