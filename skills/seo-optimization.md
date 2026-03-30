# 🔍 SEO Optimization Skill - Telcel Empresas

## Propósito
Framework de SEO para garantizar que todo contenido esté optimizado para rankings y organización de búsqueda.

---

## 🎯 SEO Strategy (Visión General)

### Topic Clustering Model
```
PILLAR PAGES (Temas amplios, 3000-5000 palabras)
    ↓
CLUSTER CONTENT (Blog notes específicas, 1500-2500 palabras)
    ↓
Todas enlazadas internamente estratégicamente
```

**Beneficio**: Google entiende estructura de contenido → mejores rankings

### Keyword Strategy
1. **Primary Keywords** (volumen medio, conversión alta)
   - Usadas en Pillar Pages
   - Aparecer en H1, meta title, intro

2. **Long-tail Keywords** (volumen bajo, intención clara)
   - Usadas en Blog Posts
   - Menos competencia, más calificados

3. **LSI Keywords** (variaciones semánticas)
   - Distribuidas naturalmente
   - No forzadas, dan contexto

**Ejemplo**:
```
Pillar: "Cloud Computing" (Primary: "cloud computing for enterprises")

Blog 1: "Cloud migration" (Long-tail: "how to migrate to cloud without downtime")
Blog 2: "Cloud costs" (Long-tail: "reduce cloud costs 40%")
Blog 3: "Cloud security" (Long-tail: "cloud security best practices")

LSI en todos: {infrastructure, deployment, scalability, reliability}
```

---

## 🔧 On-Page SEO Checklist

### Title Tag
- **Largo**: 50-60 caracteres (se corta después)
- **Estructura**: [Palabra clave] | [Benefit/Topic] | Telcel Empresas
- **Incluir**: Primary keyword al inicio
- **Evitar**: Keyword stuffing, clickbait

**Ejemplos**:
```
✅ "Cloud Migration Guide: Avoid 5 Common Mistakes | Telcel"
❌ "Cloud Cloud Cloud Guide Cloud Mistakes | Telcel"
❌ "DOCTORS HATE HIM: One Cloud Trick Changes Everything!!!"
```

### Meta Description
- **Largo**: 150-160 caracteres
- **Estructura**: Problema + Promesa + CTA suave
- **Incluir**: Primary keyword natural (no forced)
- **Evitar**: Truncamiento que corte idea

**Ejemplo**:
```
✅ "Aprende los 5 errores más costosos en migración a cloud. 
   Estrategia probada con 500+ empresas. Guía gratuita."

❌ "Cloud cloud migration errors mistakes guide telcel"
```

### H1 (Heading 1)
- **Cantidad**: 1 por página (CRÍTICO)
- **Incluir**: Primary keyword natural
- **Largo**: 30-60 caracteres
- **Diferente del Title Tag**: Pero relacionado

**Ejemplo**:
```
Title Tag: "Cloud Migration Mistakes | Telcel"
H1: "5 Errores en Migración a Cloud (y cómo evitarlos)"
```

### H2/H3 Structure
- **H2**: 4-6 por página (secciones principales)
- **H3**: 1-2 por H2 (subsecciones)
- **Jerarquía**: H1 → H2 → H3 (nunca saltar)
- **Keywords**: LSI keywords en headers

**Ejemplo estructura**:
```
H1: 5 Errores en Migración a Cloud
    ├─ H2: Diferencia entre IaaS y PaaS
    │   ├─ H3: Casos donde PaaS falla
    │   └─ H3: Cuándo usar IaaS
    ├─ H2: Planificación insuficiente
    ├─ H2: No elegir el proveedor correcto
    ├─ H2: Migrar todo de una vez
    └─ H2: Conclusión + CTA
```

### URL Slug
- **Estructura**: `/blog/yyyy/mm/keyword-slug` (para blogs)
- **Keyword**: Incluir 1-2 palabras clave
- **Legible**: Guiones, sin símbolos, sin números (excepto año)
- **Corto**: <75 caracteres

**Ejemplos**:
```
✅ /blog/2025/04/cloud-migration-5-mistakes
✅ /pillar-pages/cloud-computing-for-enterprises
❌ /blog/2025/article-123-about-stuff
❌ /blog/cloud%20migration%20mistakes%20for%20companies
```

### Keyword Density
- **Palabra clave principal**: 1-3% (en párrafos, no forzado)
- **LSI keywords**: Distribuidas naturalmente
- **Cálculo**: (veces que aparece / total palabras) × 100

