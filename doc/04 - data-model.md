# 03 - Data Model Specification

**Versión:** 1.0  
**Estado:** Borrador para validación  
**Stack:** Laravel 13 / PHP / PostgreSQL 16  
**Modelo:** Multiempresa con soporte offline-first  
**Última actualización:** 2026-08-29

---

## 1. Propósito

Este documento define el modelo lógico de datos de la plataforma.

Su objetivo es servir como contrato para:

- migraciones Laravel;
- modelos Eloquent;
- relaciones;
- índices;
- constraints;
- consultas;
- sincronización offline;
- auditoría;
- pruebas de integridad.

El modelo está diseñado para una aplicación inicialmente orientada a una empresa pequeña, pero con soporte para múltiples usuarios y aislamiento de datos por `company_id`.

---

# 2. Principios de diseño

## 2.1 PostgreSQL como fuente de verdad

PostgreSQL es la fuente definitiva de los datos de negocio.

Redis se utilizará únicamente para:

- cache;
- queues;
- locks;
- jobs;
- información temporal.

Nunca debe utilizarse Redis como almacenamiento principal de entidades de negocio.

---

## 2.2 Identificadores

Para entidades que puedan crearse offline se recomienda utilizar **ULID**.

Ventajas:

- generación local;
- unicidad;
- orden temporal aproximado;
- compatible con Laravel;
- evita depender de una secuencia central para crear registros offline.

Entidades candidatas:

```text
companies
users
customers
jobs
visits
quotes
quote_versions
invoices
payments
job_photos
sync_operations
conflicts
```

En PostgreSQL se puede utilizar:

```text
CHAR(26)
```

o un tipo apropiado según la estrategia definitiva de Laravel/PostgreSQL.

La decisión final de tipo físico deberá validarse antes de generar las migraciones.

---

# 3. Convenciones generales

Todas las tablas de negocio deberán utilizar, cuando corresponda:

```text
id
created_at
updated_at
deleted_at
```

`deleted_at` se utilizará únicamente donde el borrado lógico tenga sentido.

No todas las entidades deben utilizar Soft Delete automáticamente.

---

# 4. Modelo general

```text
companies
    │
    ├── users
    ├── roles / permissions
    │
    ├── customers
    │      ├── jobs
    │      │    ├── visits
    │      │    └── job_photos
    │      │
    │      ├── quotes
    │      │    └── quote_versions
    │      │
    │      └── invoices
    │             └── payments
    │
    ├── working_schedules
    ├── vacations
    ├── holidays
    ├── suppliers
    └── settings

Transversal:
    audit_logs
    sync_operations
    conflicts
```

---

# 5. companies

Representa una empresa/autónomo propietario de los datos.

## Columnas

| Campo | Tipo | Null | Descripción |
|---|---|---:|---|
| id | ULID | NO | Identificador |
| name | VARCHAR(255) | NO | Nombre legal/comercial |
| legal_name | VARCHAR(255) | YES | Razón social |
| tax_identifier | VARCHAR(100) | YES | NIF/VAT/etc. |
| email | VARCHAR(255) | YES | Email |
| phone | VARCHAR(50) | YES | Teléfono |
| website | VARCHAR(255) | YES | Sitio web |
| address_line1 | VARCHAR(255) | YES | Dirección |
| address_line2 | VARCHAR(255) | YES | Dirección adicional |
| postal_code | VARCHAR(30) | YES | Código postal |
| city | VARCHAR(150) | YES | Ciudad |
| state | VARCHAR(150) | YES | Región |
| country_code | CHAR(2) | YES | ISO 3166-1 |
| locale | VARCHAR(10) | NO | Idioma por defecto |
| timezone | VARCHAR(64) | NO | Zona horaria |
| currency | CHAR(3) | NO | ISO 4217 |
| created_at | TIMESTAMP | NO | Fecha creación |
| updated_at | TIMESTAMP | NO | Fecha modificación |
| deleted_at | TIMESTAMP | YES | Borrado lógico |

## Constraints

```text
country_code → ISO 3166-1
currency → ISO 4217
timezone → IANA timezone
```

---

# 6. users

Usuarios que pueden acceder a la aplicación.

| Campo | Tipo | Null |
|---|---|---:|
| id | ULID | NO |
| company_id | ULID FK | NO |
| name | VARCHAR(255) | NO |
| email | VARCHAR(255) | NO |
| password | VARCHAR(255) | NO |
| locale | VARCHAR(10) | YES |
| timezone | VARCHAR(64) | YES |
| is_active | BOOLEAN | NO |
| last_login_at | TIMESTAMP | YES |
| created_at | TIMESTAMP | NO |
| updated_at | TIMESTAMP | NO |
| deleted_at | TIMESTAMP | YES |

## Índices

```text
UNIQUE(company_id, email)
INDEX(company_id, is_active)
```

El email debe ser único dentro de una empresa, no necesariamente globalmente.

---

# 7. Roles y permisos

