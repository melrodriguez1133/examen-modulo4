# FTGO Modernization — Examen Práctico Módulo 4

## Descripción

Este repositorio contiene la propuesta de modernización arquitectónica del sistema FTGO (Food To Go), desarrollada como parte del examen práctico del Módulo 4 de AI Engineering y Arquitecturas Distribuidas.

La solución plantea la evolución de un sistema monolítico hacia una arquitectura moderna basada en:

- Microservicios
- Arquitectura orientada a eventos
- Comunicación asíncrona
- Saga Orchestration
- Database per Service
- Strangler Fig Pattern
- Clean Architecture
- Domain-Driven Design (DDD)

---

# Objetivo del Proyecto

El objetivo principal es diseñar una arquitectura distribuida resiliente, escalable y desacoplada para FTGO, permitiendo:

- Escalabilidad independiente de servicios
- Alta disponibilidad
- Consistencia eventual
- Despliegues desacoplados
- Integración mediante eventos
- Evolución incremental desde el monolito

---

# Arquitectura Objetivo

La solución propuesta adopta un enfoque de microservicios event-driven utilizando un broker de mensajería para coordinar workflows distribuidos.

## Componentes Principales

- API Gateway
- Saga Orchestrator
- Order Service
- Restaurant Service
- Payment Service
- Delivery Service
- Notification Service

## Componentes de Infraestructura

- Kafka como message broker
- Base de datos independiente por servicio
- Comunicación REST + eventos asíncronos
- Saga Orchestration para workflows distribuidos

---

# Patrones Arquitectónicos Utilizados

## Strangler Fig Pattern

Se utiliza para migrar progresivamente el monolito hacia microservicios sin interrupciones críticas del negocio.

## Saga Orchestration

Se aplica para coordinar transacciones distribuidas evitando transacciones ACID entre servicios.

## Event-Driven Architecture

Los servicios publican y consumen eventos de dominio desacoplando los workflows del sistema.

## Database per Service

Cada microservicio administra su propia persistencia para reducir acoplamiento y mejorar autonomía.

---

# Estructura del Repositorio

```text
.
├── docs/
│   ├── PRD.md
│   ├── FSD.md
│   │
│   ├── adr/
│   │   ├── 0001-strangler-fig-migration.md
│   │   └── 0002-saga-orchestration.md
│   │
│   └── diagrams/
│       ├── c4_context.mmd
│       └── c4_container.mmd
│
├── prompts_mejorados/
│   ├── prompt_01.md
│   └── prompt_02.md
│   └── prompt_03.md
│   └── prompt_04.md
│   └── prompt_05.md

│
└── README.md
```

---

# Documentación Incluida

## PRD

Define:
- objetivos del negocio
- stakeholders
- capacidades principales
- requerimientos no funcionales
- alcance del sistema

## FSD

Describe:
- casos de uso
- flujos funcionales
- criterios Given / When / Then
- trazabilidad funcional

## ADRs

Contienen las decisiones arquitectónicas relevantes del sistema.

### ADR 0001
Migración Monolito → Microservicios usando Strangler Fig.

### ADR 0002
Uso de Saga Orchestration y comunicación asíncrona basada en eventos.

## Diagramas C4

### Context Diagram
Describe actores externos y sistemas relacionados.

### Container Diagram
Describe microservicios, bases de datos, APIs y broker de eventos.

---

# Estrategia de Comunicación

## Comunicación Síncrona

Se utiliza REST para:
- consultas simples
- operaciones request/response
- acceso mediante API Gateway

## Comunicación Asíncrona

Se utilizan eventos para:
- workflows distribuidos
- coordinación entre servicios
- procesos desacoplados
- resiliencia operacional

---

# Flujo Principal del Pedido

```text
OrderCreated
→ PaymentProcessed
→ RestaurantConfirmed
→ DeliveryAssigned
→ OrderCompleted
```

## Eventos de Compensación

```text
PaymentFailed
→ OrderCancelled
```

---

# Decisiones Técnicas Relevantes

| Decisión | Justificación |
|---|---|
| Kafka | Alta escalabilidad y soporte event-driven |
| Saga Orchestration | Coordinación centralizada y trazabilidad |
| Database per Service | Bajo acoplamiento y autonomía |
| Strangler Fig | Migración incremental del monolito |
| Event-Driven | Escalabilidad y resiliencia |

---

# Requerimientos No Funcionales

- Escalabilidad horizontal
- Alta disponibilidad
- Resiliencia ante fallos
- Observabilidad distribuida
- Consistencia eventual
- Baja latencia operacional
- Despliegues independientes

---

# Tecnologías Referenciales

- Java / Spring Boot
- Apache Kafka
- REST APIs
- PostgreSQL
- Mermaid
- Git

---

# Consideraciones de Resiliencia

La arquitectura considera:
- retries
- compensating transactions
- asynchronous messaging
- fault isolation
- loose coupling
- eventual consistency

---

# Ejecución de Diagramas Mermaid

Los diagramas `.mmd` pueden visualizarse usando:

- Mermaid Live Editor
- Visual Studio Code + Mermaid Extension
- GitHub Markdown Renderer

---

# Referencias Conceptuales

La propuesta arquitectónica está basada en principios de:

- Microservices Patterns — Chris Richardson
- Clean Architecture — Robert C. Martin
- Domain-Driven Design (DDD)
- Event-Driven Architecture
- Microservices Architecture

---

# Autor

Examen práctico desarrollado para el Módulo 4 de Arquitecturas Distribuidas y AI Engineering.

# Referencias Arquitectónicas

- Microservices Patterns — Chris Richardson
- Domain-Driven Design — Eric Evans
- C4 Model — Simon Brown
- Clean Architecture — Robert C. Martin