# HubSpot Formatting — Skill

## Propósito
Guía de formato HTML para todo contenido que se publica en HubSpot:
pillar pages, newsletters, landing pages y boletín.

---

## Colores de Marca Telcel Empresas

```css
:root {
  --blue-primary: #003DA6;   /* Azul principal */
  --blue-dark:    #002878;   /* Azul oscuro */
  --teal:         #00B4A0;   /* Verde azulado (acento) */
  --white:        #ffffff;
  --gray-light:   #f5f7fa;
  --gray-text:    #444444;
  --gray-border:  #eeeeee;
}
```

---

## Clases CSS Estándar por Tipo de Elemento

### Estructura General
```css
.pillar-hero          /* Sección hero de pillar page */
.pillar-toc           /* Table of contents */
.pillar-section       /* Sección de contenido H2 */
.pillar-cta-inline    /* CTA dentro de sección */
.pillar-cta-final     /* CTA de cierre */
.pillar-related       /* Sección de links internos */
.pillar-conclusion    /* Sección de conclusión */
```

### CTAs
```css
.cta-primary      /* Botón azul principal — acción principal */
.cta-secondary    /* Botón borde azul — acción secundaria */
.cta-teal         /* Botón teal — acción de descarga o alternativa */
```

### Componentes Landing Page
```css
.lp-header        /* Header de landing page */
.lp-hero          /* Sección hero de landing (grid 2 col) */
.lp-hero-content  /* Columna de texto del hero */
.lp-hero-image    /* Columna de imagen del hero */
.lp-form-section  /* Contenedor del formulario */
.lp-form-benefits /* Lista de beneficios del descargable */
.lp-form-container /* Formulario propiamente */
.lp-preview       /* Sección de preview del contenido */
```

### Email
```css
.email-wrapper    /* Contenedor máx 600px */
.email-header     /* Header con logo */
.email-hero       /* Banner hero del email */
.email-body       /* Cuerpo del email */
.email-footer     /* Footer con redes y desuscripción */
.cta-button       /* Botón de CTA en emails */
```

---

## Imágenes — Especificaciones

| Contexto | Dimensiones | Formato | Peso max |
|---|---|---|---|
| Pillar page hero | 1200 x 600 px | JPG | 150 KB |
| Pillar page inline | 800 x 400 px | JPG | 100 KB |
| Blog featured image | 1200 x 600 px | JPG | 150 KB |
| Newsletter hero | 600 x 300 px | JPG | 80 KB |
| Newsletter inline | 600 x 300 px | JPG | 80 KB |
| Landing page hero | 600 x 480 px | JPG | 120 KB |
| Descargable portada | 800 x 280 px | JPG | 100 KB |
| Boletín sección | 600 x 300 px | JPG | 80 KB |
| Logo Telcel blanco | — | PNG | 20 KB |
| Iconos redes | 24 x 24 px | PNG | 5 KB |

### Naming Convention
```
[tipo]-[descripcion-slug]-[dimensiones].jpg
Ejemplos:
  pillar-hero-conectividad-1200x600.jpg
  newsletter-logistica-roundup-600x300.jpg
  landing-coordinar-operacion-portada.jpg
```

### Alt Text
- Descriptivo del contenido real de la imagen
- Incluir keyword si es natural, no forzado
- Máximo 125 caracteres
- Nunca dejarlo vacío en elementos de contenido

```html
<!-- Correcto -->
<img src="..." alt="Diagrama de cobertura de red 5G en puntos de venta en México">

<!-- Incorrecto -->
<img src="..." alt="imagen">
<img src="..." alt="conectividad conectividad 5G conectividad empresas">
```

---

## Estructura HTML Base para HubSpot

### Pillar Pages
HubSpot permite HTML en módulos de rich text. El HTML de pillar page debe:
- Usar estructura semántica (`<section>`, `<header>`, `<nav>`, `<aside>`)
- No depender de clases externas que HubSpot no cargará
- Incluir estilos en `<style>` en el mismo archivo (para vista previa)
- En producción, las clases se mapean a los módulos del tema de HubSpot

```html
<!-- Estructura pillar page en HubSpot -->
<article class="pillar-page" itemscope itemtype="https://schema.org/Article">
  <header class="pillar-hero">...</header>
  <nav class="pillar-toc">...</nav>
  <section class="pillar-section" id="[seccion-slug]">...</section>
  <!-- más secciones -->
  <footer class="pillar-conclusion">...</footer>
</article>
```

