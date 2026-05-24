# Product Requirements Document (PRD)

| Campo | Valor |
|---|---|
| Producto | FTGO Modernization |
| Grupo | G1 |
| Versión | v1.0 |
| Fecha | 23/05/2026 |
| Product Manager / Autor |Abad Melani Rodriguez Gonzales|
| Revisores | Docente / Tech Lead / QA |
| Estado | Final |
| BRD de referencia | BRD FTGO |
| MRD de referencia | MRD FTGO |

---

# 1. Resumen del Producto

FTGO (Food To Go) es una plataforma digital de pedidos de comida que actualmente opera bajo una arquitectura monolítica tradicional. Debido al crecimiento sostenido de usuarios, restaurantes afiliados y workflows operacionales distribuidos, el sistema presenta limitaciones relacionadas con escalabilidad, resiliencia, mantenibilidad y velocidad de despliegue.

La arquitectura monolítica actual genera fuertes dependencias entre módulos, dificultando la evolución independiente de funcionalidades y aumentando el impacto operacional ante fallos parciales del sistema.

La propuesta de modernización busca evolucionar FTGO hacia una arquitectura distribuida basada en microservicios, comunicación asíncrona y procesamiento orientado a eventos. La solución implementará patrones modernos como:

- Event-Driven Architecture
- Saga Orchestration
- Database per Service
- API Gateway
- Strangler Fig Migration
- Domain-Driven Design (DDD)

El objetivo es construir una plataforma desacoplada, resiliente y escalable que permita despliegues independientes y workflows distribuidos tolerantes a fallos.

---

# 2. Objetivos del Producto

| ID | Objetivo del producto | BRD vinculado | Métrica | Meta |
|---|---|---|---|---|
| OP-01 | Permitir escalabilidad independiente de servicios | BO-01 | Tiempo de despliegue | -40% |
| OP-02 | Reducir acoplamiento del sistema | BO-02 | Dependencias directas | -60% |
| OP-03 | Mejorar resiliencia operacional | BO-03 | Disponibilidad | 99.9% |
| OP-04 | Implementar workflows distribuidos resilientes | BO-04 | Procesos async | 100% |
| OP-05 | Habilitar comunicación basada en eventos | BO-05 | Integraciones desacopladas | 100% |
| OP-06 | Reducir impacto de fallos globales | BO-06 | Incidentes críticos | -50% |
| OP-07 | Facilitar evolución incremental del sistema | BO-07 | Releases independientes | 100% |

---

# 3. Alcance

## Dentro del Alcance

- Migración progresiva del monolito.
- Implementación de microservicios core.
- Integración mediante Apache Kafka.
- Implementación de Saga Orchestration.
- API Gateway centralizado.
- Arquitectura orientada a eventos.
- Persistencia independiente por servicio.
- Comunicación REST + eventos asíncronos.
- Implementación de workflows distribuidos resilientes.
- Coordinación de transacciones compensatorias.
- Integración de Notification Service.

## Fuera del Alcance

- Aplicaciones móviles nativas.
- Machine Learning predictivo.
- Analytics avanzados.
- Multi-region deployment.
- Integraciones IoT.
- Automatización DevSecOps avanzada.
- Recomendaciones inteligentes basadas en IA.
- Integración blockchain.
- Arquitectura serverless completa.

---

# 4. Personas y User Journeys

## Persona 1 — Customer

| Campo | Descripción |
|---|---|
| Rol | Cliente |
| Objetivo | Realizar pedidos de comida |
| Necesidad | Experiencia rápida y confiable |
| Problema actual | Retrasos y fallos operacionales |

---

## Persona 2 — Restaurant Manager

| Campo | Descripción |
|---|---|
| Rol | Administrador de restaurante |
| Objetivo | Gestionar órdenes eficientemente |
| Necesidad | Confirmación rápida de pedidos |
| Problema actual | Baja visibilidad operacional |

---

## Persona 3 — Delivery Driver

| Campo | Descripción |
|---|---|
| Rol | Repartidor |
| Objetivo | Recibir entregas asignadas |
| Necesidad | Tracking y asignación eficiente |
| Problema actual | Retrasos y coordinación limitada |

