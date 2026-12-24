# Preguntas Frecuentes (FAQ)

Aquí encontrarás respuestas a las dudas más comunes sobre el uso, despliegue y filosofía de **Open Badges Platform**.

---

## 🏢 Sobre la Organización

### ¿Puedo usar este sistema para una comunidad que no sea el GDG?

**¡Absolutamente!** Aunque el proyecto es mantenido por el GDG Guadalajara, la arquitectura es completamente agnóstica y multi-organización. Cualquier universidad, empresa o comunidad puede desplegar su propia instancia y administrar múltiples emisores desde una sola plataforma.

### ¿Por qué no proporcionan una imagen de Docker lista para descargar?

Siguiendo la filosofía de **soberanía tecnológica**, creemos que el emisor debe tener control total sobre su binario. Distribuir el código fuente garantiza que cada organización pueda auditar exactamente qué corre en su servidor y cómo se emiten y hornean sus credenciales.

---

## 🛠️ Dudas Técnicas

### ¿Por qué la plataforma usa PostgreSQL con Flyway?

**PostgreSQL** ofrece integridad relacional sólida en producción, soporte nativo para claves **UUIDv7**, almacenamiento binario seguro de imágenes (`bytea`) y búsqueda rápida de destinatarios mediante índices trigram (`pg_trgm`). Con **Flyway**, todas las migraciones del esquema se aplican de forma automática y reproducible al iniciar la aplicación.

### ¿Es obligatorio usar Google OAuth?

Actualmente la plataforma está configurada para **Google OIDC**. Sin embargo, al estar construida sobre **Quarkus OIDC**, la arquitectura puede adaptarse a otros proveedores compatibles con OpenID Connect modificando la configuración del proveedor.

### ¿Qué pasa si falla el envío de un correo o pierdo acceso a Resend?

Las insignias siguen generándose y almacenándose en PostgreSQL, y el receptor podrá reclamarlas automáticamente en cuanto inicie sesión. Si configuraste los webhooks de **Resend**, los fallos o rebotes aparecen marcados en el panel de la insignia y podrás **reenviar los correos** (individualmente o en bloque) una vez corregida tu `RESEND_API_KEY` o el buzón de destino.

---

## 🏅 Uso de la Plataforma

### ¿Qué pasa si recibí una insignia en un correo diferente al de mi cuenta de Google?

No pierdes tu insignia. Desde **Mi Perfil (`/profile`)** puedes vincular **correos electrónicos secundarios**: tras verificar el correo con el enlace enviado a ese buzón, todas las insignias emitidas a esa dirección se reclaman automáticamente en tu cuenta principal.

### ¿Cómo evitan abusos en eventos presenciales con Código QR?

Las **Campañas QR** permiten configurar límite máximo de canjes, ventana de fechas de vigencia y un **token rotativo HMAC-SHA256** que cambia automáticamente cada 30 segundos en el Modo Proyección. Así, una foto del QR compartida fuera del evento deja de funcionar en menos de un minuto.

### ¿Se puede corregir una revocación hecha por error?

Sí. Además de revocar una acreditación individual o en lote (lo que la incluye en la `RevocationList` oficial), los **Owners** y **Admins** pueden **rehabilitar (`Unrevoke`)** una acreditación revocada por error. Ambas acciones quedan registradas en el historial de auditoría (`AuditLog`).

---

## 🛡️ Seguridad y Estándares

### ¿Qué tan seguras son las insignias "horneadas"?

Siguiendo **Open Badges 2.0**, la imagen PNG o SVG lleva incrustado el JSON-LD de la acreditación con la URL canónica de verificación alojada en el servidor emisor. Cualquier validador externo (como el de 1EdTech / IMS Global) contrasta los metadatos contra tu servidor y contra la `RevocationList`; si alguien altera el archivo o la insignia fue revocada, la verificación falla.

### ¿El sistema almacena información sensible?

No almacenamos contraseñas: toda la autenticación se delega a Google OIDC. Además, en las acreditaciones Open Badges 2.0, el correo del destinatario se expone **hasheado con SHA-256** para proteger su privacidad.

---

## 🤝 Colaboración

### ¿Cómo puedo sugerir una nueva funcionalidad?

Puedes abrir una discusión en nuestro **Google Group** o crear un *Issue* en el repositorio de GitHub describiendo el caso de uso o propuesta técnica.

### ¿Necesito ser un experto en Java para contribuir?

No. El proyecto tiene tres frentes claros:

1. **Backend (Java 21 / Quarkus):** Lógica de negocio, migraciones PostgreSQL/Flyway y procesamiento Open Badges 2.0.
2. **Frontend (Vue 3 / Nuxt 4 / Tailwind CSS v4):** Experiencia de usuario, paneles de administración, campañas QR y perfiles públicos.
3. **Documentación (VitePress):** Manuales de usuario, guías técnicas y recursos comunitarios.

> [!TIP]
> Si tu duda no está aquí, escríbenos al grupo de la comunidad: [open-badges-platform](https://groups.google.com/g/open-badges-platform).
