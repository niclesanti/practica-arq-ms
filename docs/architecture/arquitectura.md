# 🏛️ Arquitectura de RutaExpress — Vista de Componentes y Conectores (C&C)

## 1. Propósito del documento

Este documento registra la **Vista de Componentes y Conectores (C&C)** del
sistema RutaExpress, siguiendo el enfoque de documentación de arquitectura de
software **Views and Beyond (V&B)** (Clements et al.). Su objetivo es dejar
asentada la estructura en tiempo de ejecución del sistema: qué elementos
computacionales existen, qué datos/control fluyen entre ellos y con qué
mecanismos (conectores) se comunican.

Esta vista **no** describe la estructura del código fuente (eso sería una
vista de módulos) ni la asignación física a máquinas/contenedores (eso sería
una vista de asignación/despliegue). Se centra exclusivamente en el
comportamiento en ejecución: componentes con estado y comportamiento propio,
que interactúan a través de conectores (llamadas REST, mensajería
asíncrona, discovery, acceso a datos).

Este archivo se anexa al repositorio junto con el documento de contexto
(`rutaexpress-contexto-historias.md`) como registro de diseño de la etapa de
arquitectura.

---

## 2. Estilo arquitectónico

El sistema combina dos estilos C&C:

| Estilo | Dónde se aplica | Tipo de conector asociado |
|---|---|---|
| **Cliente–Servidor / Solicitud–Respuesta (REST)** | Cliente externo → Gateway → microservicios; `shipment-service` → `fleet-service` (reserva síncrona) | Conector RPC/REST síncrono |
| **Publicación–Suscripción (Pub/Sub)** | `shipment-service` (publicador) → RabbitMQ → `fleet-service` (suscriptor) | Conector de eventos asíncrono |
| **Registro y Descubrimiento (Service Discovery)** | Gateway y microservicios ↔ Eureka Server | Conector de registro/consulta |
| **Acceso a datos (Spring Data JPA)** | Cada microservicio ↔ su propia base de datos | Conector de persistencia (ORM) |

Cada microservicio mantiene su **propia base de datos relacional**
(patrón *Database per Service*): `fleet-service` usa **PostgreSQL** y
`shipment-service` usa **MySQL**. No existen accesos cruzados a bases de
datos ajenas: toda comunicación entre servicios pasa por conectores REST o
por eventos de RabbitMQ.

---

## 3. Diagrama de contexto

Vista de más alto nivel: el sistema como una caja negra y sus actores
externos.

```plantuml
@startuml Contexto_RutaExpress
title Diagrama de Contexto — Sistema RutaExpress

skinparam actorStyle awesome
skinparam componentStyle rectangle

actor "Agente Comercial" as Agente
actor "Encargado de Flota" as Encargado

rectangle "Sistema RutaExpress" as Sistema {
  component "API Gateway\n(punto de entrada único)" as GW
}

Agente --> GW : HTTP/REST\n(gestión de clientes y envíos)
Encargado --> GW : HTTP/REST\n(gestión de vehículos y conductores)

note bottom of Sistema
  El sistema expone un único punto de entrada
  (API Gateway). Los detalles internos
  (microservicios, broker, bases de datos)
  se muestran en la Presentación Primaria (sección 4).
end note

@enduml
```

---

## 4. Presentación primaria (diagrama principal C&C)

Este es el diagrama central de la vista: muestra los **componentes en tiempo
de ejecución**, sus **puertos/interfaces**, y los **conectores** que los
vinculan.

