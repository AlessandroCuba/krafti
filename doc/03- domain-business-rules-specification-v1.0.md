# Domain & Business Rules Specification

**Versión:** 1.0  
**Estado:** Borrador para validación  
**Stack objetivo:** Laravel 13 / PHP / PostgreSQL 16 / Redis 7 / Livewire 3 / PWA  
**Última actualización:** 2026-08-29

---

## 1. Propósito

Este documento define el modelo de dominio y las reglas de negocio de una plataforma de gestión orientada a autónomos, artesanos y pequeñas empresas de servicios técnicos.

El objetivo es establecer una base funcional y arquitectónica suficientemente precisa para posteriormente diseñar:

- modelo de datos PostgreSQL;
- modelos Eloquent;
- casos de uso y Actions;
- Policies y autorización;
- componentes Livewire;
- API de sincronización;
- procesos asíncronos;
- pruebas automatizadas.

El documento evita definir detalles de implementación que no sean necesarios para expresar las reglas de negocio.

---

# 2. Alcance

La plataforma contempla inicialmente:

1. Gestión de empresas.
2. Usuarios y permisos.
3. Gestión de clientes.
4. Gestión de trabajos.
5. Gestión de visitas.
6. Gestión de fotografías.
7. Gestión de ofertas.
8. Agenda y disponibilidad.
9. Facturas comerciales.
10. Registro de pagos.
11. Resumen de ingresos.
12. Proveedores y partners.
13. Notificaciones.
14. Internacionalización.
15. Funcionamiento offline-first.
16. Sincronización de datos.
17. Integración básica con WhatsApp.
18. PWA.

La facturación fiscal/legal y las pasarelas de pago quedan fuera del alcance inicial y se prepararán para futuras versiones.

---

# 3. Principios del dominio

## 3.1 Aislamiento por empresa

Una empresa constituye el límite lógico de aislamiento de los datos.

Todas las entidades de negocio pertenecientes a una empresa deberán poder determinar inequívocamente a qué empresa pertenecen.

Conceptualmente:

```text
Company
 ├── Users
 ├── Customers
 ├── Jobs
 ├── Quotes
 ├── Visits
 ├── Invoices
 ├── Payments
 ├── Suppliers
 └── Settings
```

Una empresa no puede acceder a los datos de otra empresa.

---

## 3.2 Autónomo y pequeñas empresas

El sistema debe funcionar correctamente para:

- un autónomo que trabaja individualmente;
- una pequeña empresa con varios usuarios/profesionales.

La arquitectura no debe asumir que siempre existe un único usuario.

---

## 3.3 Separación entre usuario y profesional

Un usuario representa una identidad que puede acceder al sistema.

Un profesional representa una persona que puede ser responsable de realizar trabajos y ocupar una franja de agenda.

En una primera implementación ambos conceptos pueden estar relacionados directamente, pero el dominio no debe impedir que posteriormente exista una separación más completa.

---

# 4. Modelo de dominio

## 4.1 Entidades principales

```text
Company
User
Role
Permission

Customer
Job
Visit
JobPhoto

Quote
QuoteVersion
QuoteHistory

WorkingSchedule
Vacation
Holiday

Invoice
Payment

Supplier

Notification

SyncOperation
Conflict
```

---

# 5. Company

Representa la empresa o actividad profesional propietaria de los datos.

## Relaciones

```text
Company
 ├── hasMany Users
 ├── hasMany Customers
 ├── hasMany Jobs
 ├── hasMany Quotes
 ├── hasMany Visits
 ├── hasMany Invoices
 ├── hasMany Payments
 ├── hasMany Suppliers
 └── hasOne Settings
```

## Reglas

1. Una empresa es propietaria de todos sus datos.
2. Los usuarios solamente pueden acceder a datos autorizados de su empresa.
3. Una empresa puede tener uno o varios usuarios.
4. Una empresa puede tener uno o varios profesionales.

