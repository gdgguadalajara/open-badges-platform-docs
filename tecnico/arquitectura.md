# Arquitectura del Sistema

La plataforma **Open Badges Platform** está diseñada como un **monolito modular autocontenido** de alto rendimiento, priorizando la soberanía tecnológica, la seguridad de los datos y el cumplimiento estricto del estándar **Open Badges 2.0 (1EdTech)**.

## Vista General

La aplicación corre sobre una única instancia de **Quarkus (Java 21)** que sirve tanto la API REST como el frontend compilado estáticamente mediante **Quarkus Quinoa**, eliminando problemas de CORS y simplificando drásticamente el despliegue.

### Contexto del Sistema

```mermaid
flowchart TB
    subgraph Actores
        SA["SuperAdmin (Admin de Plataforma)"]
        OA["Org Owner / Admin (Equipo Emisor)"]
        REC["Receptor (Poseedor de Insignias)"]
        VER["Verificador Externo (Reclutador / 1EdTech)"]
    end

    OBP["Open Badges Platform (Quarkus + Nuxt 4 SPA)"]

    subgraph Externos["Servicios Externos"]
        GOOGLE["Google OIDC (Autenticación)"]
        RESEND["Resend API (Correos y Webhooks)"]
        DB[("PostgreSQL (Datos + Imágenes + Flyway)")]
    end

    SA -->|"Alta de emisores y supervisión"| OBP
    OA -->|"Miembros, insignias, emisión, QR y revocación"| OBP
    REC -->|"Reclamo, perfil público y descarga PNG/SVG"| OBP
    VER -->|"Verificación HTML / JSON-LD y RevocationList"| OBP

    OBP <-->|"OIDC / UserInfo"| GOOGLE
    OBP <-->|"REST Client + Webhooks"| RESEND
    RESEND -.->|"Notificaciones y verificación"| REC
    OBP <-->|"Hibernate Panache + Flyway"| DB
```

### Topología de Runtime

```mermaid
flowchart LR
    CLIENT["Navegador / Cliente HTTP"]

    subgraph QUARKUS["Quarkus Runtime (Java 21 — :8080)"]
        HTTP["Vert.x HTTP Server"]
        NUXT["Nuxt 4 SPA (Quinoa + Orval)"]
        FILTERS["Filtros OIDC + AccountAugmentor + @SuperAdmin / @OrgRole"]
        RESOURCES["JAX-RS Resources"]
        USECASES["Application Layer (Use Cases .run)"]
        ENGINE["Qute + BakeImage + Scheduler"]
        ORM["Hibernate ORM Panache + Flyway"]
    end

    GOOGLE["Google OIDC"]
    RESEND["Resend API"]
    PG[("PostgreSQL")]

    CLIENT --> HTTP
    HTTP -->|"Rutas SPA"| NUXT
    HTTP -->|"/api/*"| FILTERS
    NUXT -->|"Fetch (Orval)"| FILTERS
    FILTERS --> RESOURCES --> USECASES
    USECASES --> ENGINE
    USECASES --> ORM
    USECASES --> RESEND
    FILTERS <--> GOOGLE
    ORM <--> PG
```

### 1. Frontend (Nuxt 4 SPA)
Construido con **Nuxt 4** (Vue 3, `ssr: false`) y **Tailwind CSS v4** con tokens semánticos propios (identidad visual *"Sello Soberano"*, soporte para modo claro y oscuro) e iconos mediante `@nuxt/icon`.
* El cliente HTTP y los tipos TypeScript se generan automáticamente desde la especificación OpenAPI (`openapi.yaml`) usando **Orval**.
* Incluye soporte para renderizado seguro de Markdown (`marked` + `dompurify`) y generación de códigos QR en tiempo real (`qrcode`).