```plantuml
@startuml CC_RutaExpress_PresentacionPrimaria
title Vista de Componentes y Conectores — RutaExpress (Presentación Primaria)

skinparam componentStyle rectangle
skinparam defaultTextAlignment center
skinparam wrapWidth 170
skinparam nodesep 60
skinparam ranksep 60

actor "Agente Comercial" as Agente
actor "Encargado de Flota" as Encargado

component "API Gateway\n<<Spring Cloud Gateway>>" as Gateway

component "fleet-service\n<<Spring Boot>>" as FleetMS
component "shipment-service\n<<Spring Boot>>" as ShipmentMS

interface "IFleetAPI" as IFleetAPI
interface "IShipmentAPI" as IShipmentAPI

component "Eureka Server\n<<Service Registry>>" as Eureka
queue "RabbitMQ Broker\n<<Message Broker>>\nExchange: envios.exchange" as RabbitMQ

database "PostgreSQL\nfleet_db" as PostgresDB
database "MySQL\nshipment_db" as MySQLDB

' ==================== ACTORES -> GATEWAY ====================
Agente --> Gateway : conector REST\n(HTTP síncrono)
Encargado --> Gateway : conector REST\n(HTTP síncrono)

' ==================== GATEWAY -> SERVICIOS ====================
FleetMS -- IFleetAPI
ShipmentMS -- IShipmentAPI

Gateway ..> IFleetAPI : conector REST enrutado\n(HTTP, ruta /api/flota/**)
Gateway ..> IShipmentAPI : conector REST enrutado\n(HTTP, ruta /api/envios/**, /api/clientes/**)

' ==================== COMUNICACIÓN SÍNCRONA ENTRE SERVICIOS ====================
ShipmentMS ..> IFleetAPI : conector REST síncrono\n(consulta y reserva de recursos)

' ==================== DISCOVERY ====================
Gateway ..> Eureka : conector de descubrimiento
FleetMS ..> Eureka : conector de registro
ShipmentMS ..> Eureka : conector de registro

' ==================== ASÍNCRONO (Pub/Sub) ====================
ShipmentMS --> RabbitMQ : conector AMQP (publish)\nEnvioEntregado / EnvioCancelado
RabbitMQ --> FleetMS : conector AMQP (subscribe/deliver)\ncola: fleet.envios.queue

' ==================== PERSISTENCIA ====================
FleetMS --> PostgresDB : conector de persistencia\n(Spring Data JPA)
ShipmentMS --> MySQLDB : conector de persistencia\n(Spring Data JPA)

@enduml
```

**Notas de lectura del diagrama:**
- Cada microservicio se representa como **un único componente** a nivel de
  granularidad de esta vista (internamente contiene sus propias capas de
  controlador, lógica de negocio y persistencia, detalladas en la sección
  6 mediante diagramas de comportamiento).
- Líneas **continuas** (`-->`): flujo de datos hacia un componente de
  infraestructura (base de datos o broker).
- Líneas **punteadas** (`..>`): conectores remotos resueltos en tiempo de
  ejecución (llamadas REST vía discovery, registro contra Eureka).
- El conector `ShipmentMS ..> IFleetAPI` representa la llamada síncrona de
  `shipment-service` hacia `fleet-service` para reservar recursos; en la
  implementación real esta llamada se resuelve indirectamente a través del
  Gateway/Eureka, pero se dibuja directa para no sobrecargar el diagrama.
- El acceso a bases de datos se realiza mediante **Spring Data JPA** en
  ambos microservicios (no acceso JDBC crudo).

---

## 5. Catálogo de elementos

### 5.1 Componentes

| Componente | Tipo | Responsabilidad | Tecnología |
|---|---|---|---|
| **API Gateway** | Componente de borde (edge) | Punto de entrada único; enruta requests HTTP entrantes hacia el microservicio correspondiente, resolviendo la ubicación de instancias vía Eureka | Spring Cloud Gateway |
| **Eureka Server** | Componente de infraestructura (registro) | Mantiene el registro de instancias activas de cada microservicio y permite su descubrimiento dinámico | Spring Cloud Netflix Eureka |
| **RabbitMQ Broker** | Componente de infraestructura (mensajería) | Enruta y almacena temporalmente los eventos de dominio (`EnvioEntregado`, `EnvioCancelado`) publicados por `shipment-service` hasta que `fleet-service` los consume | RabbitMQ (exchange + colas) |
| **shipment-service** | Componente de aplicación (microservicio) | Gestiona clientes, paquetes y envíos. Expone `IShipmentAPI`, consume `IFleetAPI` para reservar recursos de forma síncrona y publica eventos de dominio al finalizar/cancelar un envío. Internamente organiza su lógica en capas de controlador REST, servicio de aplicación y repositorio (Spring Data JPA), no expuestas como componentes separados en esta vista | Spring Boot + Spring Data JPA + Spring AMQP |
| **fleet-service** | Componente de aplicación (microservicio) | Gestiona vehículos, conductores y su disponibilidad. Expone `IFleetAPI` para consulta/reserva síncrona y se suscribe a los eventos de RabbitMQ para liberar recursos de forma asíncrona e idempotente. Internamente organiza su lógica en capas de controlador REST, servicio de aplicación y repositorio (Spring Data JPA), no expuestas como componentes separados en esta vista | Spring Boot + Spring Data JPA + Spring AMQP |
| **MySQL (shipment_db)** | Componente de datos | Almacenamiento relacional propio de `shipment-service` | MySQL |
| **PostgreSQL (fleet_db)** | Componente de datos | Almacenamiento relacional propio de `fleet-service` | PostgreSQL |