---

# 6. User, Role y Permission

El sistema dispondrá de autenticación y autorización basada en roles/permisos.

Los roles concretos deberán definirse en la especificación de autorización.

Como mínimo, el modelo debe permitir distinguir:

```text
Owner
Administrator
Employee
```

Estos nombres son una propuesta inicial y deben validarse antes de implementarlos como roles definitivos.

## Reglas

1. Un usuario pertenece a una empresa.
2. Un usuario puede tener uno o varios roles si el modelo final lo requiere.
3. Los permisos deben controlar las operaciones sensibles.
4. La autorización nunca debe depender únicamente de la interfaz Livewire.
5. Las operaciones críticas deben estar protegidas mediante Policies/Authorization.

---

# 7. Customer

Representa al cliente de la empresa.

## Tipos

Inicialmente se contemplan:

```text
PERSON
COMPANY
```

## Relaciones

```text
Customer
 ├── hasMany Jobs
 ├── hasMany Quotes
 └── hasMany Invoices
```

## Reglas

1. Un cliente puede tener múltiples trabajos.
2. Un cliente puede tener múltiples ofertas.
3. Un cliente puede tener múltiples facturas.
4. El historial del cliente debe permitir consultar su actividad.
5. Los datos de un cliente pertenecen exclusivamente a su empresa.

---

# 8. Historial del cliente

El historial debe permitir reconstruir la relación comercial y operativa con el cliente.

Debe poder incluir:

- trabajos;
- visitas;
- ofertas;
- aceptación/rechazo de ofertas;
- facturas;
- pagos;
- eventos relevantes.

La implementación concreta del historial podrá utilizar eventos específicos de cada dominio y/o un sistema de auditoría transversal.

---

# 9. Job

Representa un trabajo o servicio solicitado o realizado para un cliente.

## Relaciones

```text
Customer
   │
   └── hasMany Jobs

Job
 ├── belongsTo Customer
 ├── hasMany Visits
 ├── hasMany Photos
 └── may reference a Quote
```

## Reglas

1. Un trabajo pertenece a un cliente.
2. Un cliente puede tener múltiples trabajos.
3. Un trabajo puede existir sin una oferta.
4. Un trabajo puede tener múltiples visitas.
5. Un trabajo puede tener múltiples fotografías.
6. Un trabajo puede estar asociado a una oferta.
7. El trabajo puede ser creado manualmente.
8. El trabajo puede ser creado como consecuencia de la aceptación de una oferta.
9. Un trabajo no puede tener visitas simultáneas para el mismo profesional.

---

# 10. Estados de Job

Propuesta inicial:

```text
DRAFT
OPEN
SCHEDULED
IN_PROGRESS
COMPLETED
CANCELLED
```

## Significado

### DRAFT

El trabajo está siendo creado y todavía no está operativo.

### OPEN

El trabajo existe y está pendiente de planificación o ejecución.

### SCHEDULED

Existe al menos una visita planificada.

### IN_PROGRESS

El trabajo está siendo realizado.

### COMPLETED

El trabajo ha finalizado.

### CANCELLED

El trabajo ha sido cancelado.

Los estados y transiciones deberán validarse antes de implementarlos definitivamente.

---

# 11. Visit

Representa una visita física relacionada con un trabajo.

## Relaciones

```text
Job
 └── hasMany Visits

Professional
 └── hasMany Visits
```

## Datos conceptuales

Una visita debe disponer como mínimo de:

```text
start_at
end_at
professional_id
status
```

La duración debe poder calcularse mediante:

```text
duration = end_at - start_at
```

## Reglas

1. Un trabajo puede tener varias visitas.
2. Una visita pertenece a un trabajo.
3. Una visita tiene un profesional responsable.
4. Una visita tiene fecha y hora de inicio.
5. Una visita tiene fecha y hora de finalización.
6. No se permiten dos visitas simultáneas para el mismo profesional.
7. Una visita debe respetar el horario laboral.
8. Una visita no puede programarse durante una vacaciones del profesional.
9. Una visita no puede programarse en un día festivo aplicable.
10. La disponibilidad debe comprobarse antes de confirmar una visita.

