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
2. **PostgreSQL:** Instancia local o en contenedor (Podman / Docker). Al arrancar, **Flyway** aplica automáticamente todas las migraciones en `src/main/resources/db/migration/`.
3. **Credenciales de desarrollo:** Un Client ID/Secret de **Google OAuth 2.0** (con callback local) y una API Key de **Resend** para probar correos.
4. **Node.js (Opcional):** **Quarkus Quinoa** gestiona automáticamente las dependencias y el servidor de desarrollo de **Nuxt 4** + **Orval**, aunque tener Node instalado localmente facilita tareas manuales en `src/main/webui/`.

> [!CAUTION]
> **Seguridad de credenciales:** Nunca incluyas secretos ni subas cambios de `src/main/resources/application.properties` a Git. Usa variables de entorno o configuración local fuera del control de versiones.

---

## Flujo de Trabajo

1. **Fork y Clona:** Haz un fork del repositorio y clónalo en tu máquina.
2. **Configura variables de entorno locales** (base de datos PostgreSQL, Google OIDC, Resend).
3. **Modo Desarrollo (Live Coding):**
   ```bash
   ./gradlew quarkusDev -Dvertx.disableURIValidation=true
   ```
   Quarkus levantará la API en `http://localhost:8080`, Swagger UI en `http://localhost:8080/q/swagger-ui` y orquestará el frontend Nuxt 4 mediante Quinoa.
4. **Convenciones de código:**
   * Backend modular en Java 21 (`*Resource`, `application/*` con `.run()`, `model/*` con Panache + UUIDv7 + `DomainException`).
   * Frontend en Nuxt 4 + Vue 3 + Tailwind CSS v4 (tokens semánticos propios), consumiendo los servicios generados por **Orval**.
   * Cualquier cambio de esquema de base de datos debe agregarse como una nueva migración de Flyway (`V{major}.{minor}.{patch}__{Description}.sql`).
   * Nombres técnicos (clases, variables, rutas) en **inglés**; textos de interfaz, correos y errores para usuarios en **español**.
5. **Pull Request:** Crea commits atómicos y claros, y abre tu Pull Request hacia la rama de desarrollo del repositorio.

---

### 💡 Nota sobre Quinoa + Orval

**Quinoa** empaqueta el frontend Nuxt 4 y el backend Quarkus en un solo artefacto, simplificando el despliegue. Por su parte, **Orval** genera automáticamente los modelos y funciones de consumo HTTP en TypeScript desde `openapi.yaml` para mantener el contrato entre frontend y backend siempre sincronizado.
