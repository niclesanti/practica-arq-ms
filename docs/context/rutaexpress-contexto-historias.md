# 🚚 RutaExpress — Sistema de Gestión de Envíos y Flota

## 📖 Contexto

Es 2026. **RutaExpress** es una empresa de logística que en los últimos dos
años pasó de operar en una sola ciudad a hacer envíos entre varias ciudades
de la región. Transportan paquetes y encomiendas para comercios y clientes
particulares, usando una flota propia de camionetas/camiones y conductores
contratados.

Ese crecimiento hizo colapsar la forma en que operaban hasta ahora: todo se
coordinaba con planillas de Excel compartidas y grupos de WhatsApp entre las
oficinas de despacho. Esto generó problemas recurrentes:

- Dos pedidos distintos terminan asignados al **mismo vehículo** el mismo
  día, porque la planilla no se actualiza a tiempo.
- Conductores que están de **franco/licencia** son asignados igual a un
  nuevo envío porque nadie lo marcó en la planilla.
- Nadie tiene visibilidad en tiempo real de qué vehículos y conductores
  están disponibles para tomar un nuevo pedido.
- Cuando un envío se entrega o se cancela, muchas veces se tarda en
  actualizar el estado del vehículo/conductor, y quedan marcados como
  "ocupados" aunque ya volvieron a la base.

La empresa te contrata como **Backend Developer** para construir la primera
versión del sistema que digitalice esta operación. Se decidió dividir el
sistema en **dos microservicios independientes**, cada uno dueño de su
propia base de datos relacional, comunicados entre sí de dos formas:

- **Síncrona (REST):** cuando se crea un envío, se necesita confirmar *en el
  momento* si hay un vehículo y un conductor disponibles.
- **Asíncrona (eventos vía RabbitMQ):** cuando un envío se entrega o se
  cancela, la flota debe liberarse, pero esto no necesita bloquear al
  usuario esperando una respuesta inmediata: es un evento que
  "eventualmente" se procesa.

## 🎯 Objetivo del proyecto

Usar este contexto como base para practicar, de punta a punta:

1. Diseño de arquitectura de microservicios (2 servicios, cada uno con su
   propia base de datos relacional — patrón *Database per Service*).
2. Diseño de estructuras de datos / modelo entidad-relación de cada
   servicio.
3. Diseño de diagramas de clases (entidades, DTOs, servicios,
   controladores).
4. Construcción de APIs REST con Spring Boot.
5. Comunicación **síncrona** entre microservicios (un servicio consume la
   API REST del otro).
6. Comunicación **asíncrona** mediante RabbitMQ (un servicio publica
   eventos, el otro los consume y actualiza su propio estado).

## 🏗️ Arquitectura general (vista rápida)

```
┌───────────────────────┐        REST síncrono         ┌───────────────────────┐
│                       │  ── consulta / reserva ────▶  │                       │
│    shipment-service     │                                │     fleet-service      │
│  (envíos, clientes,     │                                │  (vehículos,           │
│      paquetes)           │  ◀── evento RabbitMQ ────────  │   conductores)          │
│                       │   EnvioEntregado /               │                       │
│  [BD relacional propia] │   EnvioCancelado                 │  [BD relacional propia] │
└───────────────────────┘                                └───────────────────────┘
```

| | **fleet-service** | **shipment-service** |
|---|---|---|
| Responsabilidad | Gestionar vehículos, conductores y su disponibilidad | Gestionar clientes, paquetes y envíos |
| Base de datos | Relacional propia (ej. PostgreSQL/MySQL) | Relacional propia (ej. PostgreSQL/MySQL) |
| Expone | API REST de consulta y reserva de recursos | API REST de envíos/clientes |
| Consume | Eventos de RabbitMQ (envío entregado/cancelado) | API REST de fleet-service (síncrono) |
| Publica | — | Eventos a RabbitMQ |

## 🚐 Microservicio 1: `fleet-service`

Administra el inventario de vehículos y conductores, y su disponibilidad.

**Entidades candidatas** (a modelar en detalle en la siguiente etapa):
- **Vehículo**: identificador, patente, tipo (camioneta, camión chico,
  camión grande), capacidad de carga, estado (`DISPONIBLE`, `EN_RUTA`,
  `MANTENIMIENTO`).
