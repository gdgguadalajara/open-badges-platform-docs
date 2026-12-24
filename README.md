# Open Badges Platform - Documentation

Este repositorio contiene la documentación de usuario, técnica y comunitaria de la **Open Badges Platform**, construida con [VitePress](https://vitepress.dev/).

---

## ⚡ Desarrollo Local

Para levantar el entorno de edición y previsualización:

1. **Instalar dependencias:**
```bash
bun install
```

2. **Iniciar servidor de desarrollo:**
```bash
bun run dev
```

*La documentación estará disponible en `http://localhost:5173`.*

---

## 🏗️ Construcción

Para generar el sitio estático listo para despliegue:

```bash
bun run build
```

*Los archivos se generarán en la carpeta `.vitepress/dist`.*

---

## 📂 Estructura del Proyecto

* `index.md`: Página de inicio (Landing Page).
* `/usuario`: Manuales de usuario (Super Administrador, Owner y Equipo, Emisión/Correos/Revocación, Campañas QR y Receptor).
* `/tecnico`: Documentación sobre arquitectura, estándar Open Badges 2.0, despliegue y glosario.
* `/comunidad`: Misión, guía de contribución y preguntas frecuentes (FAQ).
* `/public`: Assets estáticos (Logos y Favicons).

---

> **GDG Guadalajara** - *Building the future of community recognition.*