---

# Customer Journey

```mermaid
flowchart LR

A[Cliente crea pedido]
--> B[Order Service]

B --> C[Payment Service]

C --> D[Restaurant Service]

D --> E[Delivery Service]

E --> F[Notification Service]
```

---

# Restaurant Journey

```mermaid
flowchart LR

A[Restaurante recibe orden]
--> B[Confirma disponibilidad]

B --> C[Inicia preparación]

C --> D[Publica RestaurantConfirmed]

D --> E[Delivery Assignment]
```

---

# 5. User Stories

---

## US-01 — Crear Pedido

**Como** cliente  
**Quiero** crear un pedido  
**Para** solicitar productos del restaurante.

```gherkin
Escenario: Cliente crea pedido

Dado un cliente autenticado
Cuando confirma un pedido
Entonces el sistema crea una orden pendiente
Y publica el evento OrderCreated
```

---

## US-02 — Confirmar Pedido

**Como** restaurante  
**Quiero** confirmar pedidos  
**Para** iniciar preparación.

```gherkin
Escenario: Restaurante confirma pedido

Dado un pedido pendiente
Cuando el restaurante acepta la orden
Entonces el sistema publica RestaurantConfirmed
```

---

## US-03 — Procesar Pago

**Como** sistema  
**Quiero** procesar pagos  
**Para** validar transacciones.

```gherkin
Escenario: Pago exitoso

Dado un pedido válido
Cuando se procesa el pago
Entonces el sistema publica PaymentProcessed
```

---

## US-04 — Cancelar Pedido

**Como** cliente  
**Quiero** cancelar pedidos  
**Para** detener órdenes pendientes.

```gherkin
Escenario: Cancelación de pedido

Dado un pedido pendiente
Cuando el cliente cancela
Entonces el sistema publica OrderCancelled
```

---

## US-05 — Asignar Delivery

**Como** sistema  
**Quiero** asignar repartidores  
**Para** completar entregas.

```gherkin
Escenario: Delivery asignado

Dado un pedido confirmado
Cuando existe un driver disponible
Entonces el sistema publica DeliveryAssigned
```

---

## US-06 — Ver Estado del Pedido

**Como** cliente  
**Quiero** visualizar el estado  
**Para** monitorear mi pedido.

```gherkin
Escenario: Consulta estado

Dado un pedido existente
Cuando el cliente consulta
Entonces el sistema muestra el estado actual
```

---

## US-07 — Enviar Notificaciones

**Como** sistema  
**Quiero** enviar notificaciones  
**Para** informar eventos relevantes.

```gherkin
Escenario: Envío de notificación

Dado un cambio de estado
Cuando ocurre un evento relevante
Entonces se envía una notificación
```

---
## US-08 — Registrar Restaurante

**Como** administrador de plataforma  
**Quiero** registrar nuevos restaurantes  
**Para** ampliar la cobertura operativa del sistema y aumentar la oferta disponible para los clientes.

### Criterios INVEST

- Independiente: el registro puede ejecutarse sin afectar otros workflows.
- Negociable: los datos requeridos pueden evolucionar.
- Valiosa: incrementa la capacidad comercial de FTGO.
- Estimable: el esfuerzo funcional es conocido.
- Small: el flujo está limitado al onboarding inicial.
- Testable: el registro puede validarse mediante eventos y persistencia.

```gherkin
Escenario: Registro exitoso de restaurante

Dado un administrador autenticado
Y un restaurante con información válida
Cuando el administrador registra el restaurante
Entonces el sistema crea el restaurante
Y publica el evento RestaurantRegistered
Y habilita el acceso al Restaurant Service
```

```gherkin
Escenario: Registro inválido de restaurante

Dado un administrador autenticado
Cuando intenta registrar información incompleta
Entonces el sistema rechaza el registro
Y genera un mensaje de validación
```

---

## US-09 — Actualizar Menú

**Como** administrador de restaurante  
**Quiero** actualizar productos y precios del menú  
**Para** mantener información consistente y disponible para los clientes.

