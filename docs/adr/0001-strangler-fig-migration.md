# ADR-0001 — Migración Incremental del Monolito FTGO usando Strangler Fig Pattern

| Campo | Valor |
|---|---|
| ADR | 0001 |
| Título | Strangler Fig Migration |
| Estado | Accepted |
| Fecha | 23/05/2026 |
| Autor |Abad RODRIGUEZ|
| Relacionado con | PRD.md, FSD.md |
| Patrones Relacionados | Strangler Fig, API Gateway, Database per Service |

---

# 1. Contexto

FTGO (Food To Go) opera actualmente sobre una arquitectura monolítica tradicional donde funcionalidades críticas como:

- gestión de pedidos
- procesamiento de pagos
- coordinación de delivery
- gestión de restaurantes
- notificaciones

se encuentran altamente acopladas dentro de una única base de código y una única unidad de despliegue.

El crecimiento operacional de FTGO ha generado problemas relacionados con:

- despliegues lentos
- baja resiliencia
- dificultad de escalabilidad independiente
- alta dependencia entre módulos
- impacto global ante fallos parciales
- limitaciones para evolucionar workflows distribuidos

Adicionalmente, el dominio FTGO requiere coordinación entre múltiples bounded contexts:

- Ordering Context
- Payment Context
- Restaurant Context
- Delivery Context
- Notification Context

lo que incrementa la complejidad operacional del monolito actual.

El sistema debe evolucionar hacia una arquitectura distribuida basada en microservicios sin interrumpir operaciones críticas existentes.

---

# 2. Problema

La arquitectura monolítica actual presenta las siguientes limitaciones:

| Problema | Impacto |
|---|---|
| Fuerte acoplamiento | Baja mantenibilidad |
| Despliegues monolíticos | Riesgo operacional alto |
| Escalabilidad limitada | Saturación de componentes |
| Fallos globales | Baja resiliencia |
| Evolución lenta | Time-to-market elevado |
| Coordinación compleja | Workflows distribuidos difíciles |

La migración completa tipo Big Bang implica riesgos elevados:

- indisponibilidad operacional
- regresiones funcionales
- alta complejidad de rollback
- impacto crítico en producción
- dificultad de validación incremental

---

# 3. Decisión Arquitectónica

Se decide adoptar una estrategia de migración incremental utilizando el patrón Strangler Fig para desacoplar progresivamente funcionalidades críticas del monolito FTGO hacia microservicios independientes.

La migración será realizada mediante extracción progresiva de bounded contexts priorizando:

1. Ordering Context
2. Payment Context
3. Delivery Context
4. Notification Context

La solución utilizará:

- API Gateway centralizado
- Apache Kafka para eventos distribuidos
- Database per Service
- comunicación REST + async messaging
- Saga Orchestration para workflows distribuidos

Durante la transición coexistirán temporalmente:

- monolito original
- microservicios extraídos

permitiendo una evolución controlada y resiliente.

---

# 4. Opciones Consideradas

## Opción 1 — Mantener Monolito

### Descripción

Continuar evolucionando FTGO como un monolito modular.

### Ventajas

- menor complejidad inicial
- despliegue centralizado
- menor overhead distribuido

### Desventajas

- escalabilidad limitada
- fuerte acoplamiento persistente
- baja resiliencia
- dificultad de evolución independiente
- riesgo operacional creciente

### Resultado

Descartada.

---

## Opción 2 — Big Bang Migration

### Descripción

Reescribir completamente FTGO migrando todos los módulos simultáneamente.

### Ventajas

- arquitectura moderna inmediata
- eliminación rápida del monolito

### Desventajas

- alto riesgo operacional
- complejidad extrema
- validación difícil
- rollback complejo
- alta probabilidad de fallos masivos

### Resultado

Descartada.

---

## Opción 3 — Strangler Fig Migration

### Descripción

Migración incremental desacoplando bounded contexts progresivamente.

### Ventajas

- menor riesgo operacional
- coexistencia híbrida controlada
- validación incremental
- despliegues desacoplados
- rollback simplificado
- evolución progresiva

### Desventajas

- complejidad híbrida temporal
- coexistencia tecnológica
- necesidad de integración distribuida
- observabilidad más compleja

### Resultado

Seleccionada.

---

# 5. Justificación

La estrategia Strangler Fig fue seleccionada debido a que FTGO posee workflows críticos distribuidos relacionados con:

- creación de pedidos
- pagos
- delivery
- compensaciones
- notificaciones

La migración incremental permite:

- reducir impacto operacional
- desacoplar bounded contexts progresivamente
- validar microservicios individualmente
- minimizar downtime
- mantener continuidad operacional

