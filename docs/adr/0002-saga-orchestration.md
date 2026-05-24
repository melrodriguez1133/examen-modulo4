# ADR-0002 — Coordinación Distribuida mediante Saga Orchestration

| Campo | Valor |
|---|---|
| ADR | 0002 |
| Título | Saga Orchestration |
| Estado | Accepted |
| Fecha | 23/05/2026 |
| Autor | Abad Melani Rodriguez Gonzales |
| Relacionado con | PRD.md, FSD.md |
| Patrones Relacionados | Saga Pattern, Event-Driven Architecture, Compensating Transactions |

---

# 1. Contexto

FTGO (Food To Go) requiere coordinar workflows distribuidos relacionados con:

- creación de pedidos
- procesamiento de pagos
- confirmación de restaurantes
- asignación de delivery
- notificaciones operacionales

Estos workflows involucran múltiples bounded contexts desacoplados:

- Ordering Context
- Payment Context
- Restaurant Context
- Delivery Context
- Notification Context

Cada contexto mantiene persistencia independiente mediante Database per Service y comunicación desacoplada basada en eventos.

La naturaleza distribuida de FTGO introduce desafíos relacionados con:

- consistencia eventual
- coordinación distribuida
- manejo de fallos parciales
- retries operacionales
- observabilidad distribuida
- compensaciones transaccionales

Debido a que múltiples servicios participan en un mismo workflow operacional, FTGO requiere un mecanismo de coordinación resiliente capaz de mantener integridad funcional sin utilizar transacciones ACID distribuidas.

---

# 2. Problema

Los workflows distribuidos de FTGO requieren coordinación entre múltiples microservicios independientes.

Por ejemplo:

```text
OrderCreated
→ PaymentProcessed
→ RestaurantConfirmed
→ DeliveryAssigned
→ OrderCompleted
```

Un fallo parcial en cualquier etapa puede generar inconsistencias operacionales:

| Escenario | Riesgo |
|---|---|
| Pago exitoso pero delivery fallido | Orden inconsistente |
| Restaurante rechaza orden | Pago requiere compensación |
| Timeout Payment Service | Workflow bloqueado |
| Eventos duplicados | Procesamiento inconsistente |

La arquitectura debe garantizar:

- eventual consistency
- resiliencia distribuida
- rollback lógico
- compensating transactions
- tolerancia a fallos parciales
- observabilidad operacional

sin introducir acoplamiento excesivo entre servicios.

---

# 3. Decisión Arquitectónica

Se decide implementar coordinación distribuida utilizando Saga Orchestration soportada mediante comunicación asíncrona basada en eventos publicados en Apache Kafka.

La solución incorporará un componente central denominado Saga Orchestrator responsable de:

- coordinar workflows distribuidos
- controlar estados de la saga
- ejecutar compensating transactions
- manejar retries operacionales
- detectar fallos parciales
- mantener consistencia eventual

Cada microservicio mantendrá autonomía funcional y persistencia independiente comunicándose mediante eventos de dominio.

Los principales eventos incluyen:

- OrderCreated
- PaymentProcessed
- PaymentFailed
- RestaurantConfirmed
- DeliveryAssigned
- OrderCompleted
- OrderCompensated

---

# 4. Opciones Consideradas

## Opción 1 — Transacciones Distribuidas 2PC

### Descripción

Coordinar servicios mediante Two-Phase Commit.

### Ventajas

- consistencia fuerte
- commit transaccional centralizado

### Desventajas

- alta complejidad distribuida
- fuerte acoplamiento
- baja resiliencia
- bloqueos distribuidos
- poca tolerancia a fallos
- escalabilidad limitada

### Resultado

Descartada.

---

## Opción 2 — Saga Choreography

### Descripción

Coordinar workflows mediante eventos distribuidos sin coordinador central.

### Ventajas

- mayor descentralización
- menor dependencia central

### Desventajas

- observabilidad compleja
- debugging difícil
- acoplamiento implícito por eventos
- workflows difíciles de rastrear
- complejidad creciente en FTGO

### Resultado

Descartada.

---

## Opción 3 — Saga Orchestration

### Descripción

Coordinar workflows distribuidos mediante Saga Orchestrator centralizado.

### Ventajas

- trazabilidad distribuida
- coordinación explícita
- control centralizado de compensaciones
- observabilidad mejorada
- workflows más claros
- resiliencia operacional

### Desventajas

- componente coordinador adicional
- mayor complejidad del orchestrator
- dependencia operacional centralizada

### Resultado

Seleccionada.

---

# 5. Justificación

Saga Orchestration fue seleccionada debido a que FTGO posee workflows distribuidos complejos donde múltiples servicios deben coordinarse manteniendo consistencia eventual.