La implementación puede utilizar un paquete consolidado de autorización o tablas propias.

Modelo conceptual:

```text
roles
permissions
role_user
permission_role
```

Si se utiliza un paquete como Spatie Permission, el esquema definitivo deberá adaptarse a dicho paquete.

La decisión de dependencia debe tomarse antes de crear migraciones.

---

# 8. customers

Representa personas físicas y empresas.

| Campo | Tipo | Null | Descripción |
|---|---|---:|---|
| id | ULID | NO | Identificador |
| company_id | ULID FK | NO | Empresa propietaria |
| type | VARCHAR | NO | PERSON / COMPANY |
| first_name | VARCHAR(150) | YES | Nombre |
| last_name | VARCHAR(150) | YES | Apellidos |
| company_name | VARCHAR(255) | YES | Empresa |
| tax_identifier | VARCHAR(100) | YES | NIF/VAT |
| email | VARCHAR(255) | YES | Email |
| phone | VARCHAR(50) | YES | Teléfono |
| mobile | VARCHAR(50) | YES | Móvil |
| address_line1 | VARCHAR(255) | YES | Dirección |
| address_line2 | VARCHAR(255) | YES | Dirección adicional |
| postal_code | VARCHAR(30) | YES | Código postal |
| city | VARCHAR(150) | YES | Ciudad |
| state | VARCHAR(150) | YES | Región |
| country_code | CHAR(2) | YES | País |
| notes | TEXT | YES | Notas |
| created_at | TIMESTAMP | NO | |
| updated_at | TIMESTAMP | NO | |
| deleted_at | TIMESTAMP | YES | |

## Reglas

Para `PERSON`:

```text
first_name / last_name
```

deben ser los datos principales.

Para `COMPANY`:

```text
company_name
```

debe ser obligatorio.

Las reglas definitivas de obligatoriedad deben validarse en aplicación y, cuando sea conveniente, mediante constraints.

---

# 9. jobs

Representa un trabajo.

| Campo | Tipo | Null |
|---|---|---:|
| id | ULID | NO |
| company_id | ULID FK | NO |
| customer_id | ULID FK | NO |
| quote_id | ULID FK | YES |
| assigned_user_id | ULID FK | YES |
| status | VARCHAR | NO |
| title | VARCHAR(255) | NO |
| description | TEXT | YES |
| service_address_line1 | VARCHAR(255) | YES |
| service_address_line2 | VARCHAR(255) | YES |
| service_postal_code | VARCHAR(30) | YES |
| service_city | VARCHAR(150) | YES |
| service_country_code | CHAR(2) | YES |
| estimated_duration_minutes | INTEGER | YES |
| estimated_amount | NUMERIC(12,2) | YES |
| started_at | TIMESTAMP | YES |
| completed_at | TIMESTAMP | YES |
| cancelled_at | TIMESTAMP | YES |
| created_at | TIMESTAMP | NO |
| updated_at | TIMESTAMP | NO |
| deleted_at | TIMESTAMP | YES |

## Índices

```text
INDEX(company_id, status)
INDEX(company_id, customer_id)
INDEX(company_id, assigned_user_id, status)
INDEX(company_id, created_at)
INDEX(company_id, updated_at)
```

---

# 10. job status

Valores propuestos:

```text
DRAFT
OPEN
SCHEDULED
IN_PROGRESS
COMPLETED
CANCELLED
```

Se recomienda implementar los estados como enum de dominio, pero almacenar un valor compatible con PostgreSQL.

No se recomienda utilizar PostgreSQL `ENUM` durante la primera versión si se prevén cambios frecuentes de estados.

---

# 11. visits

Representa una visita física.

| Campo | Tipo | Null |
|---|---|---:|
| id | ULID | NO |
| company_id | ULID FK | NO |
| job_id | ULID FK | NO |
| professional_id | ULID FK | NO |
| status | VARCHAR | NO |
| start_at | TIMESTAMP WITH TIME ZONE | NO |
| end_at | TIMESTAMP WITH TIME ZONE | NO |
| notes | TEXT | YES |
| completed_at | TIMESTAMP WITH TIME ZONE | YES |
| created_at | TIMESTAMP | NO |
| updated_at | TIMESTAMP | NO |
| deleted_at | TIMESTAMP | YES |

## Índices

```text
INDEX(company_id, professional_id, start_at)
INDEX(company_id, job_id)
INDEX(company_id, status)
```

---

# 12. Integridad de agenda

El requisito de negocio es:

> No pueden existir visitas simultáneas para el mismo profesional.

PostgreSQL permite proteger esta regla mediante una **exclusion constraint** basada en un rango temporal.

Conceptualmente:

```sql
EXCLUDE USING gist (
    professional_id WITH =,
    tstzrange(start_at, end_at, '[)') WITH &&
)
```

Debe incluirse también el ámbito de empresa si el diseño permite identificadores de profesionales compartidos.

Si `professional_id` es globalmente único y cada profesional pertenece a una sola empresa, no es necesario incluir `company_id`.