Esta decisión se encuentra alineada con patrones de modernización progresiva descritos en:

- :contentReference[oaicite:0]{index=0}
- :contentReference[oaicite:1]{index=1}

especialmente respecto a:
- decomposition patterns
- migration patterns
- API Gateway Pattern
- Database per Service

---

# 6. Trade-offs Arquitectónicos

## Strangler Fig vs Big Bang

| Strangler Fig | Big Bang |
|---|---|
| Riesgo reducido | Riesgo extremo |
| Migración gradual | Reescritura completa |
| Validación incremental | Validación compleja |
| Rollback controlado | Rollback difícil |
| Coexistencia híbrida | Cambio abrupto |

---

## Monolito vs Microservicios

| Monolito | Microservicios |
|---|---|
| Simplicidad inicial | Escalabilidad independiente |
| Menor overhead | Resiliencia distribuida |
| Despliegue único | Deploy desacoplado |
| Acoplamiento alto | Loose coupling |

---

# 7. Consecuencias Positivas

La decisión permitirá:

- despliegues independientes
- escalabilidad por bounded context
- resiliencia distribuida
- reducción de fallos globales
- evolución incremental
- desacoplamiento progresivo
- integración event-driven
- adopción de Saga workflows

---

# 8. Consecuencias Negativas

La decisión introduce:

- complejidad híbrida temporal
- necesidad de observabilidad distribuida
- coordinación entre monolito y microservicios
- complejidad de debugging distribuido
- mayor complejidad operacional
- gestión de consistencia eventual

---

# 9. Relación con FTGO

La decisión soporta directamente workflows críticos FTGO:

| Workflow FTGO | Impacto |
|---|---|
| OrderCreated | Extracción Ordering Context |
| PaymentProcessed | Extracción Payment Context |
| DeliveryAssigned | Extracción Delivery Context |
| OrderCompensated | Workflows distribuidos |
| Notification Events | Async communication |

La migración incremental permite mantener continuidad operacional mientras los bounded contexts evolucionan progresivamente.

---

# 10. Relación con User Stories

| User Story | Relación |
|---|---|
| US-01 Crear Pedido | Ordering Context |
| US-03 Procesar Pago | Payment Context |
| US-05 Asignar Delivery | Delivery Context |
| US-07 Enviar Notificaciones | Notification Context |
| US-13 Compensar Transacción | Saga Workflow |

---

# 11. Estrategia de Migración

La estrategia de modernización seguirá las siguientes fases:

| Fase | Objetivo |
|---|---|
| Fase 1 | Extracción Order Service |
| Fase 2 | Integración Payment Service |
| Fase 3 | Introducción Kafka Event Broker |
| Fase 4 | Implementación Saga Orchestration |
| Fase 5 | Migración Delivery Service |
| Fase 6 | Observabilidad distribuida |

---

# 12. Impacto en Arquitectura

La decisión impacta directamente:

- API Gateway
- Kafka Integration
- Saga Orchestration
- Event-Driven Architecture
- Database per Service
- Distributed Observability
- Async Messaging

---

# 13. Consideraciones Operacionales

La arquitectura requerirá:

- centralized logging
- distributed tracing
- correlation IDs
- metrics collection
- monitoring distribuido
- retries automáticos
- dead letter queues
- idempotent event processing

---

# 14. Riesgos Arquitectónicos

| Riesgo | Mitigación |
|---|---|
| Complejidad híbrida | Migración incremental |
| Fallos distribuidos | Saga compensation |
| Eventos duplicados | Idempotencia |
| Baja observabilidad | Distributed tracing |
| Coordinación compleja | Saga Orchestrator |

---

# 15. Trazabilidad Arquitectónica

| Decisión | Referencia |
|---|---|
| Strangler Fig | Migration Pattern |
| API Gateway | API Gateway Pattern |
| Database per Service | Data Management Patterns |
| Event-Driven Integration | Async Messaging Patterns |
| Saga Workflow | Saga Pattern |

Todas las decisiones arquitectónicas mantienen alineación directa con el dominio FTGO y patrones distribuidos estudiados durante el módulo.

---

# 16. Estado Final

## Decisión Aprobada

La arquitectura FTGO evolucionará mediante Strangler Fig Migration utilizando extracción incremental de bounded contexts desacoplados soportados mediante comunicación distribuida basada en eventos.

La solución prioriza:

- resiliencia
- escalabilidad
- observabilidad
- loose coupling
- eventual consistency
- independent deployability

evitando introducir complejidad innecesaria fuera del dominio FTGO.

---