> **Nota sobre el nivel de granularidad:** esta vista documenta cada
> microservicio como un único componente en tiempo de ejecución, ya que a
> nivel de C&C lo relevante es *qué proceso conversa con qué otro proceso y
> mediante qué conector*. La descomposición interna de cada microservicio
> (controlador → servicio → repositorio) corresponde a la **vista de
> módulos** y se ilustra únicamente a nivel de comportamiento en los
> diagramas de secuencia de la sección 6.

### 5.2 Conectores

| Conector | Tipo / Estilo | Participantes | Protocolo / Formato | Comportamiento |
|---|---|---|---|---|
| **C1 — REST externo** | Solicitud-Respuesta síncrono | Actores externos ↔ API Gateway | HTTP/JSON | El actor bloquea hasta recibir respuesta (2xx/4xx/5xx) |
| **C2 — REST enrutado** | Solicitud-Respuesta síncrono | API Gateway ↔ `IShipmentAPI` / `IFleetAPI` | HTTP/JSON | El Gateway reenvía el request al servicio resuelto vía Eureka y devuelve la respuesta tal cual |
| **C3 — Reserva síncrona entre servicios** | Solicitud-Respuesta síncrono (RPC sobre REST) | `shipment-service` → `IFleetAPI` (fleet-service) | HTTP/JSON | `shipment-service` bloquea esperando confirmación de disponibilidad/reserva antes de persistir el envío como `ASIGNADO` |
| **C4 — Descubrimiento/registro** | Registro y consulta (discovery) | API Gateway, `fleet-service`, `shipment-service` ↔ Eureka Server | HTTP (protocolo Eureka REST interno) | Los servicios se registran periódicamente (heartbeat); el Gateway consulta la tabla de instancias activas para enrutar |
| **C5 — Persistencia (fleet)** | Acceso a datos (ORM) | `fleet-service` ↔ PostgreSQL | Spring Data JPA / SQL | Operaciones CRUD y actualización atómica de estado (`DISPONIBLE`/`EN_RUTA`/`MANTENIMIENTO`) a través de repositorios JPA |
| **C6 — Persistencia (shipment)** | Acceso a datos (ORM) | `shipment-service` ↔ MySQL | Spring Data JPA / SQL | Operaciones CRUD sobre `Cliente`, `Paquete`, `Envio` a través de repositorios JPA |
| **C7 — Publicación de eventos** | Publicación (fire-and-forget) | `shipment-service` → RabbitMQ Broker | AMQP/JSON | `shipment-service` publica el evento y continúa sin esperar que `fleet-service` lo procese |
| **C8 — Entrega/consumo de eventos** | Suscripción (push asíncrono) | RabbitMQ Broker → `fleet-service` | AMQP/JSON | RabbitMQ entrega el mensaje a la cola suscrita; `fleet-service` procesa de forma idempotente y hace `ack` |

### 5.3 Interfaces