Esto ofrece una protección adicional contra condiciones de carrera.

La aplicación debe comprobar disponibilidad antes de insertar, pero PostgreSQL debe ser la última barrera de integridad.

---

# 13. professionals

Aunque inicialmente un profesional puede coincidir con un usuario, se recomienda disponer de una entidad conceptual independiente.

| Campo | Tipo | Null |
|---|---|---:|
| id | ULID | NO |
| company_id | ULID FK | NO |
| user_id | ULID FK | YES |
| name | VARCHAR(255) | NO |
| is_active | BOOLEAN | NO |
| created_at | TIMESTAMP | NO |
| updated_at | TIMESTAMP | NO |
| deleted_at | TIMESTAMP | YES |

Esto permite posteriormente tener profesionales que no necesiten acceso directo a la aplicación.

---

# 14. working_schedules

Define el horario laboral de un profesional.

| Campo | Tipo | Null |
|---|---|---:|
| id | ULID | NO |
| company_id | ULID FK | NO |
| professional_id | ULID FK | NO |
| weekday | SMALLINT | NO |
| start_time | TIME | NO |
| end_time | TIME | NO |
| created_at | TIMESTAMP | NO |
| updated_at | TIMESTAMP | NO |

## Constraints

```text
weekday BETWEEN 1 AND 7
start_time < end_time
```

Un profesional puede tener varios intervalos el mismo día.

Ejemplo:

```text
Monday
08:00 - 12:00
13:00 - 17:00
```

---

# 15. vacations

Ausencias de profesionales.

| Campo | Tipo | Null |
|---|---|---:|
| id | ULID | NO |
| company_id | ULID FK | NO |
| professional_id | ULID FK | NO |
| start_at | TIMESTAMP WITH TIME ZONE | NO |
| end_at | TIMESTAMP WITH TIME ZONE | NO |
| reason | VARCHAR(255) | YES |
| created_at | TIMESTAMP | NO |
| updated_at | TIMESTAMP | NO |

---

# 16. holidays

Días no laborables.

| Campo | Tipo | Null |
|---|---|---:|
| id | ULID | NO |
| company_id | ULID FK | NO |
| date | DATE | NO |
| name | VARCHAR(255) | NO |
| created_at | TIMESTAMP | NO |
| updated_at | TIMESTAMP | NO |

## Constraint

```text
UNIQUE(company_id, date)
```

La futura integración con calendarios nacionales deberá mantener estos días dentro del contexto de empresa.

---

# 17. quotes

Representa la entidad comercial de una oferta.

| Campo | Tipo | Null |
|---|---|---:|
| id | ULID | NO |
| company_id | ULID FK | NO |
| customer_id | ULID FK | NO |
| job_id | ULID FK | YES |
| supersedes_quote_id | ULID FK | YES |
| status | VARCHAR | NO |
| reference | VARCHAR(100) | NO |
| valid_until | TIMESTAMP WITH TIME ZONE | NO |
| currency | CHAR(3) | NO |
| subtotal | NUMERIC(12,2) | NO |
| tax_amount | NUMERIC(12,2) | NO |
| total | NUMERIC(12,2) | NO |
| accepted_at | TIMESTAMP WITH TIME ZONE | YES |
| rejected_at | TIMESTAMP WITH TIME ZONE | YES |
| archived_at | TIMESTAMP WITH TIME ZONE | YES |
| created_by | ULID FK | NO |
| created_at | TIMESTAMP | NO |
| updated_at | TIMESTAMP | NO |
| deleted_at | TIMESTAMP | YES |

## Índices

```text
UNIQUE(company_id, reference)
INDEX(company_id, customer_id, status)
INDEX(company_id, status, valid_until)
INDEX(company_id, updated_at)
```

---

# 18. Quote references

`reference` debe ser legible por usuarios.

Ejemplo:

```text
Q-2026-000001
```

No se recomienda utilizar esta referencia como clave primaria.

La PK seguirá siendo el ULID.

El mecanismo de generación de referencias deberá ser seguro ante concurrencia y compatible con operaciones offline.

### Importante

La numeración offline de referencias humanas requiere una decisión específica.

Se recomienda:

- ULID como identidad técnica;
- referencia comercial asignada por servidor al sincronizar;

o un mecanismo de rangos de numeración previamente asignados al dispositivo.

La primera opción es más sencilla y segura.

---

# 19. Quote status

Valores propuestos:

```text
DRAFT
SENT
VIEWED
ACCEPTED
REJECTED
ARCHIVED
NO_PROCEDE
```

La transición a `ARCHIVED` por caducidad debe registrar el motivo.

---

# 20. quote_versions

Conserva las diferentes versiones de una oferta.