### Criterios INVEST

- Independiente: la actualización afecta únicamente el catálogo.
- Negociable: pueden agregarse nuevas categorías.
- Valiosa: mejora precisión operacional.
- Estimable: cambios CRUD controlados.
- Small: alcance limitado al menú.
- Testable: verificable mediante eventos y consultas.

```gherkin
Escenario: Actualización exitosa de menú

Dado un restaurante autenticado
Y un producto existente
Cuando actualiza precio y disponibilidad
Entonces el sistema persiste los cambios
Y publica el evento MenuUpdated
```

```gherkin
Escenario: Producto deshabilitado

Dado un restaurante autenticado
Cuando marca un producto como no disponible
Entonces el sistema actualiza el catálogo
Y evita nuevas órdenes sobre dicho producto
```

---

## US-10 — Login Usuario

**Como** usuario autenticado  
**Quiero** iniciar sesión de manera segura  
**Para** acceder a funcionalidades protegidas del sistema.

### Criterios INVEST

- Independiente: el flujo de autenticación es desacoplado.
- Negociable: soporta futuros mecanismos MFA.
- Valiosa: protege recursos y operaciones críticas.
- Estimable: implementación estándar JWT/Auth Service.
- Small: limitado al proceso de autenticación.
- Testable: validación mediante tokens y acceso seguro.

```gherkin
Escenario: Login exitoso

Dado un usuario registrado
Cuando ingresa credenciales válidas
Entonces el sistema autentica al usuario
Y genera un token JWT válido
```

```gherkin
Escenario: Login inválido

Dado un usuario registrado
Cuando ingresa credenciales incorrectas
Entonces el sistema rechaza el acceso
Y registra el intento fallido
```

---

## US-11 — Tracking Delivery

**Como** cliente  
**Quiero** rastrear el estado de mi entrega en tiempo real  
**Para** conocer tiempos estimados y ubicación operacional del pedido.

### Criterios INVEST

- Independiente: utiliza eventos desacoplados.
- Negociable: soporta futuras integraciones GPS.
- Valiosa: mejora experiencia de usuario.
- Estimable: basado en eventos DeliveryUpdated.
- Small: alcance limitado a tracking.
- Testable: validación mediante estados y eventos.

```gherkin
Escenario: Tracking de entrega exitoso

Dado un pedido en proceso de entrega
Cuando el cliente consulta el estado
Entonces el sistema muestra ubicación y estado actual
Y consume eventos DeliveryUpdated
```

```gherkin
Escenario: Pedido aún no asignado

Dado un pedido pendiente de delivery
Cuando el cliente consulta el tracking
Entonces el sistema informa estado PendingAssignment
```

---

## US-12 — Retry de Pago

**Como** sistema distribuido  
**Quiero** reintentar pagos fallidos automáticamente  
**Para** reducir cancelaciones ocasionadas por errores temporales.

### Criterios INVEST

- Independiente: el retry opera desacoplado.
- Negociable: configurable por política operacional.
- Valiosa: incrementa éxito de pagos.
- Estimable: retries controlados.
- Small: limitado al workflow de pago.
- Testable: validable mediante reintentos simulados.

```gherkin
Escenario: Retry exitoso de pago

Dado un pago rechazado temporalmente
Cuando el sistema ejecuta un retry automático
Entonces el pago es reprocesado
Y publica el evento PaymentRetried
```

```gherkin
Escenario: Retry agotado

Dado múltiples retries fallidos
Cuando se alcanza el máximo permitido
Entonces el sistema publica PaymentFailed
Y activa compensación de la saga
```

---

## US-13 — Compensar Transacción

**Como** sistema distribuido  
**Quiero** ejecutar transacciones compensatorias  
**Para** mantener consistencia eventual entre microservicios.

### Criterios INVEST

- Independiente: desacoplado por eventos.
- Negociable: nuevas compensaciones pueden agregarse.
- Valiosa: preserva integridad operacional.
- Estimable: workflow controlado por Saga.
- Small: limitado a errores distribuidos.
- Testable: simulable mediante fallos controlados.

