# Changelog

Cambios realizados a las especificaciones publicadas en SwaggerHub. / Change log for the specifications published on SwaggerHub.

- **DMS-Guide** (`DMS-Guide/openapi.yaml`) → SwaggerHub `openapi-cmos/DMS-ERP`
- **Product-API** (`Product-API/openapi.yaml`) → SwaggerHub `openapi-cmos/CMOS-Clear-ProductAPI`

Las entradas más recientes van primero. / Newest entries first.

---

## DMS-Guide

### 4.0.0

- **OA-3076 — `GET /users`:** el parámetro de query `role` y el campo `role` de la respuesta ahora son `enum` (`ADVISOR`, `TECHNICIAN`, `APPOINTMENTS`, `MANAGER`); los ejemplos usan un solo valor en mayúsculas. La descripción aclara que `role` y `name` son opcionales y se combinan con AND, y que un 404 con `data: []` indica que ningún usuario coincide con los filtros; el ejemplo de respuesta se renombra a `Usuarios`. `mobile` sigue siendo opcional. / The `role` query parameter and the response `role` field are now an `enum` (`ADVISOR`, `TECHNICIAN`, `APPOINTMENTS`, `MANAGER`); examples use a single uppercase value. The description states that `role` and `name` are optional and combined with AND, and that a 404 with `data: []` means no users match the filters; the response example is renamed to `Usuarios`. `mobile` remains optional.
- **OA-3077 — `GET /technicians`:** la descripción y `technicianId` aclaran que el identificador debe ser el mismo que el DMS devuelve en `technicianId` de las órdenes (`GET /orders`, `GET /orders/{orderNumber}`), y que un 404 con `data: []` indica que no hay técnicos. Sin cambio de contrato. / The description and `technicianId` now state that the identifier must match the `technicianId` the DMS returns in repair orders (`GET /orders`, `GET /orders/{orderNumber}`), and that a 404 with `data: []` means no technicians. No contract change.
- **Contrato / Contract:**
  - `GET /operationCodes`: el esquema de respuesta era una copia del de ofertas; ahora cada elemento de `data` es `{operationCode, description, hours}`. / The response schema was a copy of the offers schema; each `data` item is now `{operationCode, description, hours}`.
  - `GET /operationCodes`: el parámetro de query `oeprationCode` se corrige a `operationCode`. / Query parameter `oeprationCode` fixed to `operationCode`.
  - `POST /quotes` y `POST /inspectionItemsQuotes` (respuesta): el campo `avalibility` se renombra a `availability`. / Response field `avalibility` renamed to `availability`.
  - `availability` es `number` (entero o decimal) en todas las solicitudes y respuestas. / `availability` is `number` (integer or decimal) in every request and response.
  - `POST /inspectionItemsQuotes` (respuesta): `quoteId` y `customerId` son `string`, igual que en `POST /quotes`. / `quoteId` and `customerId` are `string`, same as `POST /quotes`.
  - Prioridad de artículos de cotización: valores `Low`, `Med`, `Urgent`, `NA`. / Quote item priority values: `Low`, `Med`, `Urgent`, `NA`.

- **Textos / Texts:** corrección de ortografía, descripciones copiadas que no correspondían al endpoint, contradicciones entre español e inglés; versión bilingüe completa ("Español. / English.") en todas las descripciones.
- **Terminología / Terminology:** "motivo de visita" (no "razón de visita"), "ClearMechanic" (no "CM"), "cliente final" / "final customer", "Estatus", "Placas", "artículo", "software de terceros"; "técnico" y "asesor de servicio" en minúsculas.
- **Estructura / Structure:**
  - Nuevos componentes / New components: `parameters/OrganizationIdHeader`, `responses/JobNotFound`, `responses/TaskNotFound`, `schemas/Appointment`, `schemas/Order`, `schemas/Task`, `schemas/TaskRequest`, `schemas/TaskResult`.
  - Respuestas de error 400/404/500 y esquemas repetidos referenciados con `$ref`. / Repeated 400/404/500 error responses and copied schemas now use `$ref`.
  - `GET /orders/{orderNumber}` documenta ahora `checkin` y `checkout` (opcionales), igual que `GET /orders`. / now documents the optional `checkin` and `checkout` fields, same as `GET /orders`.
