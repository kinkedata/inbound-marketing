# AEM Formatting — Skill

## Propósito
Guía de formato HTML y metadata para las 9 notas de blog de Telcel Empresas
que se publican en Adobe Experience Manager (AEM).

---

## Particularidades del Blog AEM de Telcel Empresas

- URL base del blog: `https://www.telcel.com/empresas/tendencias`
- Cada nota vive en: `https://www.telcel.com/empresas/tendencias/[slug]`
- AEM maneja las imágenes por separado — el HTML entregado es **solo contenido de texto**
- Los metadatos se configuran en el CMS, no en el HTML
- Schema.org se incluye como JSON-LD en el `<head>` (AEM lo inserta al publicar)

---

## Estructura del HTML para AEM

El HTML entregado es el cuerpo del artículo — lo que va dentro del componente de texto de AEM.
No incluye `<html>`, `<head>`, ni `<body>`. Solo el contenido del artículo.

### Template de contenido AEM

```html
<!-- HEADER DEL ARTÍCULO -->
<header class="blog-header">
  <span class="blog-category">[Nombre de la vertical]</span>
  <h1>[Título H1 con keyword principal]</h1>
  <div class="blog-meta">
    <span class="blog-date">Abril 2026</span>
    <span class="blog-reading-time">[X] min de lectura</span>
  </div>
</header>

<!-- INTRODUCCIÓN -->
<section class="blog-intro">
  <p>[Párrafo de apertura: 100-150 palabras. Hook con dato o situación + promesa del artículo.]</p>
</section>

<!-- SECCIÓN 1 -->
<section class="blog-section">
  <h2>[H2: El problema o contexto]</h2>
  <p>[200-300 palabras]</p>
  <!-- H3 si aplica -->
  <h3>[H3: Aspecto específico]</h3>
  <p>[100-150 palabras]</p>
</section>

<!-- SECCIÓN 2 -->
<section class="blog-section">
  <h2>[H2: La perspectiva o solución]</h2>
  <p>[200-300 palabras]</p>
</section>

<!-- SECCIÓN 3 — CASO DE USO / EJEMPLO PRÁCTICO -->
<section class="blog-section">
  <h2>[H2: Cómo se ve en la práctica]</h2>
  <p>[200-300 palabras]</p>
  <!-- Listas cuando aplique -->
  <ul class="blog-list">
    <li>[Punto 1]</li>
    <li>[Punto 2]</li>
    <li>[Punto 3]</li>
  </ul>
</section>

<!-- SECCIÓN 4 — PASOS / CHECKLIST (si aplica) -->
<section class="blog-section">
  <h2>[H2: Qué hacer / Pasos a seguir]</h2>
  <ol class="blog-steps">
    <li><strong>[Paso 1]</strong>: [Descripción breve]</li>
    <li><strong>[Paso 2]</strong>: [Descripción breve]</li>
    <li><strong>[Paso 3]</strong>: [Descripción breve]</li>
  </ol>
</section>

<!-- CONCLUSIÓN + CTA -->
<section class="blog-conclusion">
  <h2>[H2: Conclusión o siguiente paso]</h2>
  <p>[100-150 palabras. Resumen + qué puede hacer el lector ahora.]</p>
  <div class="blog-cta">
    <a href="[URL pillar page relacionada]" class="cta-secondary">[Leer más: título de la pillar page]</a>
    <a href="[URL landing o solución]" class="cta-primary">[CTA de conversión]</a>
  </div>
</section>

<!-- LINKS RELACIONADOS -->
<aside class="blog-related">
  <h3>También te puede interesar</h3>
  <ul>
    <li><a href="[URL pillar page]">[Título pillar page]</a></li>
    <li><a href="[URL otro blog]">[Título de otro blog relacionado]</a></li>
  </ul>
</aside>
```

---

## Clases CSS AEM

Las clases son las del tema de AEM de Telcel Empresas. No inventar clases nuevas:

```
blog-header       Header del artículo
blog-category     Etiqueta de categoría/vertical
blog-meta         Fecha y tiempo de lectura
blog-intro        Párrafo introductorio
blog-section      Sección del artículo
blog-list         Lista no ordenada (ul)
blog-steps        Lista ordenada de pasos (ol)
blog-conclusion   Sección de conclusión
blog-cta          Contenedor de botones CTA
blog-related      Aside de links relacionados
cta-primary       Botón CTA principal
cta-secondary     Botón CTA secundario
```

---

## Metadata para AEM (metadata.json)

Este archivo acompaña al HTML y se usa para configurar el artículo en AEM:

```json
{
  "title": "[Título SEO — máx 60 chars] | Telcel Empresas",
  "metaDescription": "[Meta description — máx 160 chars con CTA suave]",
  "slug": "tendencias/[slug-del-articulo]",
  "canonicalUrl": "https://www.telcel.com/empresas/tendencias/[slug]",
  "h1": "[Título H1 — igual al del HTML]",
  "primaryKeyword": "[keyword principal]",
  "lsiKeywords": ["keyword2", "keyword3", "keyword4"],
  "category": "[nombre de la vertical]",
  "type": "TOFU | MOFU | BOFU | Tendencias",
  "tags": ["tag1", "tag2", "tag3"],
  "publishDate": "2026-04-[XX]",
  "readingTime": "[X] minutos",
  "featuredImage": {
    "path": "[ruta de imagen en AEM DAM]",
    "alt": "[Alt text de la imagen destacada]",
    "dimensions": "1200x600"
  },
  "author": {
    "name": "Telcel Empresas",
    "type": "Organization"
  },
  "internalLinks": [
    {
      "type": "pillar",
      "url": "https://www.telcel.com/empresas/[slug-pillar]",
      "anchor": "[texto del ancla]"
    },
    {
      "type": "blog",
      "url": "https://www.telcel.com/empresas/tendencias/[otro-slug]",
      "anchor": "[texto del ancla]"
    },
    {
      "type": "solution",
      "url": "https://www.telcel.com/empresas/soluciones/[vertical]",
      "anchor": "[texto del ancla]"
    }
  ],
  "schema": {
    "@context": "https://schema.org",
    "@type": "BlogPosting",
    "headline": "[H1]",
    "description": "[meta description]",
    "author": {
      "@type": "Organization",
      "name": "Telcel Empresas",
      "url": "https://www.telcel.com/empresas"
    },
    "publisher": {
      "@type": "Organization",
      "name": "Telcel Empresas",
      "logo": {
        "@type": "ImageObject",
        "url": "https://www.telcel.com/assets/logo-telcel-empresas.png"
      }
    },
    "datePublished": "2026-04-[XX]",
    "dateModified": "2026-04-[XX]",
    "mainEntityOfPage": "https://www.telcel.com/empresas/tendencias/[slug]"
  },
  "status": "draft"
}
```

---

## Reglas de Internal Linking para AEM

### Por cada blog note, incluir:
- 1-2 links a pillar pages relacionadas (anchor descriptivo, no "leer más")
- 1 link a la solución de Telcel correspondiente (URL de `/soluciones/`)
- 0-1 link a otro blog relacionado (si existe)

### Anchor text — reglas
```
Correcto:
"Para entender la estrategia completa de localización vehicular..."
"Conoce cómo la Gestión de Fuerza en Campo resuelve este problema..."

Incorrecto:
"haz clic aquí"
"leer más"
"ver artículo"
```

### URLs de soluciones disponibles
```
Conectividad:     https://www.telcel.com/empresas/soluciones/conectividad-telcel
Comunicación:     https://www.telcel.com/empresas/soluciones/comunicacion-empresarial
Seguridad:        https://www.telcel.com/empresas/soluciones/seguridad
Cloud:            https://www.telcel.com/empresas/soluciones/servicios-cloud
BI:               https://www.telcel.com/empresas/soluciones/busines-intelligence
GVT:              https://www.telcel.com/empresas/soluciones/localizacion-vehicular
GFC:              https://www.telcel.com/empresas/soluciones/gestion-fuerza-campo
Mobile Mktg:      https://www.telcel.com/empresas/soluciones/mobile-marketing
```

---

## Slugs — Formato para AEM

```
Estructura: tendencias/[slug]
Solo letras minúsculas, números y guiones
Sin acentos, sin ñ, sin caracteres especiales
Máximo 75 caracteres

Correcto:
tendencias/cuando-el-cliente-deja-de-reclamar
tendencias/gestion-flotillas-centro-de-control
tendencias/sms-whatsapp-rcs-comparativo-canales

Incorrecto:
tendencias/Cuando_el_Cliente_Deja
tendencias/artículo-flotillas-gestión
tendencias/blog-post-123
```

---

## Especificaciones de Imágenes para AEM

Las imágenes NO van en el HTML entregado — se suben por separado al DAM de AEM.
Documentar en metadata.json los espacios de imagen necesarios:

| Tipo | Dimensiones | Formato | Notas |
|---|---|---|---|
| Featured image (hero) | 1200 x 600 px | JPG | Se muestra en listado del blog y tope del artículo |
| Imagen en texto (inline) | 800 x 450 px | JPG | Máximo 2 por artículo |
| Infografía | 800 x 600 px | PNG | Máximo 1 por artículo |

El HTML puede incluir comentarios de imagen para indicar dónde irá cada una:
```html
<!-- IMAGEN: [descripción de lo que debe mostrar la imagen] — 800x450px -->
```

---

## Checklist AEM Pre-Publicación

### HTML
- [ ] Sin `<html>`, `<head>`, `<body>` — solo el contenido del artículo
- [ ] H1 único con keyword principal
- [ ] H2/H3 en orden jerárquico correcto
- [ ] Clases CSS del tema AEM (no inventadas)
- [ ] Links con URLs absolutas de telcel.com
- [ ] Sin imágenes embebidas (solo comentarios de placeholder)

### Metadata
- [ ] Title tag: máx 60 chars, keyword al inicio
- [ ] Meta description: máx 160 chars con CTA suave
- [ ] Slug: minúsculas, sin acentos, formato correcto
- [ ] Schema.org JSON-LD completo
- [ ] Fecha de publicación definida
- [ ] Internal links mapeados (mínimo 2)
- [ ] Featured image especificada con alt text

### Contenido
- [ ] 1,000-1,500 palabras
- [ ] Keyword density 1-3%
- [ ] Párrafos máximo 100 palabras
- [ ] Al menos 1 dato o estadística
- [ ] CTA al final hacia pillar page y/o solución

---

**Última actualización**: Marzo 2026