```gherkin
Escenario: Compensación de pago

Dado un pedido parcialmente procesado
Y un fallo en Delivery Service
Cuando la saga detecta inconsistencia
Entonces el Saga Orchestrator inicia acciones compensatorias
Y publica el evento OrderCompensated
```

```gherkin
Escenario: Cancelación distribuida

Dado un workflow distribuido fallido
Cuando la compensación es requerida
Entonces los servicios ejecutan acciones reversibles
Y el sistema mantiene consistencia eventual
```

---

## US-14 — Consultar Historial

**Como** cliente  
**Quiero** consultar el historial de pedidos  
**Para** revisar órdenes previas y estados históricos.

### Criterios INVEST

- Independiente: consulta desacoplada.
- Negociable: soporta filtros futuros.
- Valiosa: mejora experiencia del cliente.
- Estimable: consulta simple persistente.
- Small: limitado al historial.
- Testable: verificable mediante queries.

```gherkin
Escenario: Consulta historial exitosa

Dado un cliente autenticado
Cuando solicita su historial
Entonces el sistema retorna pedidos previos
Y muestra estados históricos
```

```gherkin
Escenario: Historial vacío

Dado un cliente nuevo
Cuando consulta historial
Entonces el sistema retorna lista vacía
```

---

## US-15 — Monitorear Workflows

**Como** administrador de plataforma  
**Quiero** monitorear workflows distribuidos  
**Para** detectar fallos operacionales y eventos críticos.

### Criterios INVEST

- Independiente: observabilidad desacoplada.
- Negociable: nuevas métricas pueden agregarse.
- Valiosa: mejora resiliencia operacional.
- Estimable: dashboards y trazabilidad estándar.
- Small: limitado al monitoreo.
- Testable: verificable mediante logs y traces.

```gherkin
Escenario: Monitoreo exitoso de workflows

Dado un administrador autenticado
Cuando accede al panel operacional
Entonces el sistema muestra estados distribuidos
Y visualiza eventos críticos en tiempo real
```

```gherkin
Escenario: Detección de fallo distribuido

Dado un microservicio no disponible
Cuando ocurre un timeout operacional
Entonces el sistema genera una alerta
Y registra el incidente distribuido
```

---

**Como** administrador  
**Quiero** monitorear workflows distribuidos  
**Para** detectar fallos operacionales.

---
## Relación entre User Stories y Bounded Contexts

| User Story | Bounded Context |
|---|---|
| US-01 Crear Pedido | Ordering Context |
| US-02 Confirmar Pedido | Restaurant Context |
| US-03 Procesar Pago | Payment Context |
| US-04 Cancelar Pedido | Ordering Context |
| US-05 Asignar Delivery | Delivery Context |
| US-06 Ver Estado Pedido | Ordering Context |
| US-07 Enviar Notificaciones | Notification Context |
| US-08 Registrar Restaurante | Restaurant Context |
| US-09 Actualizar Menú | Restaurant Context |
| US-10 Login Usuario | Identity Context |
| US-11 Tracking Delivery | Delivery Context |
| US-12 Retry de Pago | Payment Context |
| US-13 Compensar Transacción | Ordering Context |
| US-14 Consultar Historial | Ordering Context |
| US-15 Monitorear Workflows | Notification Context |

---

# 6. Priorización

## MoSCoW

| Funcionalidad | Prioridad |
|---|---|
| Gestión de pedidos | Must |
| Procesamiento de pagos | Must |
| Asignación delivery | Should |
| Notificaciones | Should |
| Analytics | Could |

---

## RICE

| Feature | Reach | Impact | Confidence | Effort |
|---|---|---|---|---|
| Order Service | Alto | Alto | Alto | Medio |
| Saga Workflow | Alto | Alto | Medio | Alto |
| Notification Service | Medio | Medio | Alto | Bajo |
| Kafka Integration | Alto | Alto | Alto | Medio |
| Delivery Service | Medio | Alto | Medio | Medio |

---

# 7. Requerimientos Funcionales

