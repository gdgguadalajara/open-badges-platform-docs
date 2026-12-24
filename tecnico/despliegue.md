# Guía de Despliegue

> [!IMPORTANT]
> **Disclaimer de Distribución:** Este proyecto se distribuye exclusivamente como **código fuente**. No se proporcionan binarios pre-compilados ni imágenes oficiales en registros públicos. Cada institución es responsable de compilar, construir y operar su propia instancia para garantizar la soberanía y la integridad del proceso de emisión y horneado de insignias.

La plataforma puede desplegarse tanto en **modo JVM** (rápido de compilar, ideal para la mayoría de despliegues) como en **modo Nativo** (ejecutable GraalVM ultra-ligero sin JVM en tiempo de ejecución). En ambos casos, **Quarkus Quinoa** compila e incrusta el frontend Nuxt 4 dentro del mismo artefacto.

---

## 🏗️ Requisitos Previos

* **Java JDK 21** (requerido por Quarkus 3.30+).
* **PostgreSQL 15+** (con soporte para la extensión `pg_trgm`, habilitada automáticamente por las migraciones de Flyway).
* **Motor de Contenedores OCI:** **Podman** o **Docker**.
* **Credenciales externas:**
  * Cliente OAuth 2.0 / OIDC en **Google Cloud Console** (URI de redirección configurada hacia tu dominio).
  * Cuenta y API Key en **Resend** con un dominio remitente verificado.

---

## 🔨 Proceso de Construcción (Build)

### Opción A: Imagen JVM (Recomendada para rapidez de compilación)

```bash
# 1. Compilar backend + frontend (Orval + Nuxt 4 vía Quinoa)
./gradlew clean build -x test

# 2. Construir imagen de contenedor JVM (UBI 9 + OpenJDK 21)
podman build \
    -f src/main/docker/Dockerfile.jvm \
    -t open-badges-platform:latest .
```

### Opción B: Imagen Nativa (Menor consumo de memoria)

La imagen `Dockerfile.native-micro` incluye las librerías gráficas nativas necesarias (`freetype`, `fontconfig`, `libpng`, `libjpeg-turbo`) para el procesamiento y horneado de imágenes con AWT en modo headless.

```bash
# 1. Compilación nativa dentro de contenedor
./gradlew clean build \
    -Dquarkus.native.enabled=true \
    -Dquarkus.native.container-build=true \
    -x test

# 2. Construir micro-imagen nativa
podman build \
    -f src/main/docker/Dockerfile.native-micro \
    -t open-badges-platform:native .
```

> [!TIP]
> Si utilizas Docker en lugar de Podman, simplemente sustituye `podman build` por `docker build`.

---

## ⚙️ Configuración vía Variables de Entorno

> [!CAUTION]
> **Nunca modifiques ni subas credenciales en `src/main/resources/application.properties`.** Toda la configuración productiva debe inyectarse mediante variables de entorno o gestores de secretos.

| Variable de Entorno | Obligatoria | Descripción | Ejemplo |
| :--- | :---: | :--- | :--- |
| `COM_GDGGUADALAJARA_OPEN_BADGES_PLATFORM_DOMAIN` | Sí | URL pública base de la plataforma (sin barra final). | `https://badges.tu-comunidad.com` |
| `COM_GDGGUADALAJARA_OPEN_BADGES_PLATFORM_SECURITY_SUPER_ADMINS` | Sí | Correos con permisos de Super Administrador (separados por coma). | `admin@comunidad.com,lider@comunidad.com` |
| `QUARKUS_DATASOURCE_JDBC_URL` | Sí | Cadena de conexión JDBC a PostgreSQL. | `jdbc:postgresql://postgres:5432/openbadges` |
| `QUARKUS_DATASOURCE_USERNAME` | Sí | Usuario de PostgreSQL. | `openbadges` |
| `QUARKUS_DATASOURCE_PASSWORD` | Sí | Contraseña de PostgreSQL. | `secreto_seguro` |
| `QUARKUS_OIDC_CLIENT_ID` | Sí | Client ID de Google OAuth 2.0. | `...apps.googleusercontent.com` |
| `QUARKUS_OIDC_CREDENTIALS_SECRET` | Sí | Client Secret de Google OAuth 2.0. | `GOCSPX-...` |
| `RESEND_API_KEY` | Sí | API Key de Resend para correos transaccionales. | `re_123456789...` |
| `RESEND_FROM` | Sí | Dirección remitente verificada en Resend. | `no-reply@tu-dominio.com` |
| `RESEND_WEBHOOK_SECRET` | Recomendada | Secreto para validar los webhooks de estado de entrega en `/api/webhooks/resend`. | `whsec_...` |
| `QUARKUS_HTTP_PORT` | No | Puerto HTTP interno del contenedor (por defecto `8080`). | `8080` |