| Interfaz | Provista por | Consumida por | Operaciones principales |
|---|---|---|---|
| **IShipmentAPI** | `shipment-service` | API Gateway | `POST /clientes`, `POST /envios`, `GET /envios`, `GET /envios/{id}`, `PUT /envios/{id}/entregar`, `PUT /envios/{id}/cancelar` |
| **IFleetAPI** | `fleet-service` | API Gateway, `shipment-service` (conector C3) | `POST /vehiculos`, `POST /conductores`, `GET /flota/disponibles?estado=DISPONIBLE`, `POST /flota/reservar`, `PUT /vehiculos/{id}/estado`, `PUT /conductores/{id}/estado` |
| **IEurekaRegistry** | Eureka Server | API Gateway, `fleet-service`, `shipment-service` | `register`, `renew (heartbeat)`, `getInstances(serviceName)` |
| **IEnvioEvents** | RabbitMQ Broker (exchange `envios.exchange`) | `shipment-service` (produce), `fleet-service` (consume) | Mensajes de tipo `EnvioEntregado { envioId, vehiculoId, conductorId }`, `EnvioCancelado { envioId, vehiculoId, conductorId }` |

---

## 6. Comportamiento — Escenarios clave

Complementando la vista estática, se documentan los dos flujos de
interacción más relevantes entre conectores (sección "Behavior" sugerida
por V&B para vistas C&C).

### 6.1 Escenario síncrono: creación de un envío con reserva de recursos

```plantuml
@startuml Secuencia_FlujoSincrono
title Comportamiento — Flujo síncrono: creación de envío (HU-M02 / HU-F03 / HU-F04)

actor "Agente Comercial" as Agente
participant "API Gateway" as GW
participant "shipment-service" as SM
participant "fleet-service" as FM
database "PostgreSQL\n(fleet_db)" as PG
database "MySQL\n(shipment_db)" as MY

Agente -> GW : POST /api/envios
GW -> SM : POST /envios (enrutado vía Eureka)
SM -> FM : POST /flota/reservar (REST síncrono, IFleetAPI)
FM -> PG : UPDATE estado = EN_RUTA\n(Spring Data JPA)

alt Hay recursos disponibles
    FM --> SM : 200 OK (vehiculoId, conductorId)
    SM -> MY : INSERT envio (estado = ASIGNADO)\n(Spring Data JPA)
else No hay recursos disponibles
    FM --> SM : 409 Conflict
    SM -> MY : INSERT envio (estado = PENDIENTE)\n(Spring Data JPA)
end

SM --> GW : 201 Created (envio)
GW --> Agente : 201 Created (envio)

@enduml
```

> Internamente, cada mensaje recibido por `shipment-service` y
> `fleet-service` es procesado por sus respectivas capas de controlador,
> servicio de aplicación y repositorio (no desglosadas aquí para mantener
> el foco en la interacción entre procesos).

### 6.2 Escenario asíncrono: entrega/cancelación y liberación de recursos

```plantuml
@startuml Secuencia_FlujoAsincrono
title Comportamiento — Flujo asíncrono: entrega/cancelación (HU-M05 / HU-M06 / HU-F06)

actor "Agente Comercial" as Agente
participant "API Gateway" as GW
participant "shipment-service" as SM
queue "RabbitMQ\n(envios.exchange)" as MQ
participant "fleet-service" as FM
database "MySQL\n(shipment_db)" as MY
database "PostgreSQL\n(fleet_db)" as PG

Agente -> GW : PUT /api/envios/{id}/entregar
GW -> SM : PUT /envios/{id}/entregar (enrutado)
SM -> MY : UPDATE envio SET estado = ENTREGADO\n(Spring Data JPA)
SM -> MQ : publish EnvioEntregado\n{envioId, vehiculoId, conductorId}
SM --> GW : 200 OK
GW --> Agente : 200 OK

note over SM, MQ
  shipment-service NO espera respuesta
  de fleet-service para completar
  esta operación (desacoplamiento).
end note

MQ -> FM : deliver EnvioEntregado (async)
FM -> PG : UPDATE vehiculo/conductor SET estado = DISPONIBLE\n(Spring Data JPA)
FM --> MQ : ack (mensaje procesado)

@enduml
```

---

## 7. Fundamento de las decisiones (rationale)