| ID | Requisito | Historia(s) | Prioridad |
|---|---|---|---|
| PRD-REQ-001 | Crear pedidos | US-01 | Must |
| PRD-REQ-002 | Procesar pagos | US-03 | Must |
| PRD-REQ-003 | Confirmar restaurantes | US-02 | Must |
| PRD-REQ-004 | Asignar delivery | US-05 | Should |
| PRD-REQ-005 | Publicar eventos | US-01..US-15 | Must |
| PRD-REQ-006 | Notificaciones | US-07 | Should |
| PRD-REQ-007 | Tracking pedidos | US-06 | Should |
| PRD-REQ-008 | Retry workflows | US-12 | Could |

---

# 8. Requerimientos No Funcionales

| ID | Categoría | Requerimiento | Métrica | Umbral |
|---|---|---|---|---|
| NFR-01 | Rendimiento | Tiempo respuesta API | p95 | < 500ms |
| NFR-02 | Disponibilidad | Uptime servicios | uptime | 99.9% |
| NFR-03 | Escalabilidad | Escalado horizontal | nodos | dinámico |
| NFR-04 | Resiliencia | Recuperación ante fallos | MTTR | < 5 min |
| NFR-05 | Observabilidad | Logs distribuidos | cobertura | 100% |
| NFR-06 | Consistencia | Eventual consistency | sincronización | eventual |
| NFR-07 | Seguridad | APIs protegidas | autenticación | JWT |
| NFR-08 | Trazabilidad | Distributed tracing | cobertura | 100% |

---

# 9. Dependencias

| Dependencia | Descripción |
|---|---|
| Apache Kafka | Broker de eventos |
| Payment Gateway | Procesamiento de pagos |
| Notification Provider | Envío de mensajes |
| API Gateway | Entrada centralizada |
| PostgreSQL | Persistencia distribuida |

---

# 10. Restricciones

- Migración incremental obligatoria.
- Coexistencia temporal monolito/microservicios.
- Tiempo académico limitado.
- Presupuesto limitado.
- Compatibilidad temporal con sistemas existentes.
- Restricciones operacionales del monolito actual.

---

# 11. Arquitectura Objetivo

La solución adopta una arquitectura distribuida basada en microservicios desacoplados organizados mediante bounded contexts siguiendo principios de Domain-Driven Design.

La comunicación síncrona será implementada mediante APIs REST expuestas a través de un API Gateway centralizado, mientras que la coordinación distribuida será realizada utilizando eventos publicados en Apache Kafka.

El sistema utilizará Saga Orchestration para coordinar workflows distribuidos evitando transacciones ACID distribuidas y favoreciendo eventual consistency mediante compensating transactions.

La estrategia de migración utilizará Strangler Fig Pattern para desacoplar progresivamente funcionalidades críticas del monolito original reduciendo riesgos operacionales y permitiendo coexistencia híbrida temporal.

La arquitectura prioriza:

- loose coupling
- asynchronous messaging
- resilience
- observability
- independent deployability
- fault isolation

## Componentes Principales

- API Gateway
- Order Service
- Payment Service
- Restaurant Service
- Delivery Service
- Notification Service
- Kafka Event Broker

## Bounded Contexts

La arquitectura distribuida propuesta organiza el dominio FTGO en bounded contexts desacoplados siguiendo principios de Domain-Driven Design.

| Bounded Context | Responsabilidad |
|---|---|
| Ordering Context | Gestión del ciclo de vida de pedidos |
| Payment Context | Procesamiento y validación de pagos |
| Restaurant Context | Gestión de restaurantes y menús |
| Delivery Context | Coordinación logística de entregas |
| Notification Context | Envío de notificaciones y eventos externos |
| Identity Context | Autenticación y autorización |

Cada bounded context mantiene autonomía funcional, persistencia independiente y comunicación basada en eventos de dominio.

## Catálogo Inicial de Eventos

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

Los eventos serán publicados mediante Apache Kafka utilizando comunicación asíncrona desacoplada.

## Estrategias de Resiliencia

