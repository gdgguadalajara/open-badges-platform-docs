# Manual del Receptor: Gestionando tus Logros

Como **Receptor**, eres el dueño soberano de tus reconocimientos. Cada insignia que recibes en **Open Badges Platform** es una credencial verificable bajo el estándar **Open Badges 2.0**, lista para compartir en tu perfil público, en LinkedIn o en cualquier mochila digital.

---

## 1. Inicio de Sesión y Reclamo Automático

1. Inicia sesión con tu cuenta de **Google** desde `/login`.
2. En tu primer ingreso, confirma tu nombre y acepta los términos y política de privacidad en `/register`.
3. **Reclamo automático:** Al autenticarte, la plataforma busca automáticamente cualquier insignia emitida previamente a tu correo electrónico y la añade a tu colección personal.

---

## 2. Vinculación de Correos Secundarios

¿Recibiste una insignia en tu correo laboral, universitario o en otra cuenta personal? Puedes unificar todas tus credenciales en una sola cuenta:

1. Entra a **Mi Perfil** (`/profile`) y abre la sección de **Correos Vinculados**.
2. Ingresa el correo electrónico adicional que deseas asociar.
3. Recibirás un mensaje con un enlace/código de verificación en ese buzón.
4. Al confirmar, todas las insignias emitidas a ese correo se reclamarán y aparecerán automáticamente en tu panel.

---

## 3. Tu Perfil Personal y Perfil Público (`/u/{accountUuid}`)

Puedes personalizar cómo te presentas ante reclutadores y la comunidad desde `/profile`:

* **Información profesional:** Nombre completo, puesto (`Job Title`) y empresa u organización (`Company`).
* **Foto de perfil:** Imagen cuadrada (`1:1`) en formato `PNG` o `JPG` (hasta `2 MB`).
* **Sitio web y redes sociales:** Sitio personal, **GitHub**, **GitLab**, **LinkedIn**, **Stack Overflow** y **X**. Puedes escribir directamente tu nombre de usuario (la plataforma genera el enlace con su icono correspondiente) o pegar la URL completa.

Tu perfil público (`/u/{accountUuid}`) muestra tu información profesional junto con todas las insignias que hayas marcado como **públicas**.

---

## 4. Tu Panel de Insignias (`/badges`)

En **Mis Insignias** se listan todos los reconocimientos que has obtenido y reclamado. En cada insignia puedes:

* **👁️ Controlar visibilidad:** Decide de forma individual si la insignia aparece en tu perfil público o se mantiene privada.
* **🔗 Copiar enlace verificable:** Comparte la URL pública de tu acreditación (`/api/v2/assertions/{uuid}`) en tu CV, portafolio o firma de correo.
* **💾 Descargar imagen horneada (Baked PNG / SVG):** Descarga el archivo con el JSON-LD de tu acreditación incrustado directamente en sus metadatos. Es tu prueba portable de autenticidad para subir a mochilas digitales como Canvas Badges / Badgr.
* **💼 Compartir en LinkedIn:** Añade tu insignia a tu perfil o compártela en tu feed profesional.

> [!NOTE]
> Si una insignia fue **revocada** por su emisor, se mostrará claramente marcada como revocada y sus acciones de descarga/compartición quedarán deshabilitadas.

---

## 5. Reclamar Insignias en Eventos (Código QR)

Cuando una comunidad proyecte un código QR en un taller o conferencia:
1. Escanea el código con tu teléfono.
2. Si no tenías sesión abierta, inicia sesión con Google (volverás automáticamente a la página de la insignia).
3. Pulsa **Reclamar insignia** y quedará guardada al instante en tu panel de `/badges`.

---

## 6. Verificación de Autenticidad

Cualquier persona o empleador puede validar que tu insignia es auténtica y no ha sido revocada:

1. Abriendo el enlace público de la acreditación (`/api/v2/assertions/{uuid}`), que muestra los datos oficiales y el estado vigente.
2. O utilizando el validador oficial de **1EdTech / IMS Global**:

> [!TIP]
> **Validador Oficial Open Badges 2.0:**
> Sube tu archivo descargado (`.png` o `.svg`) o pega el enlace de tu insignia en [https://openbadgesvalidator.imsglobal.org/](https://openbadgesvalidator.imsglobal.org/). El validador comprobará los metadatos, la identidad del emisor y la lista oficial de revocaciones.