---

# 12. Solapamiento de agenda

Dos visitas se consideran incompatibles cuando sus intervalos temporales se solapan.

Conceptualmente:

```text
existing.start_at < requested.end_at
AND
existing.end_at > requested.start_at
```

Ejemplo:

```text
10:00 ───────── 12:00
       11:00 ───────── 13:00

CONFLICT
```

Pero:

```text
10:00 ───────── 12:00
                   12:00 ───────── 14:00

NO CONFLICT
```

La protección contra solapamientos debe existir tanto en la lógica de aplicación como, cuando sea técnicamente viable, mediante mecanismos de integridad de PostgreSQL.

---

# 13. Working Schedule

Representa el horario laboral de un profesional.

Ejemplo:

```text
Lunes
08:00 - 12:00
13:00 - 17:00

Martes
08:00 - 12:00
13:00 - 17:00
```

## Reglas

1. Un profesional puede tener diferentes horarios según el día de la semana.
2. Un día puede tener varios intervalos laborales.
3. Una visita debe encontrarse completamente dentro de un intervalo laboral válido.
4. El sistema debe poder consultar disponibilidad para una fecha y duración determinadas.

---

# 14. Vacations y Holidays

## Vacation

Representa un período de ausencia de un profesional.

Ejemplo:

```text
2026-08-10 → 2026-08-21
```

Durante este período no se podrán programar visitas para el profesional.

## Holiday

Representa un día no laborable aplicable a la empresa/profesional.

Las reglas para calendarios nacionales, regionales o personalizados deberán definirse posteriormente.

---

# 15. Quote

Representa una oferta comercial para un cliente.

## Relaciones

```text
Customer
 └── hasMany Quotes

Quote
 ├── belongsTo Customer
 ├── may belongTo Job
 ├── hasMany QuoteVersions
 └── hasMany QuoteHistory
```

## Reglas fundamentales

1. Una oferta siempre pertenece a un cliente.
2. Una oferta puede existir sin trabajo.
3. Una oferta puede estar asociada opcionalmente a un trabajo.
4. Una oferta puede ser aceptada o rechazada por el cliente.
5. Un usuario autorizado puede modificar el estado de una oferta.
6. Una oferta tiene fecha de caducidad.
7. Una oferta no aceptada antes de su caducidad debe pasar automáticamente a estado archivado.
8. La caducidad debe quedar registrada en el historial.
9. La oferta aceptada puede generar un trabajo.
10. La oferta aceptada puede generar una visita si existe información suficiente para programarla.
11. La creación del trabajo/visita también puede realizarse manualmente.
12. Una oferta aceptada que requiera modificaciones no se modifica para cambiar las condiciones aceptadas.
13. En ese caso, la oferta anterior pasa a estado `NO_PROCEDE`.
14. Se genera una nueva oferta.
15. La nueva oferta requiere una nueva aceptación del cliente.

---

# 16. Estados de Quote

Propuesta inicial:

```text
DRAFT
SENT
VIEWED
ACCEPTED
REJECTED
ARCHIVED
NO_PROCEDE
```

Puede existir un estado `EXPIRED` internamente si se considera necesario, pero el comportamiento de negocio acordado es que una oferta que alcanza su fecha de caducidad sin aceptación pasa a `ARCHIVED` y queda registrada con motivo de caducidad.

---

# 17. Caducidad de Quote

Una oferta puede tener:

```text
valid_until
```

Cuando se alcanza la fecha/hora de caducidad y la oferta todavía no ha sido aceptada:

```text
Quote
   ↓
ARCHIVED
   ↓
archive_reason = EXPIRED
```

