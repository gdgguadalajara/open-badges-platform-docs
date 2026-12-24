# El Estándar Open Badges 2.0

Una insignia digital en esta plataforma no es un simple archivo gráfico; es un **contenedor de datos verificables**. Implementamos la especificación **Open Badges 2.0 (1EdTech)** con verificación alojada (*Hosted Verification*), lo que permite que las credenciales sean portables, revocables y reconocidas por cualquier mochila digital (*backpack*) o validador externo.

## 1. La Anatomía de una Insignia

El estándar se basa en cuatro recursos públicos interconectados mediante **JSON-LD**:

```mermaid
flowchart LR
    subgraph Emision["1. Emisión"]
        E1["CreateAssertion"] --> E2["SHA-256(email)"]
        E2 --> E3["Assertion JSON-LD (hosted)"]
        E3 --> E4["Vista HTML (Qute)"]
    end

    subgraph Endpoints["2. Endpoints Públicos Open Badges 2.0"]
        A["GET /api/v2/assertions/{id}"]
        B["GET /api/v2/badges/{id}"]
        I["GET /api/v2/issuers/{id}"]
        R["GET /api/v2/issuers/{id}/revocations"]
        IMG["GET /api/storage/images/{id}"]
    end

    subgraph Baking["3. Badge Baking"]
        BK["GET /api/admin/assertions/{id}/bakedimage"]
        PNG["PNG: Chunk tEXt 'openbadges'"]
        SVG["SVG: Elemento openbadges:assertion"]
    end

    E3 --> A
    E4 --> A
    A -->|"badge"| B
    B -->|"issuer"| I
    B -->|"image"| IMG
    I -->|"revocationList"| R
    BK --> PNG
    BK --> SVG
```

| Recurso | Endpoint | Descripción |
| :--- | :--- | :--- |
| **Issuer (Emisor)** | `GET /api/v2/issuers/{issuerUuid}` | Perfil oficial de la entidad que otorga el reconocimiento (nombre, sitio web, correo, logotipo y enlace a su lista de revocación). |
| **BadgeClass** | `GET /api/v2/badges/{uuid}` | Definición del logro (nombre, descripción, criterios en Markdown, imagen base y referencia al emisor). |
| **Assertion (Acreditación)** | `GET /api/v2/assertions/{uuid}` | Prueba individual de que una persona específica obtuvo una `BadgeClass` en una fecha determinada. |
| **RevocationList** | `GET /api/v2/issuers/{issuerUuid}/revocations` | Lista oficial de acreditaciones revocadas por el emisor y el motivo de cada revocación. |

---

## 2. La "Assertion": El Corazón de la Prueba

Cuando el sistema emite una insignia, genera un documento JSON-LD conforme a Open Badges 2.0. Para proteger la privacidad del receptor, la dirección de correo se almacena y expone **hasheada con SHA-256** (en minúsculas, con prefijo `sha256$`):

```json
{
  "@context": "https://w3id.org/openbadges/v2",
  "id": "https://badges.tu-comunidad.com/api/v2/assertions/01950a1b-...",
  "type": "Assertion",
  "recipient": {
    "type": "email",
    "identity": "sha256$e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855",
    "hashed": true
  },
  "badge": "https://badges.tu-comunidad.com/api/v2/badges/01950a10-...",
  "issuedOn": "2026-12-23T18:00:00Z",
  "verification": {
    "type": "hosted"
  },
  "evidence": [
    {
      "@context": "https://w3id.org/openbadges/v2",
      "type": "Evidence",
      "name": "Evidence",
      "genre": "IdEvidence",
      "description": "Participación destacada en DevFest Guadalajara"
    }
  ]
}
```

Si la acreditación ha sido revocada, incluye además los campos `"revoked": true` y `"revocationReason"`.

### Negociación de Contenido (`Accept`)

