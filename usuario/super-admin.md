# Manual de Super Administrador: Gestión de Instituciones

Como **Super Administrador**, eres el responsable de configurar la estructura base de la plataforma. Tu labor principal es dar de alta a las organizaciones emisoras (`Issuer`), asignar a sus primeros líderes y supervisar el ecosistema completo.

## 1. ¿Quién es un Super Administrador?

Por seguridad, el estatus de **Super Administrador** no se asigna desde la interfaz web. Se define directamente en la configuración del servidor mediante la variable de entorno:

> `COM_GDGGUADALAJARA_OPEN_BADGES_PLATFORM_SECURITY_SUPER_ADMINS`

* **Formato:** Lista de correos electrónicos separados por coma.
* **Ejemplo:** `admin@gdgguadalajara.com,lider@gdgguadalajara.com`

Al iniciar sesión por primera vez con Google, el sistema crea automáticamente tu cuenta con privilegios de Super Administrador. Además, cuentas con **acceso administrativo global** sobre cualquier organización registrada (bypass automático sobre `@OrgRole`).

> [!TIP]
> Este diseño garantiza que nadie pueda promoverse a Super Administrador modificando la base de datos sin tener acceso directo a las variables de entorno del servidor.

---

## 2. Registro de una Nueva Organización

Antes de emitir insignias, es necesario crear el perfil de la **Organización** (que alimentará el objeto `Issuer` del estándar Open Badges 2.0).

Desde el menú de **Organizaciones → Nueva Organización** (`/organizations/new`), completa los siguientes datos:

| Campo | Descripción |
| :--- | :--- |
| **Nombre** | Nombre oficial de la organización o comunidad (ej. *GDG Guadalajara*). |
| **Sitio Web** | URL pública oficial de la organización. |
| **Logotipo** | Imagen oficial (`PNG`, `JPG` o `SVG`). En formato raster: entre `128×128 px` y `1024×1024 px`, proporción máxima `3:1`, peso máximo `2 MB` (`512 KB` en SVG). |
| **Correo de Contacto** | Correo institucional de referencia expuesto en el perfil del emisor. |
| **Descripción** | Resumen de la misión o propósito de la organización. |

Una vez creada, tanto tú como los **Owners** de esa organización podrán actualizar su información y logotipo cuando sea necesario.

---

## 3. Gestión de Roles e Invitaciones Pendientes

Después de crear la organización, debes delegar su operación a los miembros del equipo institucional. La plataforma maneja dos roles dentro de cada organización:

* **Owner (Dueño):** Control total sobre la organización. Puede editar el perfil y logotipo de la organización, administrar miembros e invitaciones, crear insignias, emitir, gestionar campañas QR, consultar analíticas, reenviar correos y revocar/rehabilitar acreditaciones.
* **Admin (Administrador):** Operación diaria de insignias. Puede crear/eliminar `BadgeClasses`, emitir insignias (correo o CSV), crear y proyectar campañas QR, consultar analíticas, reenviar correos y revocar/rehabilitar acreditaciones. No puede editar la organización ni gestionar miembros.

### ¿Cómo asignar o invitar a un miembro?

1. Ingresa a la organización y abre la pestaña de **Miembros**.
2. Introduce el correo electrónico de la persona y elige el rol (`OWNER` o `ADMIN`).
3. Confirma la asignación:
   * **Si el usuario ya tiene cuenta en la plataforma:** se vincula inmediatamente como miembro activo.
   * **Si el usuario aún no ha iniciado sesión:** el sistema crea automáticamente una **Invitación Pendiente** (`PendingMembership`). En cuanto esa persona inicie sesión con Google usando ese correo, el sistema la activará automáticamente con el rol asignado.

Desde el mismo panel puedes consultar las invitaciones pendientes y cancelarlas en cualquier momento si fue un error.