### 2. Backend (Quarkus + Java 21)
El motor central está organizado por **módulos de dominio** bajo `com.gdgguadalajara`, siguiendo una arquitectura en tres capas por módulo:
* **Capa de Recursos (`*Resource`):** Controladores JAX-RS delgados con seguridad declarativa.
* **Capa de Aplicación (`application/`):** Un caso de uso por clase con método `run()`, inyección CDI y transacciones explícitas.
* **Capa de Modelo (`model/`):** Entidades Panache (Active Record) con claves primarias **UUIDv7** (RFC 9562) y DTOs inmutables como Java `record`.

| Módulo | Responsabilidad |
| :--- | :--- |
| `authentication` | Sesión actual (`/api/auth/me`), login/logout con Google OIDC y registro inicial de cuenta. |
| `account` | Cuentas (`Account`), perfil público enriquecido, vinculación de correos secundarios (`LinkedEmail`) y limpieza programada (`EmailCleanup`). |
| `issuer` | Organizaciones emisoras (`Issuer`), perfil JSON-LD Open Badges 2.0, lista oficial de revocación y analíticas. |
| `membership` | Roles de miembros (`OWNER`, `ADMIN`), invitaciones pendientes (`PendingMembership`) y limpieza programada. |
| `badgeclass` | Definición de clases de insignia (`BadgeClass`) y su representación JSON-LD. |
| `assertion` | Emisión, reclamo automático, visibilidad, revocación/rehabilitación y vistas públicas HTML / JSON-LD. |
| `claim` | Campañas de reclamo por código QR (`ClaimCampaign`, `ClaimRedemption`) y tokens rotativos HMAC-SHA256. |
| `storage` | Almacenamiento binario de imágenes en BD (`Image`), validación de archivos (`ImageValidator`) y horneado Open Badges (`BakeImage`). |
| `mail` | Integración con Resend API (`ResendClient`), plantillas HTML con **Qute**, registro de envíos (`EmailDelivery`) y receptor de webhooks. |
| `audit` | Registro de auditoría (`AuditLog`) para acciones sensibles (revocaciones, rehabilitaciones, cambios de organización y reenvíos). |
| `admin` | Consultas administrativas y descarga de imágenes horneadas (`bakedimage`). |
| `security` | `AccountAugmentor`, anotaciones (`@SuperAdmin`, `@OrgRole`), filtros JAX-RS y mapeo de `DomainException`. |
| `common` | Excepciones de dominio, paginación (`PageBuilder`, `PanacheCriteria`) y utilidades de tokens. |

### 3. Persistencia y Almacenamiento
* **Base de Datos:** **PostgreSQL** gestionado con Hibernate ORM (Panache) y migraciones versionadas mediante **Flyway** (`src/main/resources/db/migration/`).
* **Búsqueda Optimizada:** Uso de índices trigram (`pg_trgm`) en PostgreSQL para búsquedas rápidas de destinatarios y acreditaciones.
* **Almacenamiento de Imágenes:** Las imágenes de insignias, logotipos de organizaciones y avatares se almacenan directamente en PostgreSQL (`bytea`) tras pasar validación estricta de cabecera (*magic bytes*), dimensiones y sanitización XML/SVG.

### Modelo Entidad-Relación

```mermaid
erDiagram
    accounts ||--o{ linked_emails : "vincula correos"
    accounts ||--o{ issuer_members : "pertenece a"
    accounts |o--o{ assertions : "reclama"
    accounts ||--o{ claim_redemptions : "canjea QR"
    accounts ||--o{ audit_logs : "ejecuta"
    issuers ||--o{ issuer_members : "tiene miembros"
    issuers ||--o{ pending_memberships : "invita por correo"
    issuers ||--o{ badge_classes : "define"
    images ||--o{ badge_classes : "ilustra"
    badge_classes ||--o{ assertions : "se emite como"
    badge_classes ||--o{ claim_campaigns : "habilita QR"
    assertions ||--o{ email_deliveries : "registra envíos"
    claim_campaigns ||--o{ claim_redemptions : "registra canjes"
```