- **Conductor**: identificador, nombre, tipo de licencia, estado
  (`DISPONIBLE`, `EN_RUTA`, `FRANCO`).

## 📦 Microservicio 2: `shipment-service`

Es la puerta de entrada del negocio: acá se registran clientes y se crean
envíos con su paquete asociado.

**Entidades candidatas** (a modelar en detalle en la siguiente etapa):
- **Cliente**: identificador, nombre/razón social, ciudad, contacto.
- **Paquete**: identificador, descripción, peso, tipo (estándar, frágil,
  refrigerado), envío asociado.
- **Envío**: identificador, cliente, ciudad de origen, ciudad de destino,
  estado (`PENDIENTE`, `ASIGNADO`, `EN_RUTA`, `ENTREGADO`, `CANCELADO`),
  vehículo asignado, conductor asignado, fechas.

## 🔗 Integración entre microservicios

### Flujo síncrono — Reserva de recursos al crear un envío
1. El usuario crea un envío en `shipment-service` (origen, destino, cliente,
   paquete).
2. Antes de confirmarlo, `shipment-service` llama **sincrónicamente** a la
   API REST de `fleet-service` para consultar/reservar un vehículo y un
   conductor disponibles.
3. Si `fleet-service` responde que hay recursos disponibles,
   `shipment-service` guarda el envío como `ASIGNADO` con el vehículo/
   conductor reservados.
4. Si no hay disponibilidad, el envío queda como `PENDIENTE` (o se rechaza,
   a definir en la etapa de diseño de API).

### Flujo asíncrono — Liberación de recursos al entregar/cancelar
1. Un operador marca un envío como `ENTREGADO` o `CANCELADO` en
   `shipment-service`.
2. `shipment-service` **publica un evento** (`EnvioEntregado` /
   `EnvioCancelado`) a RabbitMQ, con el id del vehículo y el conductor
   involucrados.
3. `fleet-service` está **suscripto** a esos eventos y, al recibirlos,
   actualiza el estado del vehículo y el conductor a `DISPONIBLE`, sin que
   `shipment-service` tenga que esperar esa respuesta.

---

## 📋 Historias de Usuario

### `fleet-service`

**HU-F01 — Registrar un vehículo**
Como *encargado de flota*, quiero registrar un nuevo vehículo con sus datos
básicos, para tener el inventario de vehículos disponible para
asignaciones.
- Se debe poder guardar patente, tipo, capacidad y estado inicial
  (`DISPONIBLE`).
- No se permiten vehículos duplicados por patente.

**HU-F02 — Registrar un conductor**
Como *encargado de flota*, quiero registrar un nuevo conductor con su tipo de
licencia, para poder asignarlo luego a envíos.
- Estado inicial por defecto: `DISPONIBLE`.

**HU-F03 — Consultar disponibilidad de vehículos y conductores**
Como *sistema de envíos (shipment-service)*, quiero consultar qué vehículos
y conductores están `DISPONIBLE`, para poder asignarlos a un nuevo envío.
- Debe poder filtrarse al menos por estado.
- Es la operación que `shipment-service` invoca de forma síncrona.

**HU-F04 — Reservar vehículo y conductor**
Como *sistema de envíos (shipment-service)*, quiero reservar un vehículo y
un conductor específicos de forma atómica, para evitar que dos envíos tomen
el mismo recurso al mismo tiempo.
- Si el recurso ya no está disponible al momento de reservar, la operación
  debe fallar de forma controlada (respuesta de error clara).
- Al reservar, el estado pasa a `EN_RUTA`.

**HU-F05 — Actualizar manualmente el estado de un vehículo o conductor**
Como *encargado de flota*, quiero poder marcar un vehículo en
`MANTENIMIENTO` o un conductor en `FRANCO`, para reflejar situaciones que no
dependen de un envío activo.

**HU-F06 — Liberar recursos por evento asíncrono**
Como *fleet-service*, quiero suscribirme a los eventos `EnvioEntregado` y
`EnvioCancelado` publicados por `shipment-service`, para actualizar
automáticamente el estado del vehículo y el conductor involucrados a
`DISPONIBLE`.
- No debe requerir intervención manual del operador.
- Debe ser tolerante a mensajes duplicados (idempotencia deseable).