La solución permite:

- evitar transacciones ACID distribuidas
- desacoplar bounded contexts
- manejar fallos parciales
- implementar compensating transactions
- mejorar observabilidad distribuida
- controlar retries operacionales

La coordinación explícita simplifica:

- debugging distribuido
- trazabilidad operacional
- monitoreo de workflows
- manejo de compensaciones

La decisión se encuentra alineada con patrones descritos en:

- :contentReference[oaicite:0]{index=0}
- :contentReference[oaicite:1]{index=1}

especialmente respecto a:

- Saga Pattern
- Event-driven collaboration
- Async messaging
- Compensating transactions
- Eventual consistency

---

# 6. Workflow Saga Principal

## Workflow Exitoso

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

# 7. Eventos de Dominio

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

# 8. Trade-offs Arquitectónicos

## Saga Orchestration vs Saga Choreography

| Orchestration | Choreography |
|---|---|
| Coordinación explícita | Coordinación implícita |
| Mejor observabilidad | Debugging complejo |
| Compensaciones centralizadas | Compensaciones distribuidas |
| Workflows claros | Flujos difíciles de rastrear |
| Mayor control operacional | Mayor descentralización |

---

## Saga vs 2PC

| Saga | 2PC |
|---|---|
| Eventual consistency | Consistencia fuerte |
| Alta resiliencia | Bloqueos distribuidos |
| Async messaging | Coordinación síncrona |
| Escalable | Acoplamiento elevado |
| Fault tolerant | Baja tolerancia a fallos |

---

# 9. Consecuencias Positivas

La decisión permitirá:

- coordinación distribuida resiliente
- workflows desacoplados
- compensating transactions explícitas
- observabilidad distribuida
- retries controlados
- fault isolation
- escalabilidad independiente
- resiliencia operacional

---

# 10. Consecuencias Negativas

La solución introduce:

- mayor complejidad distribuida
- consistencia eventual
- debugging distribuido
- dependencia del Saga Orchestrator
- complejidad operacional
- necesidad de observabilidad avanzada

---

# 11. Estrategias de Resiliencia

La arquitectura implementará:

- retries automáticos
- timeout management
- circuit breakers
- dead letter queues (DLQ)
- idempotent event processing
- compensating transactions
- fault isolation
- fallback workflows

Estas estrategias buscan minimizar fallos cascada y mantener estabilidad operacional.

---

# 12. Observabilidad Distribuida

La solución incorporará:

- distributed tracing
- centralized logging
- correlation IDs
- workflow monitoring
- metrics collection
- operational dashboards

Estas capacidades permitirán monitorear workflows distribuidos y detectar inconsistencias operacionales.

---

# 13. Relación con FTGO

La decisión soporta workflows críticos FTGO:

| Workflow FTGO | Relación |
|---|---|
| OrderCreated | Inicio de saga |
| PaymentProcessed | Coordinación Payment Context |
| RestaurantConfirmed | Confirmación operacional |
| DeliveryAssigned | Coordinación logística |
| OrderCompensated | Consistencia eventual |

La arquitectura evita introducir complejidad innecesaria fuera del dominio FTGO.

---

# 14. Relación con User Stories

| User Story | Relación |
|---|---|
| US-01 Crear Pedido | Inicio de saga |
| US-03 Procesar Pago | Payment workflow |
| US-05 Asignar Delivery | Delivery workflow |
| US-12 Retry de Pago | Retry resiliente |
| US-13 Compensar Transacción | Saga compensation |

---

# 15. Riesgos Arquitectónicos

| Riesgo | Mitigación |
|---|---|
| Eventos duplicados | Idempotencia |
| Timeout distribuido | Retry policies |
| Saga inconsistente | Compensation workflows |
| Baja observabilidad | Distributed tracing |
| Fallos cascada | Circuit breakers |

---

# 16. Trazabilidad Arquitectónica

| Decisión | Referencia |
|---|---|
| Saga Orchestration | Saga Pattern |
| Async Messaging | Event-driven collaboration |
| Compensation Workflow | Compensating Transactions |
| Eventual Consistency | Distributed Data Management |
| Kafka Integration | Async Messaging Patterns |

Todas las decisiones arquitectónicas mantienen alineación directa con el dominio FTGO y patrones distribuidos descritos en Microservices Patterns de Chris Richardson.

---

# 17. Estado Final

## Decisión Aprobada

FTGO implementará coordinación distribuida mediante Saga Orchestration soportada por comunicación asíncrona basada en eventos utilizando Apache Kafka.

La arquitectura prioriza:

- eventual consistency
- loose coupling
- resilience
- observability
- async messaging
- independent deployability

garantizando workflows distribuidos resilientes alineados al dominio FTGO.

---