| Campo | Tipo | Null |
|---|---|---:|
| id | ULID | NO |
| quote_id | ULID FK | NO |
| version | INTEGER | NO |
| title | VARCHAR(255) | NO |
| description | TEXT | YES |
| subtotal | NUMERIC(12,2) | NO |
| tax_rate | NUMERIC(5,2) | NO |
| tax_amount | NUMERIC(12,2) | NO |
| total | NUMERIC(12,2) | NO |
| currency | CHAR(3) | NO |
| content_snapshot | JSONB | YES |
| created_by | ULID FK | NO |
| created_at | TIMESTAMP | NO |

## Constraints

```text
UNIQUE(quote_id, version)
```

El objetivo de `content_snapshot` es permitir conservar información completa que pueda ser necesaria para reconstruir el documento generado.

---

# 21. Líneas de Quote

Las líneas de una oferta no deberían almacenarse únicamente en un JSON.

Se recomienda una tabla específica:

```text
quote_items
```

## Columnas

| Campo | Tipo | Null |
|---|---|---:|
| id | ULID | NO |
| quote_version_id | ULID FK | NO |
| position | INTEGER | NO |
| type | VARCHAR(50) | NO |
| description | VARCHAR(500) | NO |
| quantity | NUMERIC(12,3) | NO |
| unit | VARCHAR(30) | NO |
| unit_price | NUMERIC(12,2) | NO |
| tax_rate | NUMERIC(5,2) | NO |
| subtotal | NUMERIC(12,2) | NO |
| tax_amount | NUMERIC(12,2) | NO |
| total | NUMERIC(12,2) | NO |
| metadata | JSONB | YES |
| created_at | TIMESTAMP | NO |
| updated_at | TIMESTAMP | NO |

Ejemplos de `type`:

```text
LABOR
TRAVEL
MATERIAL
OTHER
```

Esto permite calcular:

```text
LABOR = hours × hourly_rate

TRAVEL = kilometers × km_rate

MATERIAL = quantity × unit_price
```

Los precios deben quedar congelados en la versión de la oferta.

---

# 22. Tarifas y cálculo de Quote

La configuración de la empresa puede contener tarifas base:

```text
hourly_rate
travel_rate
default_tax_rate
```

Sin embargo, cuando una oferta se crea, los valores utilizados deben copiarse a sus líneas/versiones.

Esto evita que cambiar la tarifa global modifique ofertas existentes.

Ejemplo:

```text
Settings:
hourly_rate = 50 €

Quote V1:
LABOR
10 h × 50 €
= 500 €
```

Si posteriormente:

```text
hourly_rate = 60 €
```

la Quote V1 continúa siendo:

```text
500 €
```

---

# 23. quote_history

Historial de cambios y eventos de oferta.

| Campo | Tipo | Null |
|---|---|---:|
| id | ULID | NO |
| company_id | ULID FK | NO |
| quote_id | ULID FK | NO |
| event | VARCHAR(100) | NO |
| actor_type | VARCHAR(30) | NO |
| actor_id | ULID | YES |
| previous_status | VARCHAR(50) | YES |
| new_status | VARCHAR(50) | YES |
| metadata | JSONB | YES |
| created_at | TIMESTAMP | NO |

## Índices

```text
INDEX(company_id, quote_id, created_at)
```

---

# 24. job_photos

Fotografías asociadas a un trabajo.

| Campo | Tipo | Null |
|---|---|---:|
| id | ULID | NO |
| company_id | ULID FK | NO |
| job_id | ULID FK | NO |
| storage_disk | VARCHAR(50) | NO |
| storage_path | VARCHAR(1000) | NO |
| original_filename | VARCHAR(255) | YES |
| mime_type | VARCHAR(100) | YES |
| size_bytes | BIGINT | YES |
| width | INTEGER | YES |
| height | INTEGER | YES |
| captured_at | TIMESTAMP WITH TIME ZONE | YES |
| checksum | VARCHAR(128) | YES |
| created_at | TIMESTAMP | NO |
| updated_at | TIMESTAMP | NO |
| deleted_at | TIMESTAMP | YES |

## Reglas

1. Las fotografías pueden crearse offline.
2. El archivo físico puede permanecer temporalmente en almacenamiento local.
3. La referencia definitiva se sincroniza con el servidor.
4. `checksum` puede utilizarse para detectar duplicados/corrupción.
5. El acceso debe respetar el aislamiento por empresa.

---

# 25. invoices

Documento comercial de facturación.

| Campo | Tipo | Null |
|---|---|---:|
| id | ULID | NO |
| company_id | ULID FK | NO |
| customer_id | ULID FK | NO |
| job_id | ULID FK | YES |
| quote_id | ULID FK | YES |
| reference | VARCHAR(100) | NO |
| status | VARCHAR(50) | NO |
| issue_date | DATE | NO |
| due_date | DATE | YES |
| currency | CHAR(3) | NO |
| subtotal | NUMERIC(12,2) | NO |
| tax_amount | NUMERIC(12,2) | NO |
| total | NUMERIC(12,2) | NO |
| notes | TEXT | YES |
| created_by | ULID FK | NO |
| created_at | TIMESTAMP | NO |
| updated_at | TIMESTAMP | NO |
| deleted_at | TIMESTAMP | YES |