---

### `shipment-service`

**HU-M01 — Registrar un cliente**
Como *agente comercial*, quiero registrar los datos de un cliente (nombre,
ciudad, contacto), para poder asociarle envíos.

**HU-M02 — Crear un envío**
Como *agente comercial*, quiero crear un envío indicando cliente, ciudad de
origen, ciudad de destino y datos del paquete, para iniciar un nuevo
servicio de transporte.
- Al crearlo, el sistema debe consultar/reservar de forma síncrona un
  vehículo y un conductor disponibles en `fleet-service`.
- Si hay recursos disponibles, el envío queda `ASIGNADO` con vehículo y
  conductor.
- Si no hay recursos disponibles, el envío no se confirma como asignado
  (queda `PENDIENTE` o se informa el rechazo, a definir en el diseño de
  API).

**HU-M03 — Consultar listado de envíos**
Como *agente comercial*, quiero listar los envíos filtrando por estado
(`PENDIENTE`, `ASIGNADO`, `EN_RUTA`, `ENTREGADO`, `CANCELADO`), para hacer
seguimiento operativo.

**HU-M04 — Consultar el detalle de un envío**
Como *agente comercial*, quiero ver el detalle completo de un envío
(cliente, paquete, vehículo y conductor asignados, estado), para responder
consultas de los clientes.

**HU-M05 — Marcar un envío como entregado**
Como *agente comercial*, quiero marcar un envío como `ENTREGADO` cuando el
paquete llegó a destino, para cerrar el ciclo del envío.
- Esta acción debe publicar un evento `EnvioEntregado` a RabbitMQ con el id
  del vehículo y el conductor, para que se liberen en `fleet-service`.

**HU-M06 — Cancelar un envío**
Como *agente comercial*, quiero cancelar un envío antes de que se entregue
(por ejemplo, el cliente se arrepiente), para liberar los recursos
reservados.
- Esta acción debe publicar un evento `EnvioCancelado` a RabbitMQ con el id
  del vehículo y el conductor, para que se liberen en `fleet-service`.

---

### Historias de integración (arquitectura)

**HU-I01 — Comunicación síncrona entre servicios**
Como *arquitecto del sistema*, quiero que `shipment-service` consulte y
reserve recursos en `fleet-service` mediante llamadas REST síncronas al
crear un envío, para garantizar que la asignación se confirme en el momento
en que el cliente lo solicita.

**HU-I02 — Comunicación asíncrona entre servicios**
Como *arquitecto del sistema*, quiero que `shipment-service` publique
eventos de dominio (`EnvioEntregado`, `EnvioCancelado`) a un broker
RabbitMQ, y que `fleet-service` los consuma de forma independiente, para
desacoplar la liberación de recursos del flujo principal de negocio y no
bloquear al usuario esperando esa actualización.

---

## ⚙️ Consideraciones técnicas

- Ambos microservicios: **Spring Boot** + Spring Data JPA.
- Cada microservicio con su **propia base de datos relacional** (patrón
  *Database per Service*) — ej. PostgreSQL o MySQL.
- **RabbitMQ** como broker de mensajería (exchange + colas para los eventos
  de envío).
- Comunicación síncrona vía **RestTemplate**, **WebClient** o **OpenFeign**
  (a elección en la etapa de implementación).
- Cada servicio expone su propia API REST (documentable luego con
  OpenAPI/Swagger).

## 🚫 Fuera de alcance (a propósito, para mantenerlo simple)

- Autenticación / autorización.
- Frontend / UI.
- Pagos o facturación.
- Tracking GPS en tiempo real.
- Orquestación con Kubernetes.
- Patrones de consistencia distribuida avanzados (Saga, Outbox) — se resuelve
  con un pub/sub simple.

## 🧭 Próximos pasos sugeridos

1. Diseñar el modelo de datos (entidades, atributos, relaciones) de cada
   microservicio a partir de las historias de usuario.
2. Diseñar los diagramas de clases (entidades, DTOs, repositorios,
   servicios, controladores).
3. Definir los contratos de API REST (endpoints, verbos, request/response).
4. Definir el contrato de los eventos de RabbitMQ (nombre, payload,
   exchange, colas).
5. Implementar `fleet-service` y `shipment-service`.
