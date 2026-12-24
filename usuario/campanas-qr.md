# Campañas QR y Modo Evento

Las **Campañas de Reclamo por Código QR** están diseñadas para eventos presenciales, conferencias, talleres y meetups masivos (como DevFest), permitiendo que cientos de asistentes obtengan su insignia verificable en segundos sin tener que recopilar hojas de correos manualmente.

> [!NOTE]
> **Permisos:** Tanto **Owners** como **Admins** (y Super Administradores) pueden crear, pausar y proyectar campañas QR para cualquier `BadgeClass` de su organización.

---

## 1. Crear una Campaña QR

Desde el detalle de una insignia (`/organizations/{id}/badge/{badgeId}`), abre la sección de **Campañas QR** y configura:

| Parámetro | Descripción |
| :--- | :--- |
| **Título de la campaña** | Nombre descriptivo para identificar el evento o sesión (ej. *DevFest GDL 2026 — Keynote*). |
| **Límite de canjes** | Número máximo de personas que pueden reclamar la insignia (déjalo vacío para canjes ilimitados). |
| **Ventana de tiempo** | Fecha y hora de inicio y expiración opcionales. Fuera de este rango no se aceptan canjes. |
| **Token rotativo (Anti-abuso)** | Cuando está activado, el código QR incluye un token criptográfico (**HMAC-SHA256**) que cambia automáticamente cada **30 segundos** (con ventana de gracia de 30s adicionales para quien acaba de escanear). |

> [!TIP]
> Activa el **token rotativo** en eventos presenciales o charlas donde quieras evitar que alguien tome una foto del QR y la comparta por grupos externos después de la sesión.

---

## 2. Modo Proyección ("Modo Evento")

Cada campaña cuenta con una vista dedicada a pantalla completa (`/organizations/{id}/campaigns/{campaignId}/present`) pensada para proyectores y pantallas de escenario:

* Muestra el **código QR en gran formato**, alto contraste y listo para escanear desde el fondo del auditorio.
* Muestra el nombre de la insignia, la organización emisora y el **contador de canjes en tiempo real**.
* Si el token rotativo está activo, el QR se actualiza automáticamente cada 30 segundos junto con una barra o cuenta regresiva visual.
* Puedes **pausar o reactivar** la campaña en cualquier momento desde el panel de la insignia.

---

## 3. Experiencia del Asistente (Reclamo en 1 Clic)

```mermaid
sequenceDiagram
    actor Org as Organizador (Modo Evento)
    actor Att as Asistente
    participant OBP as Open Badges Platform
    participant Google as Google OIDC

    Org->>OBP: Proyecta pantalla completa (/present)
    loop Cada 30 segundos (si token rotativo activo)
        OBP-->>Org: Actualiza QR con nuevo token HMAC-SHA256 + contador
    end
    Att->>OBP: Escanea QR -> GET /claim/{code}?t={token}
    OBP-->>Att: Vista previa pública de la insignia
    alt Sin sesión iniciada
        Att->>Google: Inicia sesión con Google (conserva ruta de retorno)
        Google-->>OBP: Sesión OIDC válida
    end
    Att->>OBP: Clic en "Reclamar" -> POST /api/me/claims/{code}/redeem
    OBP->>OBP: Valida vigencia, cupo, token y no duplicidad
    OBP-->>Att: Insignia creada y disponible en /badges
```

1. El asistente escanea el código QR con la cámara de su teléfono y llega a la página pública de vista previa (`/claim/{code}`).
2. Si aún no tiene sesión iniciada, hace clic para autenticarse con **Google**. La plataforma conserva automáticamente su ruta de retorno para devolverlo exactamente a la pantalla de reclamo tras iniciar sesión.
3. Confirma con un clic y la plataforma:
   * Verifica que la campaña esté activa, dentro de fechas, con cupo disponible y con token vigente.
   * Garantiza que cada persona solo pueda reclamar la insignia **una vez** (sin duplicados).
   * Genera la `Assertion` Open Badges 2.0 y la vincula inmediatamente a la billetera del asistente (`/badges`).