**Ejemplo** (1500 palabras):
```
Palabra clave "cloud migration" = 1-3% 
= 15-45 veces máximo en 1500 palabras
= 1 cada 30-100 palabras (natural)
```

### Word Count
- **Blog Posts**: 1500-2500 palabras
- **Pillar Pages**: 3000-5000 palabras
- **Landing Pages**: 500-800 palabras
- **Mínimo**: 300 palabras (para que Google considere)

---

## 🔗 Internal Linking Strategy

### Reglas
1. **Anchor text descriptivo**: No "click here", usar contexto
2. **Máximo 5-7 links internos** por página (no abrumar)
3. **Relevancia semántica**: Link solo si es relevante
4. **Mix de targets**: Links a pillar pages + blogs + landing pages
5. **Profundidad**: Linkar tanto a página principal como a interiores

### Estructura de Linking

**De Blog Post a Pillar Page**:
```markdown
Para estrategia más completa, consulta 
[nuestra guía de Cloud Computing](link-a-pillar).
```

**De Pillar Page a Blog Posts**:
```markdown
Aprende más sobre [cómo evitar errores de migración](link-a-blog-1).

Para profundizar en seguridad cloud, 
[consulta este análisis](link-a-blog-2).
```

**De Blog a Landing Page**:
```markdown
¿Listo para migrar? [Descarga nuestra guía gratuita](link-landing).
```

### Internal Linking Map
Ejemplo para Pillar "Cloud Computing":

```json
{
  "pillar_page": "/pillar-pages/cloud-computing",
  "links_out_to_blogs": [
    "/blog/2025/04/cloud-migration-5-mistakes",
    "/blog/2025/04/reduce-cloud-costs",
    "/blog/2025/04/cloud-security-best-practices",
    "/blog/2025/04/multi-cloud-strategy"
  ],
  "links_to_landing": [
    "/landing/cloud-ebook"
  ],
  "links_to_webinar": [
    "/landing/webinar-cloud-strategy"
  ]
}
```

---

## 🖼️ Image SEO

### File Naming
```
❌ image123.jpg
❌ screenshot.png
✅ cloud-migration-planning-checklist.jpg
✅ zero-trust-architecture-diagram.png
```

### Alt Text
- **Propósito**: Describir imagen para SEO + accessibility
- **Largo**: 50-125 caracteres
- **Incluir**: Palabra clave si es natural
- **No**: Repetir keyword forzadamente

**Ejemplos**:
```
✅ "Diagrama de arquitectura Zero Trust con 5 capas de seguridad"
✅ "Checklist de migración a cloud con 12 pasos"
❌ "Imagen de cloud"
❌ "Cloud cloud cloud seguridad cloud"
```

### Image Optimization
- **Formato**: JPG para fotos, PNG para gráficos, SVG para iconos
- **Tamaño**: <150KB por imagen (usando TinyPNG.com)
- **Dimensiones**: 
  - Featured image: 1200x600px
  - Inline images: 800x400px
  - Infografías: 1000x800px máximo

---

## 📊 Technical SEO Basics

### Page Speed
- **Goal**: <3 segundos load time
- **Herramientas**: PageSpeed Insights, GTmetrix
- **Optimizaciones**: 
  - Imágenes comprimidas
  - CSS/JS minificado
  - Caching habilitado
  - CDN si aplica

### Mobile Responsiveness
- **Mobile-first indexing**: Google prioriza versión mobile
- **Testing**: Usar Mobile-Friendly Test de Google
- **Viewport**: Incluir meta tag viewport

### Core Web Vitals
- **LCP** (Largest Contentful Paint): <2.5 segundos
- **FID** (First Input Delay): <100 ms
- **CLS** (Cumulative Layout Shift): <0.1

---

## 📐 Structured Data (Schema.org)

### Article Schema (para blogs)
```json
{
  "@context": "https://schema.org",
  "@type": "BlogPosting",
  "headline": "5 Errores en Migración a Cloud",
  "description": "Meta description",
  "image": "featured-image-url",
  "author": {
    "@type": "Person",
    "name": "Author Name"
  },
  "datePublished": "2025-04-15",
  "dateModified": "2025-04-15"
}
```