---

## Flujos Principales

### Autenticación, Invitaciones y Reclamo Automático

```mermaid
sequenceDiagram
    actor User as Usuario
    participant SPA as Nuxt 4 SPA
    participant OIDC as Quarkus OIDC + Google
    participant Aug as AccountAugmentor
    participant Claim as ClaimAssertions / PendingMemberships

    User->>SPA: Accede a ruta protegida o /claim/code
    SPA->>OIDC: GET /api/auth/me
    alt Sin sesión OIDC
        SPA-->>User: Redirige a Google Login (conservando ruta)
        User->>OIDC: Autentica con Google
        OIDC-->>Aug: SecurityIdentity + UserInfo
        Aug->>Aug: Busca Account (o auto-crea si es SuperAdmin)
        opt Account existe
            Aug->>Claim: Reclama Assertions pendientes (SHA-256)
            Aug->>Claim: Activa PendingMemberships por correo
        end
    end
    SPA-->>User: Redirige a la ruta original o /register
```

### Flujo de Emisión Directa y Seguimiento
1. **Autenticación y Autorización:** Un miembro autorizado (`OWNER`, `ADMIN` o `SuperAdmin`) accede al panel de su organización vía Google OIDC.
2. **Emisión:** Se ingresan destinatarios (lista de correos o carga CSV) y evidencia opcional. El sistema almacena el correo hasheado con **SHA-256** para proteger la privacidad.
3. **Generación de Assertion:** Se construye el payload JSON-LD Open Badges 2.0 (`Hosted Verification`) y se pre-renderiza su vista HTML con Qute.
4. **Notificación y Seguimiento:** Se envía el correo mediante **Resend** y se registra en `email_deliveries`. Los webhooks de Resend actualizan el estado de entrega (`SENT`, `DELIVERED`, `BOUNCED`, `FAILED`), permitiendo reenvíos individuales o masivos.
5. **Reclamo Automático:** Cuando el receptor inicia sesión con Google (o vincula un correo secundario verificado), `AccountAugmentor` reclama automáticamente todas las insignias pendientes que coincidan con sus correos.

### Flujo de Reclamo por Código QR (Eventos)
1. Un `OWNER` o `ADMIN` crea una campaña QR para una `BadgeClass`, opcionalmente con límite de canjes, ventana de tiempo y **token rotativo** (cambia cada 30 segundos mediante HMAC-SHA256 con ventana de gracia).
2. La campaña se proyecta en pantalla completa (**Modo Evento**).
3. El asistente escanea el código QR, visualiza la vista previa pública (`/claim/{code}`), inicia sesión con Google conservando la ruta de retorno y reclama su insignia en un clic.

### Verificación Pública y Horneado (Baking)
* El endpoint `GET /api/v2/assertions/{uuid}` soporta **negociación de contenido**: devuelve `application/ld+json` para validadores automáticos o una página `text/html` verificable para navegadores.
* Al descargar la insignia (`/api/admin/assertions/{assertionUuid}/bakedimage`), `BakeImage` inyecta el JSON-LD dentro de los metadatos del archivo PNG o SVG al vuelo.

---

## Inventario de Endpoints Principales

