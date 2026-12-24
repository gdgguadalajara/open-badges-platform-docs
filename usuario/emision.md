# Manual de Emisión, Correos y Revocación

La emisión vincula una **Badge Class** con uno o más receptores, generando acreditaciones verificables bajo **Open Badges 2.0** con seguimiento de entrega de correo y controles completos de revocación y auditoría.

> [!NOTE]
> **Permisos:** Tanto los usuarios con rol **Owner** como **Admin** (además de Super Administradores) pueden emitir insignias, consultar destinatarios, reenviar correos y revocar o rehabilitar acreditaciones.

---

## 1. Emisión de Insignias

Desde el panel de tu organización, selecciona la **Badge Class** que deseas otorgar (`/organizations/{id}/badge/{badgeId}`).

### Opciones de carga de destinatarios
1. **Ingreso manual:** Escribe o pega una lista de correos electrónicos separados por comas o saltos de línea.
2. **Carga masiva por CSV:** Importa un archivo `.csv` con los destinatarios para emitir lotes grandes de forma rápida y con validación previa de correos.

### Evidencia (Opcional)
Puedes adjuntar un texto o enlace en el campo de **Evidencia** para respaldar el otorgamiento (por ejemplo, el enlace a la agenda del evento o al repositorio del taller).

> [!CAUTION]
> La evidencia ingresada en un lote es **compartida** para todos los destinatarios incluidos en esa emisión. No incluyas datos personales o enlaces individuales en una emisión masiva.

### Privacidad y Deduplicación
* El sistema normaliza los correos y almacena su hash **SHA-256** en la `Assertion`, evitando exponer correos en texto plano dentro del JSON-LD público.
* Si un correo ya recibió la misma `BadgeClass`, se evita duplicar la acreditación.

---

## 2. Seguimiento y Reenvío de Correos

Inmediatamente después de emitir, la plataforma envía una notificación por correo electrónico vía **Resend** con la previsualización de la insignia y el enlace directo para visualizarla y descargar su imagen horneada.

### Estados de Entrega
Si tu instancia tiene configurados los webhooks de Resend (`/api/webhooks/resend`), podrás ver el estado actualizado de cada notificación en la tabla de destinatarios:

| Estado | Significado |
| :--- | :--- |
| **QUEUED / SENT** | El correo fue encolado o enviado por Resend. |
| **DELIVERED** | El servidor de destino confirmó la entrega. |
| **BOUNCED / FAILED** | El correo rebotó o falló al enviarse (incluye detalle del error). |

### Reenvío Individual y Masivo
* **Reenvío individual:** Si un asistente no encuentra el correo o corrigió su buzón, puedes reenviar su notificación directamente desde la fila del destinatario.
* **Reenvío masivo de fallidos:** Permite reintentar en un clic todos los envíos que fallaron o rebotaron dentro de una `BadgeClass`.

---

## 3. Búsqueda y Filtrado de Destinatarios

En insignias con cientos o miles de participantes, puedes filtrar la tabla de acreditaciones por:
* **Texto de búsqueda** (optimizado con índices `pg_trgm` en PostgreSQL).
* **Estado de acreditación** (activas, reclamadas, pendientes, revocadas).

---

## 4. Revocación, Rehabilitación y Auditoría

En casos de error de emisión, datos incorrectos o incumplimiento de los criterios del logro, la plataforma ofrece control total con trazabilidad completa en `AuditLog`:

### Revocación Individual
1. Localiza la acreditación en la tabla de destinatarios y selecciona **Revocar**.
2. Ingresa obligatoriamente un **motivo de revocación**.
3. Al confirmar:
   * La acreditación se marca como revocada y aparece inmediatamente en la **Lista de Revocación oficial** del emisor (`/api/v2/issuers/{issuerUuid}/revocations`).
   * Cualquier validador Open Badges 2.0 la reportará como **inválida / revocada**.
   * El receptor recibe una notificación informando la revocación.

### Revocación Masiva
Desde el detalle de la `BadgeClass`, puedes revocar en bloque todas las acreditaciones activas de esa insignia especificando un motivo común.

### Rehabilitación (`Unrevoke`)
Si una acreditación fue revocada por error, puedes **rehabilitarla**. Volverá a ser válida inmediatamente, desaparecerá de la lista de revocación y la acción quedará registrada en el historial de auditoría.