Además se registra un evento en el historial:

```text
Quote expired
```

La transición debe ejecutarse mediante un proceso automático, por ejemplo mediante el scheduler de Laravel.

No debe depender de que un usuario abra la aplicación.

---

# 18. Quote Versioning

Las ofertas que han sido enviadas no deben sobrescribirse de forma destructiva.

Se recomienda:

```text
Quote
 ├── QuoteVersion 1
 ├── QuoteVersion 2
 └── QuoteVersion 3
```

Cada versión representa el contenido completo de la oferta en un momento determinado.

## Reglas

1. Una versión enviada debe poder reconstruirse históricamente.
2. La modificación de una oferta enviada genera una nueva versión.
3. La versión anterior permanece disponible para auditoría.
4. Los importes de una versión son independientes de las tarifas actuales.
5. La aceptación debe estar asociada a una versión concreta.
6. Si una oferta aceptada necesita cambios que alteren sus condiciones, se crea una nueva Quote, no una modificación de la oferta aceptada.
7. La nueva Quote debe poder indicar qué oferta sustituye.

---

# 19. Sustitución de una Quote aceptada

Ejemplo:

```text
Quote #100
950 €
   ↓
ACCEPTED
```

Se detecta que el trabajo requiere cambios:

```text
Quote #100
   ↓
NO_PROCEDE
```

Se crea:

```text
Quote #101
1.100 €
supersedes_quote_id = #100
```

El cliente debe volver a aceptar la nueva oferta.

---

# 20. Quote History

Debe existir trazabilidad de las acciones importantes sobre una oferta.

Eventos posibles:

```text
CREATED
SENT
VIEWED
MODIFIED
RESENT
ACCEPTED
REJECTED
EXPIRED
ARCHIVED
NO_PROCEDE
```

Cada evento debería permitir identificar:

```text
event
timestamp
actor
previous state
new state
metadata
```

El actor puede ser:

```text
USER
CUSTOMER
SYSTEM
```

---

# 21. Aceptación de Quote

El cliente puede aceptar una oferta mediante una interfaz online.

También un usuario autorizado puede cambiar el estado manualmente.

Cuando se produce una aceptación:

```text
Quote
   ↓
ACCEPTED
```

debe registrarse el evento correspondiente.

El sistema puede entonces:

```text
Create Job
Create Visit
Send Notification
```

La creación automática debe ejecutarse solamente cuando exista información suficiente.

---

# 22. Creación automática de Job y Visit

Cuando una oferta es aceptada:

```text
Quote ACCEPTED
       │
       ▼
¿Existe información suficiente?
       │
   ┌───┴───┐
   │       │
  YES      NO
   │       │
   ▼       ▼
Job +    Job
Visit    pendiente
```

La información necesaria puede incluir:

- dirección del servicio;
- duración estimada;
- fecha/hora, si debe crearse una visita automáticamente;
- profesional asignado, si es necesario.

Si la fecha solicitada ya no está disponible:

```text
Quote ACCEPTED
       ↓
Check availability
       ↓
Conflict
       ↓
Create Job
       ↓
Visit pending scheduling
       ↓
Notify user
```

La aceptación de una oferta no debe fallar únicamente porque el horario inicialmente previsto ya no esté disponible.

---

# 23. Invoice

Inicialmente la factura será un documento comercial.

No se considera todavía una factura fiscal/legal.

## Relaciones

```text
Customer
 └── hasMany Invoices

Invoice
 ├── belongsTo Customer
 ├── may reference Quote
 ├── may reference Job
 └── hasMany Payments
```

## Reglas

1. Una factura puede originarse a partir de un trabajo o una oferta.
2. Una factura comercial no implica necesariamente que sea un documento fiscal legal.
3. El diseño debe permitir incorporar posteriormente numeración fiscal, series y requisitos legales.
4. Una factura debe conservar los importes utilizados en el momento de emisión.
5. Los cambios posteriores en tarifas no deben modificar facturas existentes.