### Migraciones de Base de Datos (Flyway)

Al arrancar la aplicación, **Flyway** ejecuta automáticamente las migraciones versionadas en `src/main/resources/db/migration/` (creación de tablas, extensión `pg_trgm`, índices de búsqueda, tablas de auditoría, seguimiento de correos, campañas QR, invitaciones pendientes y detalles de perfil). No necesitas ejecutar scripts SQL manualmente.

---

## 📦 Orquestación con Compose (Aplicación + PostgreSQL)

Ejemplo de archivo `compose.yaml` listo para producción detrás de un proxy inverso:

```yaml
services:
  postgres:
    image: postgres:16-alpine
    container_name: open-badges-db
    restart: unless-stopped
    environment:
      POSTGRES_DB: openbadges
      POSTGRES_USER: openbadges
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    volumes:
      - pg_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U openbadges -d openbadges"]
      interval: 10s
      timeout: 5s
      retries: 5

  open-badges-platform:
    image: localhost/open-badges-platform:latest
    container_name: open-badges-platform
    restart: unless-stopped
    depends_on:
      postgres:
        condition: service_healthy
    ports:
      - "8080:8080"
    environment:
      COM_GDGGUADALAJARA_OPEN_BADGES_PLATFORM_DOMAIN: https://badges.tu-comunidad.com
      COM_GDGGUADALAJARA_OPEN_BADGES_PLATFORM_SECURITY_SUPER_ADMINS: lider@comunidad.com
      QUARKUS_DATASOURCE_JDBC_URL: jdbc:postgresql://postgres:5432/openbadges
      QUARKUS_DATASOURCE_USERNAME: openbadges
      QUARKUS_DATASOURCE_PASSWORD: ${POSTGRES_PASSWORD}
      QUARKUS_OIDC_CLIENT_ID: ${QUARKUS_OIDC_CLIENT_ID}
      QUARKUS_OIDC_CREDENTIALS_SECRET: ${QUARKUS_OIDC_CREDENTIALS_SECRET}
      RESEND_API_KEY: ${RESEND_API_KEY}
      RESEND_FROM: badges@tu-dominio.com
      RESEND_WEBHOOK_SECRET: ${RESEND_WEBHOOK_SECRET}

volumes:
  pg_data:
```

---

## 🔔 Configuración de Webhooks de Resend (Opcional pero Recomendado)

Para habilitar el seguimiento en tiempo real de entregas, rebotes y fallos de correo:

1. En el panel de **Resend**, crea un nuevo Webhook apuntando a:
   `https://badges.tu-comunidad.com/api/webhooks/resend`
2. Suscríbete a los eventos de correo (`email.sent`, `email.delivered`, `email.bounced`, `email.delivery_delayed`, `email.complained`).
3. Copia el secreto generado y configúralo en la variable `RESEND_WEBHOOK_SECRET`.

---

## 🛡️ Notas de Seguridad en Producción

1. **Proxy Inverso y TLS:** Despliega siempre detrás de un proxy inverso (Caddy, Nginx, Traefik o Cloudflare) que gestione certificados HTTPS. El reenvío de cabeceras de proxy (`proxy-address-forwarding`) está contemplado en la configuración de Quarkus.
2. **Respaldos de PostgreSQL:** Debido a que tanto las credenciales como las imágenes originales (`bytea`) residen en PostgreSQL, programa respaldos automáticos periódicos (`pg_dump`) del volumen de base de datos.
3. **Inmutabilidad del Dominio:** El valor de `COM_GDGGUADALAJARA_OPEN_BADGES_PLATFORM_DOMAIN` forma parte del `id` canónico de las acreditaciones Open Badges 2.0. Elige un dominio permanente antes de emitir insignias oficiales en producción.