### Emails / Newsletters / Boletín
Los emails de HubSpot usan templates de drag-and-drop o HTML personalizado.
Reglas críticas para emails HTML:
- CSS solo inline o en `<style>` en `<head>` (no archivo externo)
- Sin JavaScript
- Tablas para layouts en clientes de email legacy (Outlook)
- Ancho fijo: 600px para newsletters, 620px para boletín
- Tokens de personalización HubSpot: `{{contact.firstname}}`, `{{unsubscribe_link}}`

### Landing Pages
Las landing pages en HubSpot se crean desde el módulo de Landing Pages.
El HTML generado sirve como:
1. Referencia de diseño para el equipo
2. Código a implementar en el tema de HubSpot

---

## Tokens de Personalización HubSpot

| Token | Uso |
|---|---|
| `{{contact.firstname}}` | Nombre del contacto |
| `{{contact.email}}` | Email del contacto |
| `{{contact.company}}` | Empresa del contacto |
| `{{unsubscribe_link}}` | Link para cancelar suscripción (obligatorio) |
| `{{email_preferences_url}}` | Preferencias de email |
| `{{site_settings.company_name}}` | Nombre de empresa (Telcel Empresas) |

---

## CTAs — Botones

### Estilos de Botón
```html
<!-- CTA Principal (azul sólido) -->
<a href="[URL]" class="cta-primary" style="display:inline-block;background:#003DA6;color:#ffffff;padding:14px 28px;text-decoration:none;border-radius:4px;font-weight:bold;font-size:15px;">
  [Texto del CTA]
</a>

<!-- CTA Secundario (borde azul) -->
<a href="[URL]" class="cta-secondary" style="display:inline-block;border:2px solid #003DA6;color:#003DA6;padding:12px 24px;text-decoration:none;border-radius:4px;font-weight:bold;font-size:14px;">
  [Texto del CTA]
</a>

<!-- CTA Teal (descarga) -->
<a href="[URL]" class="cta-teal" style="display:inline-block;background:#00B4A0;color:#ffffff;padding:14px 28px;text-decoration:none;border-radius:4px;font-weight:bold;font-size:15px;">
  Descargar ahora →
</a>
```

### Textos de CTA por Tipo

| Tipo de contenido | CTA suave (intro) | CTA fuerte (final) |
|---|---|---|
| Pillar page | "Habla con un experto" | "Solicita una demostración" |
| Blog TOFU | — | "Descarga la guía gratuita" |
| Blog MOFU | — | "Ver cómo funciona" |
| Blog BOFU | — | "Contacta a un asesor" |
| Newsletter | "Leer el artículo" | "Ver todas las soluciones" |
| Landing page | — | "Descargar ahora →" |
| Boletín | — | "Explorar soluciones" |

---

## Formularios HubSpot

### Campos estándar para landing pages de descargables
```
Campo 1: Nombre (text, required)
Campo 2: Empresa (text, required)
Campo 3: Correo electrónico (email, required)
Campo 4: Teléfono (phone, optional)
```

No agregar más campos — a mayor fricción, menor conversión.

### Botón del Form
- Texto: "Descargar ahora" (no "Enviar", no "Submit")
- Color: Azul primario #003DA6 o Teal #00B4A0
- Ancho completo dentro del contenedor del form

---

## UTM Parameters para Links

Todo link en emails y landing pages debe incluir UTM:
```
?utm_source=[fuente]&utm_medium=[medio]&utm_campaign=[campaña]&utm_content=[pieza]

Ejemplos:
Newsletter 1:
?utm_source=email&utm_medium=newsletter&utm_campaign=abril2026&utm_content=nl1-ia-tec-summit

Landing page descargable 1:
?utm_source=landing&utm_medium=descargable&utm_campaign=abril2026&utm_content=lp1-coordinar-operacion
```

---

## Checklist HubSpot Pre-Publicación

### HTML
- [ ] HTML válido y semántico
- [ ] CSS en `<style>` o inline (no externo para emails)
- [ ] Sin JavaScript
- [ ] Imágenes con alt text
- [ ] Links con href válidos (no "#" vacíos)

### Emails
- [ ] Ancho máximo: 600-620px
- [ ] {{unsubscribe_link}} presente (obligatorio)
- [ ] {{contact.firstname}} para personalización
- [ ] Preheader definido en brief.txt
- [ ] Probado en Outlook y Gmail (al menos)

### Landing Pages
- [ ] noindex en meta robots
- [ ] Form con campos mínimos necesarios
- [ ] Thank you page configurada
- [ ] UTM en todos los links de seguimiento

### Pillar Pages
- [ ] Canonical URL configurado
- [ ] Metadata completa (title, description)
- [ ] Table of Contents funcional
- [ ] Internal links verificados

---

**Última actualización**: Marzo 2026