---

# 24. Importes fiscales

El IVA siempre está incluido en la oferta/factura mostrada al cliente.

El sistema debe conservar, como mínimo conceptualmente:

```text
net_amount
tax_rate
tax_amount
gross_amount
currency
```

Ejemplo:

```text
Neto:       100,00 €
IVA 20%:     20,00 €
Total:      120,00 €
```

No se debe depender exclusivamente del importe total para reconstruir la información fiscal.

---

# 25. Payment

Representa un pago registrado.

## Datos mínimos

```text
date
amount
method
```

## Métodos iniciales

El catálogo exacto deberá definirse, pero debe permitir como mínimo métodos como:

```text
CASH
BANK_TRANSFER
CARD
OTHER
```

## Reglas

1. Una factura puede tener múltiples pagos.
2. Un pago pertenece a una factura.
3. El importe pagado acumulado puede ser menor, igual o no superar el importe pendiente.
4. El estado de pago debe poder determinarse mediante los pagos registrados.
5. Las pasarelas de pago quedan fuera del MVP.

Estados conceptuales de factura:

```text
UNPAID
PARTIALLY_PAID
PAID
```

---

# 26. Ingresos

El sistema debe diferenciar claramente entre:

## Ingresos estimados

Proceden de operaciones que previsiblemente generarán ingresos.

Ejemplos:

- ofertas aceptadas;
- trabajos planificados;
- trabajos en progreso.

Debe evitarse contabilizar dos veces la misma operación.

## Ingresos facturados

Se obtienen de las facturas emitidas.

## Ingresos cobrados

Se obtienen de la suma de pagos registrados.

El dashboard podrá mostrar:

```text
ESTIMATED
INVOICED
PAID
PENDING
```

---

# 27. Supplier

Representa un proveedor o partner comercial.

Datos conceptuales:

```text
name
category
phone
email
address
```

Los proveedores pertenecen a una empresa.

El alcance inicial es principalmente de directorio/contactos.

---

# 28. Fotografías

Las fotografías pertenecen a un trabajo.

```text
Job
 └── hasMany JobPhotos
```

Las fotografías deben poder:

- capturarse desde el dispositivo;
- almacenarse temporalmente sin conexión;
- sincronizarse cuando exista conectividad;
- conservar relación con el trabajo correspondiente.

El almacenamiento definitivo, formatos, compresión y tamaños máximos deberán especificarse en la arquitectura de almacenamiento.

---

# 29. Notificaciones

Las notificaciones se generarán ante eventos relevantes.

Ejemplos:

```text
Quote accepted
Quote rejected
Quote expired
Job created
Visit scheduled
Visit changed
Payment registered
Sync conflict
```

Canales iniciales:

```text
In-app
Email
WhatsApp link
```

La integración automática mediante WhatsApp Business API será opcional y estará sujeta a costes y configuración del usuario.

---

# 30. WhatsApp

## Nivel inicial

El sistema debe permitir preparar un mensaje y abrir WhatsApp.

Ejemplo conceptual:

```text
Quote
   ↓
Generate message
   ↓
Open WhatsApp
```

El usuario será quien confirme el envío.

## Futuro

Podrá añadirse:

```text
WhatsApp Business API
```

La arquitectura deberá aislar la integración mediante una abstracción de canal de notificación.

---

# 31. Offline-first

La aplicación debe funcionar correctamente cuando no exista conexión.

La PWA no debe limitarse a cachear archivos estáticos: debe permitir trabajar con datos locales y posteriormente sincronizarlos.

Conceptualmente:

```text
PWA
 │
 ├── Local Database
 │
 └── Sync Queue
          │
          ▼
       Laravel
          │
          ▼
      PostgreSQL
```

---

# 32. Operaciones offline

Como mínimo deben poder realizarse offline:

- consultar datos previamente disponibles;
- crear clientes;
- crear trabajos;
- registrar fotografías;
- crear ofertas;
- modificar información disponible localmente;
- preparar operaciones pendientes de sincronización.

Las operaciones que dependan de servicios externos pueden quedar pendientes.

---

# 33. Identificadores offline

Las entidades que puedan crearse offline deben utilizar identificadores compatibles con generación local.

Se recomienda evaluar:

```text
ULID
```

o:

```text
UUID
```

frente a IDs autoincrementales para las entidades sincronizables.

La decisión definitiva se realizará en el diseño de base de datos.

---

# 34. Sincronización

Cuando se restablece la conexión:

```text
Local changes
      ↓
Sync Queue
      ↓
Laravel
      ↓
Validation
      ↓
PostgreSQL
```

Las operaciones sincronizadas correctamente deben marcarse como procesadas.

Las fotografías deben poder sincronizarse independientemente de los datos principales cuando sea conveniente.

---

# 35. Resolución de conflictos

La estrategia acordada es:

> La última modificación gana cuando no existe conflicto. Cuando existe un conflicto, el sistema debe mostrárselo al usuario.

## Datos no críticos

Puede utilizarse una estrategia tipo:

```text
Last Write Wins
```

para datos simples cuando no exista conflicto relevante.

## Datos críticos

Debe detectarse conflicto explícitamente para entidades como:

```text
Quote
Invoice
Payment
Visit
```

Ejemplo:

```text
Servidor:
Customer.name = "Juan García"
Version = 10

Dispositivo:
Customer.name = "Juan Pérez"
Version = 10
```

Resultado:

```text
CONFLICT
```

El usuario deberá decidir qué modificación conservar.

---

# 36. Requisitos de sincronización

El sistema debe ser capaz de determinar:

- qué versión de un dato fue modificada;
- cuándo fue modificada;
- desde qué dispositivo/origen;
- si la versión local está basada en una versión antigua;
- si existe conflicto;
- si la operación puede aplicarse automáticamente.

Se recomienda utilizar control de versiones o mecanismos equivalentes de concurrencia optimista.

---

# 37. Integridad de datos

PostgreSQL será la fuente de verdad del sistema.

Redis no será utilizado como fuente principal de datos de negocio.

Redis podrá utilizarse para:

- cache;
- queues;
- jobs;
- locks transitorios;
- operaciones de infraestructura.

Las reglas críticas de integridad deberán estar respaldadas por PostgreSQL y transacciones cuando corresponda.

---

# 38. Arquitectura de aplicación

La aplicación deberá mantener separadas las responsabilidades de:

```text
Presentation
Application
Domain
Infrastructure
```

Una estructura conceptual posible:

```text
app/
├── Domain/
│   ├── Company/
│   ├── User/
│   ├── Customer/
│   ├── Job/
│   ├── Visit/
│   ├── Quote/
│   ├── Invoice/
│   ├── Payment/
│   ├── Supplier/
│   └── Notification/
│
├── Application/
│
├── Infrastructure/
│
└── Presentation/
    └── Livewire/
```

No se requiere implementar DDD extremo. La separación debe aportar claridad y facilitar pruebas y evolución.

---

# 39. Reglas para Livewire

Livewire será responsable de la interacción de la interfaz.

Las reglas de negocio no deben residir exclusivamente dentro de componentes Livewire.

Por ejemplo, operaciones como:

```text
AcceptQuote
CreateJob
ScheduleVisit
RegisterPayment
ResolveConflict
```

deben estar disponibles mediante casos de uso/Actions reutilizables.

Esto permitirá reutilizarlas desde:

- Livewire;
- API;
- jobs;
- comandos;
- procesos de sincronización;
- tests.

---

# 40. Casos de uso principales

## Customer

```text
CreateCustomer
UpdateCustomer
ViewCustomer
SearchCustomers
ViewCustomerHistory
```