---

# 26. invoice_items

Las líneas de factura deben conservar los valores utilizados al emitir el documento.

| Campo | Tipo | Null |
|---|---|---:|
| id | ULID | NO |
| invoice_id | ULID FK | NO |
| position | INTEGER | NO |
| description | VARCHAR(500) | NO |
| quantity | NUMERIC(12,3) | NO |
| unit | VARCHAR(30) | NO |
| unit_price | NUMERIC(12,2) | NO |
| tax_rate | NUMERIC(5,2) | NO |
| subtotal | NUMERIC(12,2) | NO |
| tax_amount | NUMERIC(12,2) | NO |
| total | NUMERIC(12,2) | NO |
| created_at | TIMESTAMP | NO |
| updated_at | TIMESTAMP | NO |

---

# 27. Invoice status

Propuesta:

```text
DRAFT
ISSUED
CANCELLED
PAID
PARTIALLY_PAID
```

`PAID` y `PARTIALLY_PAID` pueden derivarse de los pagos, pero mantener un estado materializado puede facilitar consultas y dashboards.

Si se utiliza estado materializado, debe mantenerse mediante una única lógica de dominio para evitar inconsistencias.

---

# 28. Preparación para futura facturación fiscal

El modelo inicial no implementará fiscalidad legal.

Sin embargo, no debe impedir añadir posteriormente:

```text
series
fiscal_number
fiscal_status
tax_authority_reference
legal_document_type
fiscal_metadata
```

Estos campos no deben introducirse hasta conocer los requisitos legales del país objetivo.

---

# 29. payments

Registra pagos realizados por el cliente.

| Campo | Tipo | Null |
|---|---|---:|
| id | ULID | NO |
| company_id | ULID FK | NO |
| invoice_id | ULID FK | NO |
| paid_at | TIMESTAMP WITH TIME ZONE | NO |
| amount | NUMERIC(12,2) | NO |
| currency | CHAR(3) | NO |
| method | VARCHAR(50) | NO |
| reference | VARCHAR(255) | YES |
| notes | TEXT | YES |
| created_by | ULID FK | NO |
| created_at | TIMESTAMP | NO |
| updated_at | TIMESTAMP | NO |
| deleted_at | TIMESTAMP | YES |

## Constraints

```text
amount > 0
```

La moneda del pago debería coincidir con la moneda de la factura en el MVP.

---

# 30. suppliers

Directorio de proveedores/partners.

| Campo | Tipo | Null |
|---|---|---:|
| id | ULID | NO |
| company_id | ULID FK | NO |
| name | VARCHAR(255) | NO |
| category | VARCHAR(150) | YES |
| phone | VARCHAR(50) | YES |
| email | VARCHAR(255) | YES |
| address_line1 | VARCHAR(255) | YES |
| address_line2 | VARCHAR(255) | YES |
| postal_code | VARCHAR(30) | YES |
| city | VARCHAR(150) | YES |
| country_code | CHAR(2) | YES |
| notes | TEXT | YES |
| created_at | TIMESTAMP | NO |
| updated_at | TIMESTAMP | NO |
| deleted_at | TIMESTAMP | YES |

---

# 31. company_settings

Configuración de la empresa.

| Campo | Tipo | Null |
|---|---|---:|
| id | ULID | NO |
| company_id | ULID FK | NO |
| hourly_rate | NUMERIC(12,2) | YES |
| travel_rate | NUMERIC(12,2) | YES |
| default_tax_rate | NUMERIC(5,2) | YES |
| quote_validity_days | INTEGER | YES |
| logo_path | VARCHAR(1000) | YES |
| created_at | TIMESTAMP | NO |
| updated_at | TIMESTAMP | NO |

## Constraint

```text
UNIQUE(company_id)
```

Las tarifas son valores por defecto, no históricos.

---

# 32. Audit logs

Se recomienda una tabla transversal para auditoría.

| Campo | Tipo | Null |
|---|---|---:|
| id | ULID | NO |
| company_id | ULID FK | NO |
| actor_type | VARCHAR(30) | NO |
| actor_id | ULID | YES |
| auditable_type | VARCHAR(255) | NO |
| auditable_id | ULID | NO |
| action | VARCHAR(50) | NO |
| old_values | JSONB | YES |
| new_values | JSONB | YES |
| metadata | JSONB | YES |
| created_at | TIMESTAMP | NO |

No debe utilizarse como sustituto de `quote_history`. La auditoría transversal y el historial de dominio cumplen objetivos diferentes.

---

# 33. Offline synchronization

El sistema necesita registrar operaciones realizadas localmente.

## sync_operations

