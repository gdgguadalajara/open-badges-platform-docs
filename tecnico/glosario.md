# Glosario y Recursos

Para que organizadores, desarrolladores y receptores hablemos el mismo idioma técnico, aquí se definen los conceptos clave de **Open Badges Platform** y del estándar **Open Badges 2.0**.

## Glosario de Términos

| Término | Definición |
| :--- | :--- |
| **Assertion (Acreditación)** | El corazón del estándar Open Badges 2.0. Es el registro individual que vincula a un receptor (con correo hasheado en SHA-256) con una `BadgeClass`, incluyendo fecha de emisión, evidencia y estado de validez. |
| **AuditLog** | Registro interno de auditoría que guarda trazabilidad de acciones críticas como revocaciones, rehabilitaciones, cambios de organización y reenvíos de correo. |
| **Backpack (Mochila Digital)** | Plataformas externas (como Canvas Badges / Badgr) donde los usuarios pueden coleccionar, organizar y compartir sus insignias horneadas. |
| **BadgeClass** | La plantilla o definición de un logro. Contiene el nombre, la descripción, los criterios en Markdown, la imagen oficial y la referencia al emisor. |
| **Baked Image (Imagen Horneada)** | Archivo PNG o SVG que lleva incrustado en sus metadatos el JSON-LD de la `Assertion`. Funciona como un certificado digital portable y verificable. |
| **Baking (Horneado)** | Proceso técnico de incrustar el JSON-LD de la acreditación dentro de un archivo PNG (chunk `tEXt` con clave `openbadges`) o SVG (elemento `<openbadges:assertion>`). |
| **Campaña QR (`ClaimCampaign`)** | Enlace y código QR configurable para eventos masivos que permite a los asistentes reclamar una insignia en un clic, con soporte para límites, fechas y tokens rotativos. |
| **Hosted Verification** | Modalidad de verificación de Open Badges 2.0 donde la autenticidad se confirma consultando en vivo la URL pública del emisor (`/api/v2/assertions/{uuid}`). |
| **Invitación Pendiente (`PendingMembership`)** | Asignación anticipada de rol (`OWNER` o `ADMIN`) a un correo electrónico que aún no ha iniciado sesión en la plataforma; se activa automáticamente en su primer login. |
| **Issuer (Emisor)** | La organización o comunidad (ej. GDG Guadalajara) que tiene autoridad para definir y otorgar insignias. |
| **JSON-LD** | *JSON for Linked Data*. Formato estándar utilizado para describir las relaciones verificables entre emisores, insignias y acreditaciones. |
| **OIDC (OpenID Connect)** | Protocolo de identidad basado en OAuth 2.0 que permite iniciar sesión de forma segura con Google sin almacenar contraseñas locales. |
| **Orval** | Herramienta de generación de código que produce automáticamente los clientes HTTP y modelos TypeScript del frontend a partir de la especificación OpenAPI del backend. |
| **Quinoa** | Extensión de Quarkus que integra la compilación y el servido del frontend (Nuxt 4) dentro del mismo artefacto del backend. |
| **RevocationList** | Endpoint JSON-LD público por emisor (`/api/v2/issuers/{id}/revocations`) que declara qué acreditaciones han sido invalidadas y por qué motivo. |
| **SHA-256** | Algoritmo criptográfico de hash usado para proteger la privacidad del correo del destinatario dentro de cada `Assertion` (`sha256$<hash>`). |
| **Token Rotativo** | Código temporal generado con HMAC-SHA256 que cambia automáticamente cada 30 segundos en campañas QR en modo proyección para prevenir reclamos fuera del evento. |
| **UUIDv7** | Identificador único universal ordenado por marca de tiempo (RFC 9562) utilizado como clave primaria en toda la base de datos PostgreSQL. |
