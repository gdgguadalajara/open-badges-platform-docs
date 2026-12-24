---
layout: home

hero:
  name: "Open Badges Platform"
  text: "Reconocimiento con Identidad"
  tagline: Plataforma Open Source para emitir, administrar, reclamar y verificar insignias digitales Open Badges 2.0 de forma soberana.
  image:
    light: GDG Guadalajara.svg
    dark: GDG Guadalajara - Dark.svg
    alt: GDG Guadalajara Logo
  actions:
    - theme: brand
      text: Leer la Documentación
      link: /tecnico/arquitectura
    - theme: alt
      text: Ver en GitHub
      link: https://github.com/gdgguadalajara/open-badges-platform

features:
  - title: 🛡️ Estándar Open Badges 2.0
    details: Emisión JSON-LD verificable, Badge Baking en PNG/SVG, lista oficial de revocación por emisor y validación compatible con 1EdTech (IMS Global).
  - title: 📱 Campañas QR y Emisión Masiva
    details: Emite por correo o CSV con seguimiento de entrega vía Resend, o proyecta códigos QR rotativos en Modo Evento para reclamos en un clic.
  - title: 🔓 Soberanía y Open Source
    details: Protegido bajo la licencia AGPL-3.0 y desarrollado por la comunidad. Cada organización opera su propia infraestructura multi-emisor con control total.
  - title: ⚡ Arquitectura Moderna
    details: Monolito modular con Quarkus (Java 21), Nuxt 4 (Vue 3 + Tailwind CSS v4) embebido vía Quinoa y PostgreSQL con migraciones Flyway.
---

<style>
:root {
  --vp-home-hero-name-color: transparent;
  --vp-home-hero-name-background: -webkit-linear-gradient(120deg, #0082ce 30%, #4285f4);
}
</style>

## Sobre el Proyecto

Esta plataforma nace de la necesidad de reconocer el mérito y la participación de los miembros de las comunidades tecnológicas. Al ser un desarrollo de código abierto, permite que cualquier institución sea dueña de su propia infraestructura de certificación, asegurando que el reconocimiento sea un activo verificable y permanente para cada receptor.