La solución implementará mecanismos de resiliencia distribuidos incluyendo:

- retries automáticos
- timeout management
- circuit breakers
- compensating transactions
- dead letter queues (DLQ)
- fault isolation
- idempotent event processing

Estas estrategias buscan minimizar fallos cascada y mejorar estabilidad operacional.

---

| Versión | Objetivo |
|---|---|
| v1.0 | Migración inicial Order Service y Payment Service |
| v1.1 | Integración Kafka y Saga Orchestration |
| v1.2 | Delivery Service y Notification Service |
| v2.0 | Observabilidad distribuida y resiliencia avanzada |

---

# 12. Métricas de Éxito

| Métrica | Objetivo |
|---|---|
| Reducción tiempo despliegue | -40% |
| Disponibilidad operacional | 99.9% |
| Escalabilidad independiente | 100% |
| Reducción fallos globales | -50% |
| Reducción acoplamiento | -60% |

---

# 13. Riesgos

| Riesgo | Impacto |
|---|---|
| Complejidad distribuida | Alto |
| Eventual consistency | Medio |
| Coordinación de sagas | Alto |
| Gestión de eventos fallidos | Alto |
| Migración híbrida temporal | Medio |
| Dependencia de broker | Alto |

---

# 14. Trazabilidad

| PRD ID | BRD | MRD | FSD |
|---|---|---|---|
| PRD-REQ-001 | BR-001 | MRD-01 | FSD-UC-001 |
| PRD-REQ-002 | BR-002 | MRD-02 | FSD-UC-002 |
| PRD-REQ-003 | BR-003 | MRD-03 | FSD-UC-003 |
| PRD-REQ-004 | BR-004 | MRD-04 | FSD-UC-004 |

---

# 15. Anexos

## Referencias Arquitectónicas

- Arquitectura distribuida basada en microservicios.
- Event-Driven Architecture.
- Saga Orchestration.
- Strangler Fig Migration Pattern.
- Database per Service.

## Referencias Técnicas

- Microservices Patterns — Chris Richardson.
- Clean Architecture — Robert C. Martin.
- Documentación de Apache Kafka.
- Material académico del módulo.

## Diagramas Relacionados

- C4 Context Diagram.
- C4 Container Diagram.
- Workflows distribuidos Mermaid.
- User Journeys Mermaid.

## Artefactos Relacionados

- PRD.md
- FSD.md
- ADR-0001
- ADR-0002
- prompts_mejorados/

## Trade-offs Arquitectónicos

### Kafka vs RabbitMQ

Kafka fue seleccionado debido a:
- alta capacidad de throughput
- persistencia de eventos
- soporte natural para streaming distribuido
- replay de eventos

RabbitMQ fue descartado debido a menor orientación a streaming distribuido y menor capacidad de replay.

### Saga Orchestration vs Choreography

Saga Orchestration fue seleccionada debido a:
- mejor trazabilidad distribuida
- coordinación centralizada
- control explícito de compensaciones
- facilidad operacional en workflows complejos FTGO

Saga Choreography fue descartada debido a:
- complejidad creciente en workflows largos
- menor observabilidad
- acoplamiento implícito por eventos

---

# 16. Registro de Cambios

| Versión | Fecha | Autor | Cambio |
|---|---|---|---|
| v0.1 | 23/05/2026 | Abad Rodriguez| Versión inicial |
| v0.2 | 23/05/2026 |  Abad Rodriguez | Se agregan user stories |
| v0.3 | 23/05/2026 |  Abad Rodriguez | Se agregan NFRs y trazabilidad |
| v1.0 | 23/05/2026 |  Abad Rodriguez | Documento finalizado |

---

# Checklist mínimo

- [x] ≥ 15 user stories con INVEST y Gherkin.
- [x] Priorización MoSCoW + RICE para top-10.
- [x] ≥ 2 user journeys en Mermaid.
- [x] NFRs alto nivel con umbrales.
- [x] Roadmap de versiones.
- [x] Trazabilidad BRD → MRD → PRD → FSD iniciada.
- [ ] Revisión documentada por pares.

---