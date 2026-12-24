# Manual del Owner y Equipo de Organización

Los miembros de una organización (**Owners** y **Admins**) son quienes diseñan las insignias, gestionan las emisiones y operan las campañas en eventos. Como **Owner**, además, eres responsable de mantener actualizada la identidad de tu organización y administrar quién forma parte de tu equipo.

---

## 1. Edición del Perfil y Logotipo de la Organización

Solo los **Owners** (y Super Administradores) pueden modificar los datos públicos de la organización:

* **Nombre, descripción, sitio web y correo de contacto.**
* **Logotipo oficial:** Se valida automáticamente al subirlo (`PNG`, `JPG` o `SVG`; imágenes raster entre `128×128 px` y `1024×1024 px` con relación de aspecto máxima `3:1`, peso máximo `2 MB`; archivos SVG de hasta `512 KB` sanitizados).

Los cambios se reflejan inmediatamente en el perfil público de la organización y en el endpoint Open Badges 2.0 (`GET /api/v2/issuers/{issuerUuid}`).

---

## 2. Gestión de Miembros e Invitaciones Pendientes

Desde el panel de tu organización (solo **Owners**):

* **Agregar o invitar colaboradores:** Ingresa el correo electrónico y selecciona el rol (`OWNER` o `ADMIN`).
  * Si el correo ya está registrado, el acceso es inmediato.
  * Si todavía no ha iniciado sesión en la plataforma, se genera una **invitación pendiente** que se convertirá automáticamente en membresía activa en su primer inicio de sesión con Google.
* **Cambiar rol:** Puedes promover un `ADMIN` a `OWNER` o ajustar permisos cuando cambie el liderazgo de tu comunidad.
* **Remover miembros o cancelar invitaciones:** Revoca el acceso en cualquier momento sin afectar las insignias ya emitidas.

---

## 3. Creación de Clases de Insignia (`BadgeClass`)

Una **Badge Class** es la plantilla oficial que define un logro. Tanto **Owners** como **Admins** pueden crearlas desde **Nueva Insignia** (`/organizations/{id}/badges/new`):

* **Nombre:** Título claro y conciso del reconocimiento.
* **Descripción:** Detalle de lo que certifica la insignia.
* **Criterios (Markdown):** Requisitos concretos que cumplió el receptor para obtenerla.
* **Imagen oficial:**
  * **Formatos permitidos:** `PNG` o `SVG` (requerido por Open Badges 2.0 para el proceso de *baking*).
  * **Proporción:** Cuadrada (`1:1`).
  * **Resolución (PNG):** Mínimo `256×256 px` y máximo `1024×1024 px`.
  * **Tamaño máximo:** `2 MB` para PNG y `512 KB` para SVG.

> [!NOTE]
> El sistema valida la firma binaria real del archivo (*magic bytes*) y bloquea etiquetas o scripts inseguros en archivos SVG antes de guardar la imagen.

---

## 4. Analíticas de la Organización

Tanto **Owners** como **Admins** tienen acceso a métricas en tiempo real por organización y por cada `BadgeClass`:

* Total de insignias **emitidas**.
* Total de insignias **reclamadas** por sus receptores.
* Total de insignias **revocadas**.

---

## 5. Matriz de Permisos

Todos los permisos de organización están unificados bajo políticas `@OrgRole`:

| Acción | SuperAdmin | Owner | Admin |
| :--- | :---: | :---: | :---: |
| **Crear nuevas organizaciones** | ✅ | ❌ | ❌ |
| **Editar datos y logotipo de la organización** | ✅ | ✅ | ❌ |
| **Gestionar miembros e invitaciones pendientes** | ✅ | ✅ | ❌ |
| **Crear y eliminar `BadgeClasses`** | ✅ | ✅ | ✅ |
| **Consultar analíticas** | ✅ | ✅ | ✅ |
| **Emitir insignias (correo o CSV)** | ✅ | ✅ | ✅ |
| **Consultar y buscar destinatarios** | ✅ | ✅ | ✅ |
| **Reenviar correos (individual y masivo)** | ✅ | ✅ | ✅ |
| **Revocar (individual/masivo) y rehabilitar** | ✅ | ✅ | ✅ |
| **Crear y proyectar Campañas QR** | ✅ | ✅ | ✅ |
