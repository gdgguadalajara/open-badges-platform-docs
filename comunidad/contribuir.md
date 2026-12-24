# Guía de Contribución

Colaborar en **Open Badges Platform** es una excelente forma de apoyar a la comunidad y mejorar una herramienta diseñada para ser universal, soberana y fiel al estándar Open Badges 2.0.

Antes de enviar cambios, revisa la documentación base en la raíz del repositorio del proyecto:

* **[Guía de Contribución (CONTRIBUTING.md)](https://github.com/gdgguadalajara/open-badges-platform/blob/main/CONTRIBUTING.md)**
* **[Código de Conducta (CODE_OF_CONDUCT.md)](https://github.com/gdgguadalajara/open-badges-platform/blob/main/CODE_OF_CONDUCT.md)**
* **[Arquitectura y Convenciones (AGENTS.md)](https://github.com/gdgguadalajara/open-badges-platform/blob/main/AGENTS.md)**
* **[Topología del Sistema (docs/TOPOLOGY.md)](https://github.com/gdgguadalajara/open-badges-platform/blob/main/docs/TOPOLOGY.md)**

---

## Canales de Comunicación

Las propuestas de mejora, RFCs y discusiones sobre la hoja de ruta se coordinan en:

* **Google Group:** [open-badges-platform](https://groups.google.com/g/open-badges-platform)
* **GitHub Issues & Pull Requests:** [gdgguadalajara/open-badges-platform](https://github.com/gdgguadalajara/open-badges-platform)

---

## Requisitos para Desarrollo Local

1. **Java JDK 21:** Requerido por Quarkus 3.30+ para ejecutar el backend, el procesamiento de imágenes y el compilador.
2. **Motor de Contenedores (Docker o Podman):** Recomendado para levantar **PostgreSQL** y **MailDotNull** en segundos sin instalar servicios en tu sistema operativo.
3. **Credenciales OAuth de Google (desarrollo):** Un Client ID/Secret de **Google Cloud Console** con callback local (`http://localhost:8080/api/auth/login`).
4. **Node.js (Opcional):** **Quarkus Quinoa** gestiona automáticamente las dependencias y el servidor de desarrollo de **Nuxt 4** + **Orval**, aunque tener Node instalado localmente facilita tareas manuales en `src/main/webui/`.

> [!CAUTION]
> **Seguridad de credenciales:** Nunca incluyas secretos ni subas cambios de `src/main/resources/application.properties` a Git. Usa variables de entorno o configuración local fuera del control de versiones.

---

## Entorno Local con Docker / Podman Compose (PostgreSQL + MailDotNull)

Para probar todo el flujo localmente —incluyendo migraciones de **Flyway**, emisión de insignias, verificación de correos secundarios y notificaciones sin enviar correos reales— puedes levantar **PostgreSQL** y **[MailDotNull](https://hub.docker.com/r/maildotnull/maildotnull)** (un servidor local que intercepta llamadas a la API HTTP de Resend y ofrece una bandeja web en tiempo real).

Guarda el siguiente archivo como `compose.dev.yaml` (fuera de Git o en tu carpeta local de trabajo):

```yaml
services:
  postgres:
    image: postgres:16-alpine
    container_name: obp-dev-postgres
    restart: unless-stopped
    environment:
      POSTGRES_DB: openbadges
      POSTGRES_USER: openbadges
      POSTGRES_PASSWORD: devpassword
    ports:
      - "5432:5432"
    volumes:
      - obp_dev_pg_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U openbadges -d openbadges"]
      interval: 5s
      timeout: 3s
      retries: 5

  maildotnull:
    image: maildotnull/maildotnull:latest
    container_name: obp-dev-maildotnull
    restart: unless-stopped
    ports:
      - "8025:8025"   # Web UI + Mock HTTP API compatible con Resend (POST /emails)
      - "1025:1025"   # SMTP (opcional)

volumes:
  obp_dev_pg_data:
```

Levanta los servicios de desarrollo:

```bash
docker compose -f compose.dev.yaml up -d
# o con Podman:
podman compose -f compose.dev.yaml up -d
```

### Apuntar Quarkus a PostgreSQL y MailDotNull

Exporta las siguientes variables de entorno en tu terminal antes de iniciar Quarkus (puedes usar cualquier API Key ficticia para Resend cuando apuntas a MailDotNull):

```bash
export COM_GDGGUADALAJARA_OPEN_BADGES_PLATFORM_DOMAIN="http://localhost:8080"
export COM_GDGGUADALAJARA_OPEN_BADGES_PLATFORM_SECURITY_SUPER_ADMINS="tu-correo@gmail.com"

# PostgreSQL local
export QUARKUS_DATASOURCE_JDBC_URL="jdbc:postgresql://localhost:5432/openbadges"
export QUARKUS_DATASOURCE_USERNAME="openbadges"
export QUARKUS_DATASOURCE_PASSWORD="devpassword"

# Google OIDC (credenciales de desarrollo)
export QUARKUS_OIDC_CLIENT_ID="TU_CLIENT_ID.apps.googleusercontent.com"
export QUARKUS_OIDC_CREDENTIALS_SECRET="TU_CLIENT_SECRET"

# Redirigir el cliente REST de Resend hacia MailDotNull
export QUARKUS_REST_CLIENT_RESEND_API_URL="http://localhost:8025"
export RESEND_API_KEY="re_dev_mock_key"
export RESEND_FROM="badges@localhost.test"
```

> [!TIP]
> **Inspeccionar correos en tiempo real:** Abre **`http://localhost:8025`** en tu navegador mientras desarrollas. Cada insignia emitida, enlace de confirmación de correo secundario o aviso de revocación aparecerá al instante en la interfaz de MailDotNull sin enviar correos reales ni consumir cuota de Resend.

---

## Flujo de Trabajo

1. **Fork y Clona:** Haz un fork del repositorio y clónalo en tu máquina.
2. **Levanta PostgreSQL + MailDotNull** con `compose.dev.yaml` y exporta las variables de entorno.
3. **Modo Desarrollo (Live Coding):**
   ```bash
   ./gradlew quarkusDev -Dvertx.disableURIValidation=true
   ```
   Quarkus aplicará automáticamente las migraciones de Flyway, levantará la API en `http://localhost:8080`, Swagger UI en `http://localhost:8080/q/swagger-ui` y orquestará el frontend Nuxt 4 mediante Quinoa.
4. **Convenciones de código:**
   * Backend modular en Java 21 (`*Resource`, `application/*` con `.run()`, `model/*` con Panache + UUIDv7 + `DomainException`).
   * Frontend en Nuxt 4 + Vue 3 + Tailwind CSS v4 (tokens semánticos propios), consumiendo los servicios generados por **Orval**.
   * Cualquier cambio de esquema de base de datos debe agregarse como una nueva migración de Flyway (`V{major}.{minor}.{patch}__{Description}.sql`).
   * Nombres técnicos (clases, variables, rutas) en **inglés**; textos de interfaz, correos y errores para usuarios en **español**.
5. **Pull Request:** Crea commits atómicos y claros, y abre tu Pull Request hacia la rama de desarrollo del repositorio.

---

### 💡 Nota sobre Quinoa + Orval

**Quinoa** empaqueta el frontend Nuxt 4 y el backend Quarkus en un solo artefacto, simplificando el despliegue. Por su parte, **Orval** genera automáticamente los modelos y funciones de consumo HTTP en TypeScript desde `openapi.yaml` para mantener el contrato entre frontend y backend siempre sincronizado.