| Decisión | Justificación |
|---|---|
| **API Gateway como único punto de entrada** | Evita que los clientes externos conozcan la topología interna (URLs/puertos de cada microservicio); centraliza el enrutamiento y facilita agregar cross-cutting concerns a futuro (rate limiting, logging, etc.), sin acoplar a los servicios de negocio entre sí. |
| **Eureka para service discovery** | Las instancias de los microservicios pueden escalar o reiniciarse con IP/puerto cambiante; el registro dinámico evita hardcodear ubicaciones tanto en el Gateway como en la llamada síncrona `shipment-service → fleet-service`. |
| **Conector síncrono (REST) para la reserva de flota** | La reserva de vehículo/conductor debe confirmarse *en el momento* en que se crea el envío (HU-M02/HU-F04): se necesita una respuesta inmediata de éxito/fallo para decidir el estado del envío, por lo que un conector de solicitud-respuesta es el adecuado (no tendría sentido un conector asíncrono aquí). |
| **Conector asíncrono (Pub/Sub vía RabbitMQ) para liberar recursos** | Marcar un envío como entregado/cancelado no necesita bloquear al usuario esperando que `fleet-service` actualice su estado (HU-M05/HU-M06/HU-F06); desacoplar esta actualización mejora la disponibilidad percibida y tolera caídas temporales de `fleet-service` sin afectar a `shipment-service`. |
| **Database per Service (PostgreSQL / MySQL)** | Cada microservicio es dueño exclusivo de su esquema; ningún otro componente accede directamente a una base de datos ajena. Esto preserva el encapsulamiento y permite evolucionar cada modelo de datos de forma independiente. El uso de motores distintos (Postgres vs MySQL) es intencional para reforzar que la única forma de comunicación entre servicios es a través de sus interfaces (REST/eventos), nunca por la base de datos. |
| **Idempotencia en el Event Listener** | RabbitMQ puede reentregar un mensaje (at-least-once delivery); el listener de `fleet-service` debe tolerar procesar el mismo evento más de una vez sin duplicar la liberación de recursos (HU-F06). |
| **Sin Saga/Outbox (fuera de alcance)** | Se documenta explícitamente que no se implementan patrones avanzados de consistencia distribuida; se acepta una consistencia eventual simple resuelta con pub/sub directo, acorde al alcance definido en el contexto del proyecto. |

---

## 8. Guía de variabilidad (breve)

- El cliente REST interno que usa `shipment-service` para invocar a
  `fleet-service` podría implementarse con Feign, WebClient o
  RestTemplate; el conector C3 (REST síncrono) se mantiene igual
  independientemente de la librería elegida, ya que es un detalle interno
  del microservicio y no afecta esta vista.
- Podrían existir **múltiples instancias** de `fleet-service` y
  `shipment-service` registradas en Eureka (escalado horizontal); el
  Gateway y el conector de discovery (C4) ya contemplan la resolución
  dinámica de instancias, por lo que no requieren cambios.
- El exchange de RabbitMQ podría configurarse como *topic exchange* si en
  el futuro se agregan más tipos de eventos de envío; el contrato de los
  conectores C7/C8 no se ve afectado mientras se mantenga el mismo formato
  de mensaje.

---

## 9. Relación con otras vistas (fuera de alcance de este documento)

Este documento cubre únicamente la **vista C&C**. Quedan pendientes para
etapas posteriores (no incluidas acá, a propósito):

- **Vista de módulos** (paquetes/clases de cada microservicio: entidades,
  DTOs, repositorios, servicios, controladores).
- **Vista de asignación/despliegue** (contenedores, orquestación,
  variables de entorno, puertos físicos).
- **Contratos formales de API** (OpenAPI/Swagger) y **contratos de eventos**
  (esquema JSON detallado de cada mensaje de RabbitMQ).

---

## 10. Cómo visualizar los diagramas

Cada bloque de código PlantUML (delimitado por `@startuml` / `@enduml`) es
independiente y puede pegarse tal cual en [PlantText](https://www.planttext.com/)
u otra herramienta compatible con PlantUML para generar la imagen
correspondiente.

## 11. Referencias

- Clements, P., Bachmann, F., Bass, L., et al. *Documenting Software
  Architectures: Views and Beyond*, 2nd Edition.
- Contexto e historias de usuario: `rutaexpress-contexto-historias.md`
  (documento anexo en este mismo repositorio).