El endpoint `GET /api/v2/assertions/{uuid}` responde según la cabecera HTTP `Accept` del cliente:
* **`Accept: application/ld+json`** (o `application/json`): Devuelve el documento JSON-LD puro para validadores automáticos y mochilas digitales.
* **`Accept: text/html`** (navegadores web): Devuelve la vista pública HTML pre-renderizada con Qute, mostrando los detalles de la insignia, el emisor, el estado de validez/revocación y enlace directo al validador externo.

---

## 3. El Proceso de "Baking" (Horneado)

El **horneado** (*Badge Baking*) inyecta el JSON-LD de la `Assertion` directamente dentro de los metadatos del archivo de imagen original. En **Open Badges Platform**, el horneado ocurre al vuelo a través del servicio `BakeImage` cuando el usuario descarga su insignia.

### En archivos PNG
Se inyectan fragmentos de texto estándar (`tEXt` chunks) en la estructura del PNG:
* **`openbadges`**: Contiene el documento JSON-LD completo de la `Assertion`.
* **`Description`**: Nombre de la insignia (`Badge: <nombre>`).
* **`Comment`**: Atribución oficial del emisor (`Insignia oficial de <emisor>`).

### En archivos SVG
Dado que SVG es un documento XML, el proceso inserta los metadatos directamente en el árbol del documento (con protección contra XXE/DOCTYPE):
* Agrega el espacio de nombres `xmlns:openbadges="http://openbadges.org"` al elemento raíz `<svg>`.
* Inserta como primer hijo la etiqueta `<openbadges:assertion verify="https://.../api/v2/assertions/{id}">` conteniendo el JSON-LD dentro de una sección `CDATA`.

> [!IMPORTANT]
> Al descargar la imagen horneada, el usuario obtiene un archivo autónomo que porta su propia prueba de autenticidad. Si la imagen se re-comprime o edita con herramientas que eliminan metadatos (por ejemplo, al enviarla sin formato documento por mensajería), perderá los datos horneados, aunque su URL pública de verificación seguirá siendo válida.

---

## 4. Lista de Revocación (`RevocationList`)

Cada organización emisora expone su propia lista oficial de revocación en:

```text
GET /api/v2/issuers/{issuerUuid}/revocations
```

Cuando un `Owner` o `Admin` revoca una acreditación, esta aparece automáticamente en la lista de revocación junto con su motivo (`revocationReason`) y su respuesta en `/api/v2/assertions/{uuid}` refleja el estado revocado. Si posteriormente se rehabilita (`unrevoke`), sale de la lista y vuelve a validarse como vigente.

---

## 5. Verificación y Portabilidad

Cualquier persona, reclutador o sistema externo puede verificar la autenticidad de una insignia de dos maneras:

1. **Por URL pública:** Ingresando la URL de la `Assertion` (`/api/v2/assertions/{uuid}`) en un validador compatible.
2. **Por archivo horneado:** Subiendo el `.png` o `.svg` descargado a una mochila digital (como Canvas Badges / Badgr) o al validador oficial de 1EdTech.

El validador extrae los metadatos, consulta en vivo la URL alojada en el servidor del emisor, comprueba que la `BadgeClass` y el `Issuer` coincidan y verifica que el identificador no figure en la `RevocationList`.

---

## 📚 Recursos y Enlaces Oficiales

* **[1EdTech Open Badges](https://www.1edtech.org/standards/openbadges):** Sitio oficial de los custodios del estándar.
* **[Especificación Open Badges 2.0](https://www.imsglobal.org/spec/ob/v2p0/):** Especificación técnica completa de `Assertion`, `BadgeClass`, `Issuer`, `RevocationList` y *Badge Baking*.
* **[Open Badges Validator (1EdTech / IMS Global)](https://openbadgesvalidator.imsglobal.org/):** Herramienta oficial para comprobar que las acreditaciones y archivos horneados cumplen con el estándar.
* **[W3C JSON-LD](https://json-ld.org/):** Especificación del formato de datos enlazados utilizado en el estándar.