### Organization Schema (en homepage)
```json
{
  "@context": "https://schema.org",
  "@type": "Organization",
  "name": "Telcel Empresas",
  "url": "https://telcelempresarios.com.mx",
  "logo": "logo-url",
  "description": "Soluciones de comunicación para empresas"
}
```

**Herramienta**: Google Structured Data Testing Tool

---

## 🔄 Linking Profile Strategy

### External Links (Outbound)
- **Cantidad**: 2-5 por artículo
- **Autoridad**: Link solo a sitios con alto DA (domain authority)
- **Relevancia**: Link debe ser contextual
- **Texto ancla**: Descriptivo

**Ejemplo**:
```markdown
Según [este estudio de Gartner](link-a-gartner), 75% de migraciones...
```

### Backlinks (Inbound)
- **No podemos controlar**, pero SEO trata sobre ganarse links
- **Estrategia**: Crear contenido tan bueno que otros quieran linkearlo
- **Tácticas**: Mencionar a influencers, estudios originales, datos únicos

---

## ✅ SEO Checklist Pre-Publicación

### Fundamentals
- [ ] H1 único, contiene palabra clave
- [ ] Title tag <60 caracteres
- [ ] Meta description <160 caracteres
- [ ] Slug SEO-friendly
- [ ] URL canonizada (si es necesario)

### Content
- [ ] 1500+ palabras (blogs)
- [ ] Keyword density 1-3% (palabra clave)
- [ ] LSI keywords distribuidos
- [ ] H2/H3 estructura lógica
- [ ] Párrafos <100 palabras
- [ ] Puntuación y ortografía impecables

### Links
- [ ] 3-5 internal links con anchor text descriptivo
- [ ] 2-5 external links a autoridades
- [ ] Links a pillar pages (si blog)
- [ ] Links a landing pages (si aplica)

### Media
- [ ] Featured image optimizada <150KB
- [ ] Inline images con alt text
- [ ] Imágenes nombradas SEO-friendly
- [ ] No más de 5 imágenes

### Technical
- [ ] Mobile responsive (prueba en móvil)
- [ ] Page speed <3 segundos
- [ ] Schema.org JSON-LD incluido
- [ ] No broken links internos
- [ ] Robots.txt configurado correctamente

### Conversion
- [ ] CTA principal clara
- [ ] Button visual destaca
- [ ] Link a landing page descargable
- [ ] Form visible (si aplica)

---

## 🚀 SEO Tools Recomendados

### Análisis
- **Ahrefs** o **SEMrush**: Análisis de keywords, backlinks
- **Google Search Console**: Problemas indexación, keywords reales
- **Ubersuggest**: Keyword research económico

### Optimización
- **Yoast SEO** (WordPress): Análisis on-page
- **TinyPNG**: Comprimir imágenes
- **Google PageSpeed Insights**: Velocidad página

### Monitoreo
- **Google Analytics**: Tráfico, comportamiento usuarios
- **Google Search Console**: Rankings, clicks, posición
- **Rank Tracker**: Monitorear posiciones de keywords

---

## 📈 Métricas de Éxito SEO

### Por Métrica
- **Impressions**: ¿Aparecemos en búsqueda? (Target: 1000+)
- **CTR**: ¿Hacemos click atractivos? (Target: 3-5%)
- **Position**: ¿Dónde estamos? (Target: Top 3-5 primeros)
- **Traffic**: ¿Llegan usuarios? (Target: 500+ mensuales por blog)

### Timeframe
- **Semanas 1-4**: Indexación + visibilidad inicial
- **Meses 2-3**: CTR comienza a mejorar
- **Meses 3-6**: Rankings para long-tail keywords
- **Meses 6+**: Rankings para keywords principales

---

## 🎓 Conceptos SEO Clave

| Concepto | Definición | Implicación |
|----------|-----------|-----------|
| **DA (Domain Authority)** | 1-100 score del dominio | Sitios con DA alto ranquean mejor |
| **PA (Page Authority)** | 1-100 score de página | Página individual puede tener alto PA |
| **Indexación** | Google incluye página en índice | Sin indexación, no rankea |
| **Crawl Budget** | Cuántas páginas Google rastrear | Sitios grandes necesitan optimizar |
| **Snippet** | Los 160 caracteres en resultado búsqueda | Afecta CTR |
| **Featured Snippet** | Resultado destacado (posición 0) | Gran traffic, pero puede reducir clicks |

---

**Última actualización**: Marzo 2025
**Propietario**: Telcel Empresas SEO Team