- **Enums:** estatus documentados como `enum` (citas, garantías, campañas, prioridad/estatus de artículos de cotización, estatus/acción de trabajos del Planeador de Taller, `approvalStatus` de Puntos de Inspección). Ejemplos ajustados a esos valores.
- **operationId:** `postUnspectionItemsQuotes` → `postInspectionItemsQuotes`; `*EstimateByOrderId` → `*EstimateByOrderNumber`; `getOrderById` / `updateOrderById` → `getOrderByOrderNumber` / `updateOrderByOrderNumber`.
- **Ejemplos / Examples:** valores `string` entre comillas (fechas, identificadores); fecha inválida corregida; ejemplo de `GET /operationCodes` renombrado a "Código de operación".
- **info:** título y descripción en inglés, `license` agregada, `externalDocs` apunta a este archivo (antes un Google Doc); la descripción enlaza a la guía de integraciones (https://oaintegrationdocs.clearmechanic.com/#/es/overview).

### 1.2.5 — 2022-02-11

Se agregan nuevos recursos:

- `GET /inventoryItems` — obtiene el listado de los objetos en el sistema de inventarios de un software de terceros.
- `GET /inventoryItems/{itemId}` — obtiene el detalle de un objeto en el sistema de inventarios de un software de terceros.

### 1.2.4 — 2022-02-01

- `GET, POST, PUT /orders/{orderId}/estimates`
  - Schema: se elimina el parámetro `subItems`; se agregan `jobs`, `parts` y `labors`.
    - `jobs`: arreglo de trabajos; puede o no tener un listado de partes y de manos de obra.
    - `parts`: arreglo de partes.
    - `labors`: arreglo de manos de obra.
  - Example: se ajustan los ejemplos al nuevo schema.
- `GET /customers` — Example/Schema: el campo `clientId` cambia a `customerId`.
- `GET /advisors` — Example/Schema: el campo `advisorId` cambia a `serviceAdvisorId`.

### 1.2.3 — 2022-01-06

Se agrega nuevo recurso: `PUT /orders/{orderId}`.

### 1.2.2 — 2021-12-20

- Schemas: todos los formatos de fecha cambian de `YYYY-MM-DD HH:mm:ss` a `YYYY-MM-DDTHH:mm:ss.000Z`.
- `GET /appointments`
  - Example: el cuerpo de cada elemento del arreglo es el mismo que regresa `GET /appointments/{appointmentId}`.
  - Schema: el cuerpo es el mismo del detalle de una cita; `remarks` ahora se llama `comments`; se quitan `paternalName` y `maternalName` y se agrega `lastName`; `secondaryPhone`, `socialName`, `comments` y `orderTypeId` ya no son requeridos.
- `GET /appointments/{appointmentId}`
  - Example: `remarks` cambia a `comments`.
  - Schema: `remarks` ahora se llama `comments`; se quitan `paternalName` y `maternalName` y se agrega `lastName`; `secondaryPhone`, `socialName`, `comments` y `orderTypeId` ya no son requeridos.
- `GET /appointments/{appointmentId}/jobs`
  - Estructura del endpoint: antes era `GET /jobs?appointmentId=xxx`.
  - Schema: se describen correctamente los campos de la respuesta.
- `GET /orders`
  - Example: cada elemento del arreglo es igual al detalle de una orden.
  - Schema: `insuranceData` es un objeto con la información de la póliza de seguros; `orderNumber` se vuelve requerido.
- `POST /orders`
  - Example: la respuesta es igual a la del `GET /orders`.
  - Schema: se ajusta al ejemplo.
- Estimate — Schema: el campo `orderId` cambia a `orderNumber`.

---

## Product-API

- **OA-2898 — `GET /topixInfo`:** consulta por VIN la fecha de venta y el fin de la garantía `VEHICLE` en JLR TOPIx. Se documentan los parámetros de consulta `vin`, `userid`, `orgId` y `acceptLanguage`. / Look up the sale date and `VEHICLE` warranty end date by VIN in JLR TOPIx. Documents the `vin`, `userid`, `orgId` and `acceptLanguage` query parameters.

### POST /cm/v2/appointments alineado con el código — 2026-12-17

- **Contrato / Contract:** `POST /cm/v2/appointments` documentado según lo que validan open-api y el microservicio de citas. / Documented according to what open-api and the appointments microservice validate.
  - Nuevos campos de solicitud / New request fields: `appointmentOriginId` (GUID, `400` si no existe en el taller / if it does not exist in the workshop), `customReasons[].customReason` y `customReasons[].customReasonDetail` (por nombre / by name).
  - `customReasons[]` ya no documenta `assignedTo`, importes generales ni `estimates` (el servicio los ignora); `appointmentReasons[]` y sus `estimates` ya no documentan `unitCost` ni `availability` (se ignoran). Esquemas nuevos `AppointmentV2EstimateRequest`; `AppointmentReasonRequest` y `CustomReasonRequest` solo los usa este endpoint. / `customReasons[]` no longer documents `assignedTo`, general amounts or `estimates` (ignored by the service); `appointmentReasons[]` and their `estimates` no longer document `unitCost` or `availability` (ignored). New schema `AppointmentV2EstimateRequest`; `AppointmentReasonRequest` and `CustomReasonRequest` are only used by this endpoint.
  - Motivos de visita: `oneOf` cambia a `anyOf` (se pueden enviar ambos); `customReasons` solo sin `appointmentReasons` si el taller tiene activos los motivos personalizables. / Visit reasons: `oneOf` changed to `anyOf` (both can be sent); `customReasons` alone only if the workshop has customizable visit reasons enabled.
  - Límites / Limits: `duration` mínimo 5; `customer.firstName` 1-50, `lastName` máx. 50, `mobile` 7-12, `email` máx. 255; campos de `vehicle` máx. 200 y `year` de 4 dígitos entre 1950 y el año siguiente. / `duration` minimum 5; `customer.firstName` 1-50, `lastName` max 50, `mobile` 7-12, `email` max 255; `vehicle` fields max 200 and `year` 4 digits between 1950 and next year.
  - Reglas documentadas / Documented rules: `appointmentNumber` obligatorio si el taller no numera automáticamente; `startDate` futura, en hora local del taller y en un horario disponible; `technicianId`/`technicianExternalId` solo con "Agendar citas a técnicos"; `sendReminder` solo se devuelve en la respuesta. / `appointmentNumber` required if the workshop does not number automatically; `startDate` in the future, in workshop local time and on an available slot; `technicianId`/`technicianExternalId` only with "Schedule appointments to technicians"; `sendReminder` is only echoed in the response.
  - Respuesta `201` / `201` response: nuevo esquema `PostAppointmentsV2CreatedResponse` (`success`, `message`, `data`). `data` agrega `mobilityOptionId` e importes y `estimates` (con `estimateId`) por motivo; ya no documenta `serviceAdvisor`, `userWhoSchedule` ni `customReasons`, que el servicio no devuelve. `PostAppointmentsV2Response` (usado por `PATCH`) no cambia. / New schema `PostAppointmentsV2CreatedResponse` (`success`, `message`, `data`). `data` adds `mobilityOptionId` and per-reason amounts and `estimates` (with `estimateId`); it no longer documents `serviceAdvisor`, `userWhoSchedule` or `customReasons`, which the service does not return. `PostAppointmentsV2Response` (used by `PATCH`) is unchanged.
  - Nueva respuesta `409`: sin asesor de servicio o técnico disponible en el horario, el enviado ya tiene cita, o `mobilityOptionId` inexistente. / New `409` response: no service advisor or technician available in the slot, the one sent already has an appointment, or `mobilityOptionId` does not exist.
- **Ejemplos / Examples:** `custom_reasons` sin `estimates` y con GUID válido; `with_notes_by_type` con `startDate` en hora local; ejemplo de respuesta `201`. / `custom_reasons` without `estimates` and with a valid GUID; `with_notes_by_type` with a local-time `startDate`; `201` response example.

### OA-3128 — 2026-12-16

- **Contrato / Contract:** (cambio aditivo, no rompe compatibilidad / additive, non-breaking)
  - `POST /cm/v2/appointments`: las razones personalizadas (`customReasons`) se almacenan como razones de cita, igual que en la aplicación web de ClearMechanic, por lo que se les puede asignar un técnico y una cotización. / Custom reasons (`customReasons`) are stored as appointment reasons, the same as in the ClearMechanic web app, so a technician and a quotation can be assigned to them.
  - `AppointmentV2CreatedReason.appointmentReasonId` (string, uuid) de la respuesta `201` se usa en `DELETE /cm/v1/appointments/{appointmentNumber}/appointmentReasons/{appointmentReasonId}`; `AppointmentReasonResponse` y `CustomReasonResponse` también exponen `appointmentReasonId`. / `AppointmentV2CreatedReason.appointmentReasonId` (string, uuid) in the `201` response is used by `DELETE /cm/v1/appointments/{appointmentNumber}/appointmentReasons/{appointmentReasonId}`; `AppointmentReasonResponse` and `CustomReasonResponse` also expose `appointmentReasonId`.
  - `POST /cm/v2/appointments`: los errores del microservicio (`400`, `404`, `500`) se propagan con el cuerpo estándar `{ success: false, message, data: [] }`; se agrega la respuesta `504` cuando el microservicio no responde a tiempo o no está disponible. / Microservice errors (`400`, `404`, `500`) are propagated with the standard body `{ success: false, message, data: [] }`; response `504` is added when the microservice times out or is unreachable.
- **Ejemplos / Examples:** el ejemplo de la respuesta `201` incluye `appointmentReasonId`. / The `201` response example includes `appointmentReasonId`.

### OA-3038 — 2026-12-08

- **Contrato / Contract:**
  - `PATCH /cm/appointments/{appointmentNumber}`: nuevos campos opcionales `mobilityOptionId` (integer, nullable) y `mobilityOptionExternalId` (string, nullable, mínimo 1 y máximo 50 caracteres; se eliminan espacios al inicio y al final). Si se omiten, la opción de movilidad no se modifica; `null` la quita de la cita. `mobilityOptionExternalId` debe ser el `externalId` de `GET /cm/mobilityOptions`. Si se envían ambos, `mobilityOptionId` tiene precedencia. / New optional fields `mobilityOptionId` (integer, nullable) and `mobilityOptionExternalId` (string, nullable, minimum 1 and maximum 50 characters; leading and trailing spaces are removed). If omitted, the mobility option is not changed; `null` removes it from the appointment. `mobilityOptionExternalId` must be the `externalId` from `GET /cm/mobilityOptions`. If both are sent, `mobilityOptionId` takes precedence.
  - `PATCH /cm/appointments/{appointmentNumber}`: se documenta `sendReminder` (boolean). Ahora se envían a CMOS `sendReminder: false` y `withValetService: false` (antes se ignoraban); valores no booleanos se ignoran. / `PATCH /cm/appointments/{appointmentNumber}`: `sendReminder` (boolean) is now documented. `sendReminder: false` and `withValetService: false` are now forwarded to CMOS (previously ignored); non-boolean values are ignored.

### OA-3034 — 2026-12-07

- **Contrato / Contract:** (cambio aditivo, no rompe compatibilidad / additive, non-breaking)
  - `GET /cm/mobilityOptions`: cada elemento de `data` incluye el nuevo campo `externalId` (string, nullable; la clave siempre está presente y es `null` si no hay mapeo configurado): identificador de la opción de movilidad en el catálogo externo del fabricante (OEM), por ejemplo GM OSS. `description` y `externalId` quedan documentados como siempre presentes (pueden ser `null`). / Each `data` item includes the new field `externalId` (string, nullable; the key is always present and `null` when no mapping is configured): identifier of the mobility option in the external OEM catalog, for example GM OSS. `description` and `externalId` are documented as always present (may be `null`).
  - `GET /cm/mobilityOptions`: se documentan la seguridad `Authorization` (Bearer JWT) y las respuestas `401`, `403` y `404`; `workshopId` obligatorio y GUID válido (`400` si falta, está vacío o no es válido); la respuesta no está paginada y un taller sin opciones responde `200` con `data: []`. / The `Authorization` security (Bearer JWT) and the `401`, `403` and `404` responses are documented; `workshopId` is required and must be a valid GUID (`400` if missing, empty or invalid); the response is not paginated and a workshop without options returns `200` with `data: []`.
- **Ejemplos / Examples:** nuevos ejemplos `withExternalId` y `emptyList`; textos bilingües corregidos. / New examples `withExternalId` and `emptyList`; bilingual texts fixed.

### OA-3036 — 2026-12-07

- **Contrato / Contract:**
  - `POST /cm/v2/appointments`: nuevo campo opcional `mobilityOptionExternalId` (string, mínimo 1 y máximo 50 caracteres; se eliminan espacios al inicio y al final; `null` equivale a no enviarlo). Su valor es el `externalId` de `GET /cm/mobilityOptions`. Si se envían `mobilityOptionId` y `mobilityOptionExternalId`, `mobilityOptionId` tiene precedencia. / New optional field `mobilityOptionExternalId` (string, minimum 1 and maximum 50 characters; leading and trailing spaces are removed; `null` is treated as not sent). Its value is the `externalId` from `GET /cm/mobilityOptions`. If both `mobilityOptionId` and `mobilityOptionExternalId` are sent, `mobilityOptionId` takes precedence.
  - `POST /cm/v2/appointments`: `mobilityOptionId` documenta la regla de precedencia. / `mobilityOptionId` documents the precedence rule.
  - Respuesta `201` sin cambios. Cambio no disruptivo. / `201` response unchanged. Non-breaking change.
- **Ejemplos / Examples:** nuevo ejemplo `with_mobility_option_external_id`. / New example `with_mobility_option_external_id`.

### OA-3031 — 2026-12-02

- **Contrato / Contract:**
  - `POST /cm/v2/appointments`: nuevo campo opcional `customer.taxIdentification` (string, nullable, máximo 20 caracteres; se eliminan espacios al inicio y al final). Si se omite no se modifica el dato registrado; una cadena vacía o solo con espacios elimina el valor registrado. / New optional field `customer.taxIdentification` (string, nullable, maximum 20 characters; leading and trailing spaces are removed). If omitted the stored value is not changed; an empty or whitespace-only string removes the stored value.
  - `POST /cm/v2/appointments`: se documenta la respuesta `403`. / `POST /cm/v2/appointments`: the `403` response is now documented.
- **Ejemplos / Examples:** nuevo ejemplo `with_tax_identification`. / New example `with_tax_identification`.

### 4.0.0

- **info:** la descripción enlaza a la guía de integraciones (https://oaintegrationdocs.clearmechanic.com/#/es/overview). / The description links to the integrations guide.