| Campo | Tipo | Null |
|---|---|---:|
| id | ULID | NO |
| company_id | ULID FK | NO |
| device_id | VARCHAR(100) | NO |
| entity_type | VARCHAR(255) | NO |
| entity_id | ULID | NO |
| operation | VARCHAR(30) | NO |
| base_version | BIGINT | YES |
| payload | JSONB | NO |
| status | VARCHAR(30) | NO |
| error_code | VARCHAR(100) | YES |
| processed_at | TIMESTAMP WITH TIME ZONE | YES |
| created_at | TIMESTAMP WITH TIME ZONE | NO |

## Operaciones

```text
CREATE
UPDATE
DELETE
```

## Estados

```text
PENDING
PROCESSED
CONFLICT
FAILED
```

---

# 34. Versionado para sincronización

Las entidades sincronizables deben disponer de una estrategia de concurrencia optimista.

Se recomienda añadir:

```text
version BIGINT NOT NULL DEFAULT 1
```

a las entidades relevantes.

Ejemplo:

```text
Customer
version = 10
```

El dispositivo realiza:

```text
UPDATE Customer
WHERE id = X
AND version = 10
```

Si el servidor ya tiene:

```text
version = 11
```

la operación no puede aplicarse automáticamente.

Resultado:

```text
CONFLICT
```

---

# 35. conflicts

Representa un conflicto de sincronización que requiere intervención.

| Campo | Tipo | Null |
|---|---|---:|
| id | ULID | NO |
| company_id | ULID FK | NO |
| entity_type | VARCHAR(255) | NO |
| entity_id | ULID | NO |
| local_version | BIGINT | NO |
| server_version | BIGINT | NO |
| local_payload | JSONB | NO |
| server_payload | JSONB | NO |
| resolution | VARCHAR(50) | YES |
| resolved_by | ULID FK | YES |
| resolved_at | TIMESTAMP WITH TIME ZONE | YES |
| created_at | TIMESTAMP WITH TIME ZONE | NO |

## Resolution

```text
USE_LOCAL
USE_SERVER
MERGED
```

---

# 36. Estrategia de conflictos

No todas las entidades necesitan el mismo tratamiento.

## Merge automático / Last Write Wins

Adecuado para información relativamente simple:

```text
Customer.phone
Customer.email
Customer.notes
Job.notes
```

## Conflicto explícito

Recomendado para:

```text
Quote
Visit
Invoice
Payment
```

especialmente cuando el cambio afecta a:

- importe;
- estado;
- fecha/hora;
- aceptación;
- pago.

---

# 37. Foreign Keys y aislamiento por empresa

Las FK deben impedir referencias a entidades inexistentes.

Además, la aplicación debe garantizar que no se pueda hacer algo como:

```text
Company A
   ↓
Job
   ↓
Customer from Company B
```

No basta con:

```text
customer_id FK
```

porque el cliente puede existir globalmente.

Las operaciones de aplicación deben verificar el `company_id`.

Para operaciones críticas puede ser conveniente modelar claves compuestas o utilizar constraints adicionales si el diseño final lo justifica.

La primera implementación puede mantener FK simples y garantizar el aislamiento mediante Policies, Services/Actions y consultas con `company_id`.

---

# 38. Índices generales

Todas las tablas grandes deberán considerar:

```text
INDEX(company_id, created_at)
INDEX(company_id, updated_at)
```

cuando las consultas reales lo justifiquen.

No se deben crear índices indiscriminadamente.

Los índices deberán basarse en:

- consultas del dashboard;
- búsquedas;
- agenda;
- sincronización;
- historial.

---

# 39. Índices para agenda

La consulta típica será:

```text
professional_id
start_at
end_at
```

Por ello se recomienda:

```text
INDEX(company_id, professional_id, start_at)
```

La exclusion constraint de PostgreSQL será la protección final contra solapamientos.

---

# 40. Fechas y zonas horarias

Se recomienda:

- `TIMESTAMP WITH TIME ZONE` para eventos reales;
- `DATE` para fechas puras;
- `TIME` para horarios recurrentes.

Ejemplos:

```text
Visit.start_at → TIMESTAMPTZ
Payment.paid_at → TIMESTAMPTZ
Quote.valid_until → TIMESTAMPTZ
Holiday.date → DATE
WorkingSchedule.start_time → TIME
```

La empresa tendrá una zona horaria configurada.

La interfaz deberá mostrar las fechas en la zona horaria correspondiente.

---

# 41. Dinero

Los importes monetarios deben utilizar:

```text
NUMERIC(12,2)
```

o una precisión superior si el negocio lo requiere.

No se utilizará:

```text
FLOAT
DOUBLE
```

para importes monetarios.

Cada documento comercial debe conservar:

```text
currency
subtotal
tax_amount
total
```

---

# 42. IVA

El IVA debe almacenarse como porcentaje explícito:

```text
tax_rate
```

y como importe calculado:

```text
tax_amount
```

El porcentaje debe conservarse en cada línea/documento para que los documentos históricos no dependan de la configuración actual.

---

# 43. Soft Deletes

Se recomienda utilizar `deleted_at` para:

```text
customers
jobs
visits
quotes
job_photos
suppliers
users
companies
```

Pero no necesariamente para:

```text
payments
audit_logs
quote_history
sync_operations
conflicts
```

Los registros financieros y de auditoría deben preservar trazabilidad.

La eliminación física deberá restringirse mediante políticas específicas.

---

# 44. Integridad de pagos

Un pago no debe poder registrarse por un importe negativo o cero.

Además, la lógica de aplicación debe evitar:

```text
paid_total > invoice.total
```

salvo que posteriormente se decida explícitamente soportar:

- anticipos;
- créditos;
- sobrepagos.

Esta decisión debe cerrarse antes de implementar `RegisterPayment`.

---

# 45. Integridad de Quote

Una Quote debe cumplir:

```text
subtotal >= 0
tax_amount >= 0
total >= 0
tax_rate >= 0
```

Y conceptualmente:

```text
total = subtotal + tax_amount
```

Los cálculos deben realizarse en servidor.

El frontend puede mostrar cálculos provisionales, pero nunca será la fuente de verdad.

---

# 46. Relaciones principales

```text
Company
 ├── hasMany Users
 ├── hasMany Professionals
 ├── hasMany Customers
 ├── hasMany Jobs
 ├── hasMany Quotes
 ├── hasMany Visits
 ├── hasMany Invoices
 ├── hasMany Payments
 ├── hasMany Suppliers
 ├── hasMany Holidays
 └── hasOne Settings

User
 └── belongsTo Company

Professional
 ├── belongsTo Company
 ├── belongsTo User (optional)
 ├── hasMany Visits
 ├── hasMany WorkingSchedules
 └── hasMany Vacations

Customer
 ├── belongsTo Company
 ├── hasMany Jobs
 ├── hasMany Quotes
 └── hasMany Invoices

Job
 ├── belongsTo Company
 ├── belongsTo Customer
 ├── belongsTo Quote (optional)
 ├── belongsTo Professional (optional)
 ├── hasMany Visits
 └── hasMany Photos

Visit
 ├── belongsTo Company
 ├── belongsTo Job
 └── belongsTo Professional

Quote
 ├── belongsTo Company
 ├── belongsTo Customer
 ├── belongsTo Job (optional)
 ├── belongsTo superseded Quote (optional)
 ├── hasMany Versions
 └── hasMany History

QuoteVersion
 └── hasMany Items

Invoice
 ├── belongsTo Company
 ├── belongsTo Customer
 ├── belongsTo Job (optional)
 ├── belongsTo Quote (optional)
 ├── hasMany Items
 └── hasMany Payments

Payment
 └── belongsTo Invoice
```

---

# 47. Diagrama conceptual

```text
                         ┌──────────────┐
                         │   COMPANY    │
                         └──────┬───────┘
                                │
              ┌─────────────────┼─────────────────┐
              │                 │                 │
              ▼                 ▼                 ▼
          ┌───────┐       ┌──────────┐      ┌────────────┐
          │ USERS │       │CUSTOMERS │      │PROFESSIONAL│
          └───────┘       └────┬─────┘      └─────┬──────┘
                                │                  │
                    ┌───────────┼───────────┐      │
                    │           │           │      │
                    ▼           ▼           ▼      ▼
                 ┌─────┐    ┌───────┐   ┌───────┐ ┌───────┐
                 │ JOB │    │ QUOTE │   │INVOICE│ │VISITS │
                 └──┬──┘    └───┬───┘   └───┬───┘ └───────┘
                    │            │            │
                    ▼            ▼            ▼
                ┌───────┐  ┌────────────┐  ┌────────┐
                │ VISIT │  │QUOTE ITEMS │  │PAYMENTS│
                └───────┘  └────────────┘  └────────┘
                    │
                    ▼
                ┌──────────┐
                │ JOB PHOTO│
                └──────────┘
```

---

# 48. Reglas de borrado

No se deben utilizar `ON DELETE CASCADE` indiscriminadamente.

Ejemplo:

```text
Customer
   ↓
Job
   ↓
Visit
```

Eliminar un cliente no debería eliminar automáticamente el historial de trabajos.

Preferencias:

```text
RESTRICT
SET NULL
```

según la relación.

Especialmente:

```text
Payment → Invoice
AuditLog → Entity
QuoteHistory → Quote
```

no deben perderse accidentalmente.

---

# 49. Transacciones

Las siguientes operaciones deberán ejecutarse dentro de transacciones cuando impliquen múltiples cambios:

### AcceptQuote

```text
Quote status → ACCEPTED
QuoteHistory → create
Job → create (optional)
Visit → create (optional)
Notification → dispatch
```

### ReplaceAcceptedQuote

```text
Old Quote → NO_PROCEDE
QuoteHistory → create
New Quote → create
```

### RegisterPayment

```text
Payment → create
Invoice status → update
```

### Sync operation

```text
Validate
Apply changes
Increment version
Register result
```

---

# 50. Concurrencia

La aplicación debe asumir que dos dispositivos pueden modificar el mismo registro.

Se utilizará:

```text
optimistic concurrency
```

mediante `version`.

Para agenda:

```text
database constraint
+
application availability check
```

Para documentos críticos:

```text
version check
+
conflict handling
```

---

# 51. Datos derivados

Los siguientes valores pueden ser derivados:

```text
Invoice.paid_total
Invoice.remaining_amount
Invoice.payment_status
Job.duration
Dashboard totals
```

Debe decidirse caso por caso si:

- se calculan en tiempo real;
- se materializan;
- se cachean.

La fuente de verdad siempre serán los registros base.

---

# 52. Datos que no deben depender de configuración actual

Los siguientes valores deben quedar congelados en documentos históricos:

```text
Quote item price
Quote tax rate
Quote totals

Invoice item price
Invoice tax rate
Invoice totals
```

Nunca debe recalcularse una oferta/factura histórica utilizando las tarifas actuales de la empresa.

---

# 53. Preparación para documentos PDF

El sistema debe poder generar un PDF de:

```text
QuoteVersion
Invoice
```

El documento debe generarse a partir de una versión/snapshot concreto.

No debe reconstruirse utilizando datos dinámicos que puedan haber cambiado posteriormente.

---

# 54. Estrategia de archivos

Los archivos no se almacenarán directamente dentro de PostgreSQL.

PostgreSQL almacenará metadatos:

```text
storage_disk
storage_path
mime_type
size
checksum
```

El archivo se almacenará en:

```text
local storage
S3-compatible storage
```

según el entorno.

La arquitectura debe permitir cambiar de almacenamiento sin modificar el dominio.

---

# 55. Orden recomendado de implementación de migraciones

Se recomienda crear las migraciones en este orden:

```text
1. companies
2. users
3. roles / permissions
4. professionals
5. company_settings
6. customers
7. working_schedules
8. vacations
9. holidays
10. quotes
11. quote_versions
12. quote_items
13. quote_history
14. jobs
15. visits
16. job_photos
17. invoices
18. invoice_items
19. payments
20. suppliers
21. audit_logs
22. sync_operations
23. conflicts
```

El orden puede ajustarse para resolver dependencias FK.

---

# 56. Recomendación sobre Laravel Eloquent

Los modelos Eloquent no deben convertirse en el lugar donde reside toda la lógica de negocio.

Ejemplo:

```text
Quote
```

debería representar el agregado/datos y comportamientos básicos.

Las operaciones complejas deberán implementarse mediante casos de uso:

```text
AcceptQuote
ReplaceAcceptedQuote
ExpireQuote
ScheduleVisit
RegisterPayment
ResolveSyncConflict
```

Esto facilitará:

- tests;
- API;
- Livewire;
- jobs;
- sincronización offline.

---

# 57. Próximos artefactos

Una vez aprobado este modelo, los siguientes documentos recomendados son:

```text
04-application-architecture.md
```

Definirá:

- estructura Laravel;
- capas;
- Domain;
- Application;
- Infrastructure;
- Livewire;
- Policies;
- Events;
- Jobs;
- Services;
- Actions.

Después:

```text
05-api-specification.md
```

Definirá:

- endpoints;
- autenticación;
- payloads;
- respuestas;
- errores;
- sincronización.

Después:

```text
06-pwa-offline-sync.md
```

Definirá:

- IndexedDB;
- cola local;
- sincronización;
- versionado;
- conflictos;
- subida de fotografías;
- comportamiento offline.

---

# 58. Decisiones pendientes antes de las migraciones definitivas

Antes de implementar el esquema físico deben confirmarse:

1. ¿Se utilizará ULID o UUID?
2. ¿Se utilizará Spatie Permission u autorización propia?
3. Lista definitiva de roles.
4. ¿`Professional` será entidad independiente de `User`?
5. Estados definitivos de Job/Visit/Quote/Invoice.
6. Numeración comercial de Quotes.
7. Numeración comercial de Invoices.
8. ¿Se permiten sobrepagos?
9. Reglas de redondeo monetario.
10. País/países objetivo para IVA.
11. Política de festivos.
12. Política exacta de borrado.
13. Estrategia definitiva de almacenamiento de fotografías.
14. Estrategia definitiva de IDs/referencias creadas offline.
15. Qué campos son conflictivos durante sincronización.
16. Qué entidades utilizan `version`.
17. Política de retención de auditoría.
18. Política de retención de documentos.
19. Política de generación de PDF.
20. Reglas exactas de cálculo de ingresos.

---

# 59. Criterio de aprobación

Este documento debe considerarse aprobado únicamente cuando:

- las relaciones principales hayan sido validadas;
- los estados hayan sido aprobados;
- la estrategia offline haya sido aceptada;
- las reglas de agenda hayan sido aceptadas;
- el modelo financiero haya sido validado;
- las decisiones pendientes críticas hayan sido resueltas.

Una vez aprobado, el esquema podrá convertirse en migraciones Laravel sin introducir nuevas reglas de negocio durante la implementación.