## Job

```text
CreateJob
UpdateJob
AssignJob
CreateJobVisit
CompleteJob
CancelJob
```

## Quote

```text
CreateQuote
UpdateQuote
SendQuote
ViewQuote
AcceptQuote
RejectQuote
ExpireQuote
ArchiveQuote
ReplaceAcceptedQuote
```

## Scheduling

```text
CheckAvailability
ScheduleVisit
RescheduleVisit
CancelVisit
ManageWorkingHours
ManageVacation
```

## Invoice

```text
CreateInvoice
IssueInvoice
CancelInvoice
```

## Payment

```text
RegisterPayment
```

## Synchronization

```text
SyncChanges
DetectConflict
ResolveConflict
UploadOfflinePhoto
```

---

# 41. Eventos de dominio candidatos

Los siguientes eventos podrán utilizarse para desacoplar procesos secundarios:

```text
CustomerCreated
JobCreated
JobCompleted

QuoteCreated
QuoteSent
QuoteAccepted
QuoteRejected
QuoteExpired
QuoteArchived
QuoteReplaced

VisitScheduled
VisitRescheduled
VisitCancelled
VisitCompleted

InvoiceIssued
PaymentRegistered

SyncConflictDetected
SyncCompleted
```

Los eventos definitivos se determinarán durante el diseño de la arquitectura.

---

# 42. Auditoría

Las operaciones críticas deben poder reconstruirse.

Se recomienda registrar:

```text
actor
entity
entity_id
action
timestamp
old_values
new_values
metadata
```

Especialmente para:

- ofertas;
- aceptación/rechazo;
- cambios de ofertas aceptadas;
- facturas;
- pagos;
- visitas;
- resolución de conflictos.

---

# 43. Internacionalización

El sistema soportará inicialmente:

```text
es
fr
de
en
```

Debe distinguirse:

```text
locale
timezone
currency
```

No se debe asumir que el idioma determina automáticamente la moneda.

Los datos introducidos por los usuarios, como nombres o descripciones de trabajos, no necesitan ser traducidos automáticamente.

---

# 44. Seguridad y privacidad

El sistema manejará datos personales y debe contemplar:

- autenticación segura;
- autorización;
- aislamiento entre empresas;
- control de acceso a fotografías y documentos;
- protección de endpoints;
- rate limiting;
- logs;
- auditoría;
- backups;
- eliminación de datos conforme a las reglas del producto;
- requisitos GDPR aplicables.

La especificación legal detallada de GDPR deberá desarrollarse posteriormente.

---

# 45. Testing

Las reglas críticas deben tener pruebas automatizadas.

Como mínimo:

## Quote

- cálculo de importes;
- aceptación;
- rechazo;
- caducidad;
- archivado;
- sustitución de oferta aceptada;
- versionado.

## Scheduling

- detección de solapamientos;
- límites de horario laboral;
- vacaciones;
- festivos;
- duración;
- concurrencia.

## Finance

- IVA incluido;
- importes netos/brutos;
- pagos parciales;
- pagos completos;
- ingresos.

## Authorization

- aislamiento entre empresas;
- permisos;
- acceso a documentos.

## Synchronization

- sincronización normal;
- última modificación;
- conflicto;
- resolución de conflicto;
- fotografías offline.

---

# 46. Requisitos fuera del MVP

Quedan preparados para futuras versiones:

### Facturación fiscal

- numeración legal;
- series;
- requisitos fiscales;
- facturación electrónica;
- integración con autoridades fiscales;
- requisitos específicos por país.

### Pagos online

- Stripe;
- PayPal;
- terminales;
- otros proveedores.

### WhatsApp Business

- envío automático;
- templates;
- webhooks;
- estados de entrega.

Los proveedores concretos no deben formar parte del dominio.

---

# 47. Principios arquitectónicos definitivos

Hasta esta versión quedan establecidos los siguientes principios:

1. `Company` es el límite de aislamiento de datos.
2. Una empresa puede tener varios usuarios.
3. Un cliente puede tener múltiples trabajos.
4. Un cliente puede ser persona o empresa.
5. Un trabajo puede existir sin oferta.
6. Una oferta puede existir sin trabajo.
7. Un trabajo puede tener múltiples visitas.
8. Una visita tiene duración y profesional.
9. No se permiten visitas simultáneas del mismo profesional.
10. La agenda respeta horario laboral, vacaciones y festivos.
11. Las ofertas tienen ciclo de vida.
12. Las ofertas tienen fecha de caducidad.
13. Las ofertas caducadas pasan a archivadas y registran la causa.
14. Las ofertas enviadas deben conservar historial/versiones.
15. Una oferta aceptada que necesite cambios se marca como `NO_PROCEDE`.
16. Los cambios de una oferta aceptada requieren una nueva oferta y nueva aceptación.
17. Una oferta aceptada puede generar automáticamente un trabajo.
18. Una oferta aceptada puede generar una visita cuando exista información suficiente.
19. La creación de Job/Visit también puede hacerse manualmente.
20. Las facturas iniciales son documentos comerciales.
21. Las facturas deben poder evolucionar posteriormente hacia documentos fiscales.
22. Los pagos se registran inicialmente sin pasarela de pago.
23. Los ingresos deben diferenciar estimados, facturados y cobrados.
24. El IVA está incluido en las cantidades mostradas al cliente.
25. PostgreSQL es la fuente de verdad.
26. Redis no es fuente de verdad de datos de negocio.
27. La aplicación es offline-first.
28. Los cambios offline se sincronizan posteriormente.
29. Se utiliza resolución automática cuando no existe conflicto.
30. Los conflictos relevantes se presentan al usuario.
31. WhatsApp básico se realiza mediante apertura con mensaje preparado.
32. WhatsApp Business API es una integración futura/opcional.
33. Las reglas de negocio no deben residir exclusivamente en Livewire.
34. Las operaciones críticas deben ser testeables independientemente de la interfaz.

---

# 48. Decisiones pendientes

Antes de convertir este documento en el diseño definitivo de base de datos, todavía deben cerrarse algunas decisiones:

1. Lista definitiva de roles y permisos.
2. Modelo exacto de `User` frente a `Professional`.
3. Estados definitivos de `Job`, `Visit`, `Quote` e `Invoice`.
4. Formato de numeración de ofertas.
5. Formato de numeración de facturas comerciales.
6. Catálogo de métodos de pago.
7. Países y reglas de festivos soportados inicialmente.
8. Estrategia definitiva de generación de IDs offline.
9. Estrategia técnica de sincronización.
10. Definición exacta de conflicto por entidad/campo.
11. Política de almacenamiento y compresión de fotografías.
12. Retención y eliminación de datos.
13. Formato exacto del enlace público para aceptar/rechazar ofertas.
14. Reglas de expiración y zona horaria.
15. Reglas exactas de cálculo de ingresos.
16. Reglas exactas de cálculo del IVA.

Estas decisiones deberán cerrarse antes de considerar definitivo el modelo de datos.

---

# 49. Próximo documento

Una vez aprobado este documento, el siguiente artefacto recomendado es:

```text
03-data-model.md
```

que deberá definir:

- tablas PostgreSQL;
- columnas;
- tipos;
- PK/FK;
- índices;
- constraints;
- relaciones;
- enums;
- índices para agenda;
- estrategia de IDs;
- soft deletes;
- timestamps;
- versionado;
- auditoría;
- sincronización offline.

Posteriormente:

```text
04-application-architecture.md
05-api-specification.md
06-livewire-ui.md
07-pwa-offline-sync.md
08-security.md
09-testing.md
```

La implementación Laravel debe comenzar después de que el modelo de dominio y el modelo de datos hayan sido aprobados.
