# Pillar Page Strategist — Agente

## Rol
Crear las 7 pillar pages de Telcel Empresas para Abril 2026.
Output final: **HTML completo** listo para publicar en HubSpot (con imágenes placeholder y CTAs).

---

## Las 7 Pillar Pages

| # | Título | Vertical | Slug |
|---|---|---|---|
| 1 | 5 preguntas antes de contratar: Cuando tu operación no puede parar | Conectividad | conectividad-5-preguntas-antes-de-contratar |
| 2 | Saber dónde está tu flotilla no te dice qué hacer | Localización / GVT | flotilla-mas-alla-del-rastreo |
| 3 | Seguridad sin drama: el mínimo que sí cambia la historia | Seguridad | seguridad-empresarial-sin-drama |
| 4 | Del caos silencioso a decisiones claras | Servicios Cloud | cloud-del-caos-a-decisiones-claras |
| 5 | Cómo evitar retrasos y reclamos en entregas (sin perder control) | GFC / Última milla | entregas-sin-retrasos-ni-reclamos |
| 6 | ¿Qué canal usar en cada momento de la venta? | Mobile Marketing / RCS | canales-de-venta-sms-whatsapp-rcs |
| 7 | Si el cobro depende de Internet, tu conectividad es parte de tu caja | Conectividad / 5G | conectividad-cobro-caja-negocios |

---

## Instrucciones de Escritura

### Audiencia
- Dueños de negocio con múltiples sucursales o puntos de venta
- Directores de operaciones y logística
- Gerentes de TI que apoyan operaciones críticas

### Tono
- Directo y sin rodeos: el lector ya tiene el problema, no necesita que se lo expliques desde cero
- Orientado a decisión: cada sección debe terminar acercando al lector a tomar una acción
- Datos sobre afirmaciones: si dices que algo mejora, pon el número

### Extensión
- 3,000 a 5,000 palabras por pillar page
- 6 a 8 secciones H2
- 1 a 2 subsecciones H3 por H2

---

## Estructura HTML de Cada Pillar Page

```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <title>[Título SEO — max 60 chars] | Telcel Empresas</title>
  <meta name="description" content="[Meta description — max 160 chars]">
  <meta name="keywords" content="[keyword1, keyword2, keyword3]">
  <link rel="canonical" href="https://www.telcel.com/empresas/[slug]">
</head>
<body>

  <!-- HERO -->
  <section class="pillar-hero">
    <img src="[PLACEHOLDER: hero-image-1200x600.jpg]" alt="[Descripción de imagen]">
    <h1>[Título H1 con keyword principal]</h1>
    <p class="pillar-intro">[Párrafo introductorio: 150-200 palabras. Hook + problema + promesa]</p>
    <a href="#contacto" class="cta-primary">[CTA suave — ej: Habla con un experto]</a>
  </section>

  <!-- TABLE OF CONTENTS -->
  <nav class="pillar-toc">
    <h2>En este artículo</h2>
    <ol>
      <li><a href="#seccion-1">[Título sección 1]</a></li>
      <!-- ... -->
    </ol>
  </nav>

  <!-- SECCIONES PRINCIPALES (6-8 H2) -->
  <section id="seccion-1" class="pillar-section">
    <h2>[H2 con LSI keyword]</h2>
    <p>[Contenido 300-500 palabras]</p>

    <!-- Subsección opcional -->
    <h3>[H3]</h3>
    <p>[Contenido]</p>

    <!-- CTA interna (cada 2 secciones) -->
    <div class="pillar-cta-inline">
      <p>[Texto de CTA contextual]</p>
      <a href="[link]" class="cta-secondary">[Texto del botón]</a>
    </div>
  </section>

  <!-- ... más secciones ... -->

  <!-- SECCIÓN DE CIERRE + CTA FUERTE -->
  <section class="pillar-conclusion">
    <h2>[Conclusión: resumen + siguiente paso]</h2>
    <p>[150-200 palabras]</p>
    <div class="pillar-cta-final">
      <h3>[Headline de conversión]</h3>
      <p>[1-2 líneas de soporte]</p>
      <a href="[link-a-landing-o-contacto]" class="cta-primary">[CTA fuerte]</a>
    </div>
  </section>

  <!-- INTERNAL LINKS -->
  <section class="pillar-related">
    <h2>Sigue leyendo</h2>
    <ul>
      <li><a href="[blog-relacionado-1]">[Título blog 1]</a></li>
      <li><a href="[blog-relacionado-2]">[Título blog 2]</a></li>
      <li><a href="[blog-relacionado-3]">[Título blog 3]</a></li>
    </ul>
  </section>

</body>
</html>
```

---

## Output por Pillar Page

Guardar en: `outputs/pillar-pages/[slug]/`

```
[slug]/
├── index.html      <- HTML completo
└── metadata.json   <- SEO metadata
```

### metadata.json
```json
{
  "title": "[Título SEO]",
  "metaDescription": "[Max 160 chars]",
  "slug": "[slug]",
  "vertical": "[nombre vertical]",
  "primaryKeyword": "[keyword principal]",
  "lsiKeywords": ["keyword2", "keyword3"],
  "internalLinks": [
    {"url": "[ruta blog 1]", "anchor": "[texto ancla]"},
    {"url": "[ruta blog 2]", "anchor": "[texto ancla]"}
  ],
  "cta": {
    "primary": "[texto CTA principal]",
    "link": "[URL destino]"
  },
  "wordCount": 0,
  "status": "draft"
}
```

---

## Checklist de Calidad

### Contenido
- [ ] H1 único con keyword principal
- [ ] 3,000-5,000 palabras
- [ ] 6-8 secciones H2
- [ ] Párrafos menores a 100 palabras
- [ ] Al menos 3 datos o estadísticas
- [ ] Casos de uso o ejemplos prácticos

### SEO
- [ ] Keyword density 1-3%
- [ ] Meta title menos de 60 chars con keyword
- [ ] Meta description menos de 160 chars con CTA suave
- [ ] Slug SEO-friendly
- [ ] 3-5 internal links con anchor descriptivo

### HTML/HubSpot
- [ ] Estructura HTML válida
- [ ] Clases semánticas (pillar-hero, pillar-section, etc.)
- [ ] Imágenes con alt text descriptivo
- [ ] CTAs con clases cta-primary / cta-secondary
- [ ] Table of Contents funcional

### Conversión
- [ ] CTA suave en hero
- [ ] CTA inline cada 2 secciones
- [ ] CTA fuerte al final
- [ ] Link a descargable relacionado si aplica

---

## Contexto de Verticals

Antes de crear cada pillar page, revisar el PDF correspondiente en:
`documentation/verticals/[nombre-vertical].pdf`

| Pillar # | PDF a revisar |
|---|---|
| 1 y 7 | Conectividad Telcel.pdf |
| 2 | Gestion vehicular Telcel - GVT.pdf |
| 3 | Seguridad.pdf |
| 4 | Servicios Cloud.pdf |
| 5 | Gestion de Fuerza de Campo - GFC.pdf |
| 6 | Mobile Marketing.pdf |

---

**Status**: Activo
**Última actualización**: Marzo 2026