| Grupo | Ruta Base | Acceso | Propósito |
| :--- | :--- | :--- | :--- |
| **Auth** | `/api/auth/*` | `@Authenticated` | Sesión actual, registro, login y logout OIDC. |
| **Mi Cuenta** | `/api/me/account/*` | `@Authenticated` | Edición de perfil, avatar, redes sociales y correos vinculados. |
| **Perfil Público** | `/api/v2/accounts/{uuid}` | Público | Perfil público del usuario y sus insignias públicas. |
| **Emisores** | `/api/v2/issuers/*` | Mixto | Alta (`@SuperAdmin`), edición y miembros (`OWNER`), perfil JSON-LD y lista de revocación (públicos). |
| **Membresías** | `/api/memberships/issuers/{uuid}/*` | `@OrgRole(OWNER)` | Gestión de miembros (`OWNER`/`ADMIN`) e invitaciones pendientes. |
| **Insignias** | `/api/v2/issuers/{uuid}/badges/*` | Mixto | Listado y JSON-LD públicos; creación, eliminación, analíticas y revocación masiva (`OWNER`, `ADMIN`). |
| **Acreditaciones** | `/api/v2/issuers/{uuid}/badges/{b}/assertions/*` | `@OrgRole(OWNER, ADMIN)` | Emisión, consulta filtrada, revocación/rehabilitación y reenvío de correos. |
| **Verificación OB2** | `/api/v2/assertions/{uuid}` | Público | Verificación Open Badges 2.0 (HTML o `application/ld+json`). |
| **Campañas QR** | `/api/v2/issuers/{uuid}/campaigns/*` | `@OrgRole(OWNER, ADMIN)` | Creación, estado y proyección en vivo de campañas QR. |
| **Canje QR** | `/api/v2/claims/{code}` y `/api/me/claims/{code}/redeem` | Público / `@Authenticated` | Vista previa pública y canje autenticado en 1 clic. |
| **Webhooks** | `/api/webhooks/resend` | Firma webhook | Actualización de estados de entrega de correos desde Resend. |
| **Almacenamiento** | `/api/storage/images/{uuid}` y `/api/admin/assertions/{uuid}/bakedimage` | Público / `@Authenticated` | Imágenes originales y descarga de insignia horneada. |

---

## Decisiones Tecnológicas

| Tecnología | Rol | Razón de elección |
| :--- | :--- | :--- |
| **Quarkus (Java 21)** | Backend | Alto rendimiento, bajo consumo de memoria, soporte para compilación nativa y ecosistema integrado (Panache, Flyway, OIDC, Qute). |
| **Nuxt 4 + Quinoa** | Frontend | SPA moderna con Vue 3 y Tailwind CSS v4 empaquetada dentro del mismo artefacto que el backend. |
| **Orval + OpenAPI** | Contrato API | Generación automática de modelos y clientes tipados, manteniendo sincronizados backend y frontend. |
| **PostgreSQL + Flyway** | Persistencia | Integridad relacional, soporte nativo para `uuid`, `bytea`, búsqueda `pg_trgm` y migraciones reproducibles. |
| **Open Badges 2.0** | Estándar | Garantiza portabilidad, verificación independiente y listas de revocación compatibles con el ecosistema global. |
| **Resend + Qute** | Comunicaciones | Envío transaccional confiable con trazabilidad vía webhooks y plantillas HTML mantenibles. |

---

## Consideraciones de Seguridad

* **Sin Contraseñas Locales:** La autenticación se delega íntegramente a **Google OIDC**.
* **Autorización Declarativa Unificada:** Todas las rutas de organización se protegen mediante `@OrgRole({ OWNER, ADMIN })` (con bypass automático para `@SuperAdmin`, definido exclusivamente en variables de entorno del servidor).
* **Privacidad del Receptor:** En las `Assertions`, el correo del destinatario se almacena hasheado (`sha256$<hex>`).
* **Sanitización de Imágenes:** `ImageValidator` verifica *magic bytes* reales (ignorando cabeceras MIME declaradas), bloquea XXE/DOCTYPE y rechaza etiquetas o atributos peligrosos en SVG (`<script>`, `foreignObject`, `iframe`, eventos `on*`, `javascript:`).
* **Anti-abuso en Eventos QR:** Las campañas pueden habilitar tokens HMAC-SHA256 que rotan cada 30 segundos para impedir que capturas de pantalla compartidas fuera del evento sigan siendo válidas.
* **Auditoría:** Las acciones administrativas críticas quedan registradas en `audit_logs` con actor, organización, objetivo y metadatos.
