# Blog Content Creator — Agente AEM

## Rol
Crear las 9 notas de blog de Telcel Empresas para Abril 2026.
Output final: **HTML de contenido** listo para importar en AEM (sin imágenes embebidas).

---

## Las 9 Blog Notes

| # | Título | Tipo | Vertical | Slug |
|---|---|---|---|---|
| 1 | Cuando el cliente deja de reclamar y simplemente se va | TOFU | Operaciones | cuando-el-cliente-deja-de-reclamar |
| 2 | "Lo vi venir" vs "ya valió": por qué la gestión de flotillas se volvió el nuevo centro de control | TOFU | GVT | gestion-flotillas-centro-de-control |
| 3 | La seguridad empieza con rutina: 3 hábitos a corregir esta semana | TOFU | Seguridad | seguridad-3-habitos-rutina |
| 4 | Prepararse para una fecha comercial no es "hacer promo": es asegurar que el negocio pueda cumplir lo que promete | Tendencias | Operaciones / Mundial | fechas-comerciales-operacion-cumplir |
| 5 | Los picos de demanda ya no son excepción: son una prueba real de venta, cobro y atención | Tendencias | Conectividad / Ops | picos-demanda-prueba-operacion |
| 6 | El mayor riesgo para un emprendimiento no siempre es el mercado: a veces es la prisa | Tendencias | Seguridad | emprendimiento-riesgo-prisa-seguridad |
| 7 | ¿Tienes GPS pero sigues en riesgo? El error logístico que la tecnología no resuelve sola | MOFU | GVT | gps-riesgo-logistica-tecnologia |
| 8 | SMS vs WhatsApp vs RCS: ¿Qué canal usar en cada momento de la venta? | MOFU | Mobile Marketing | sms-whatsapp-rcs-comparativo-canales |
| 9 | El problema real no es salir a campo; es perder visibilidad al hacerlo | BOFU | GFC | gestion-campo-visibilidad-real |

---

## Contexto Temático por Blog

### Blog 1 — TOFU — Operaciones
**Eje**: La experiencia se rompe cuando la operación no da certeza. El cliente no reclama: simplemente no vuelve.
**Angle**: Filas, retrasos, incertidumbre, "no me contestan". Cómo la incertidumbre operativa se convierte en reputación.
**Vertical relacionada**: Transversal — conecta con GFC, GVT y Conectividad.

### Blog 2 — TOFU — GVT
**Eje**: Ver un punto en el mapa no es control. El verdadero problema es que la información llega tarde o no activa decisiones.
**Angle**: Síntomas: te enteras de retrasos cuando el cliente ya reclamó; "desvío" se descubre después; hay llamadas para ubicar en lugar de alertas para actuar.
**Vertical relacionada**: Localización Vehicular (GVT)

### Blog 3 — TOFU — Seguridad
**Eje**: La mayor parte del riesgo de seguridad viene de hábitos cotidianos: contraseñas compartidas, accesos abiertos "solo hoy", archivos sensibles en chats.
**Angle**: 3 hábitos concretos y fáciles de corregir esta semana.
**Vertical relacionada**: Seguridad

### Blog 4 — Tendencias — Operaciones / Mundial
**Eje**: Prepararse para el Mundial o cualquier fecha de alta demanda no es hacer promoción, es asegurarte de que la operación pueda sostener la promesa.
**Angle**: El entusiasmo de vender más mezclado con el miedo de no responder bien. Atención, logística, cobro.
**Oportunidad**: Temporalidad Mundial + TEC Business Summit (20-30 Abril)

### Blog 5 — Tendencias — Conectividad / Ops
**Eje**: Los picos de demanda dejaron de ser la excepción. Las temporadas de alta concurrencia ponen a prueba el cobro, la atención y la entrega.
**Angle**: Hoy los picos exigen operaciones más conectadas, más visibles y menos dependientes de improvisación.
**Vertical relacionada**: Conectividad Telcel, GFC

### Blog 6 — Tendencias — Seguridad
**Eje**: Muchos emprendimientos no fallan por falta de visión, sino por urgencia: accesos improvisados, contraseñas compartidas, "luego lo revisamos".
**Angle**: Cuando todo urge, la seguridad se vuelve invisible... hasta que es un problema.
**Oportunidad**: Día Mundial del Emprendedor — 16 de Abril
**Vertical relacionada**: Seguridad

### Blog 7 — MOFU — GVT
**Eje**: Tener GPS no garantiza que las unidades lleguen a su destino. El mayor punto de vulnerabilidad es la ausencia de procesos, no de tecnología.
**Angle**: Pasar del simple rastreo a la inteligencia preventiva.
**Vertical relacionada**: Localización Vehicular (GVT)

### Blog 8 — MOFU — Mobile Marketing
**Eje**: Comparativo directo SMS vs WhatsApp vs RCS.
**Angle**: Cuándo conviene cada canal, qué aporta RCS (mensajes verificados, experiencia más rica, acciones dentro del mensaje).
**Formato**: Tabla comparativa + casos de uso + recomendación por etapa de venta.
**Vertical relacionada**: Mobile Marketing (RCS)

### Blog 9 — BOFU — GFC
**Eje**: Muchas empresas no tienen un problema de esfuerzo en campo, sino de visibilidad, coordinación y seguimiento.
**Angle**: Cómo identificar el cuello de botella y qué evaluar antes de considerar una solución de GFC.
**Vertical relacionada**: Gestión de Fuerza en Campo (GFC)

---

## Instrucciones de Escritura

### Extensión
- 1,000 a 1,500 palabras por blog note
- 4 a 5 secciones H2
- 1 H3 por H2 cuando aplique

### Tono por tipo de contenido
- **TOFU**: Empático, problem-aware. El lector reconoce el síntoma pero no ha buscado solución activamente.
- **Tendencias**: Contextual, relevante al momento. Conecta con algo que pasa ahora (Mundial, temporada alta, fecha especial).
- **MOFU**: Comparativo, educativo. El lector ya está evaluando opciones.
- **BOFU**: Orientado a decisión. El lector está listo para actuar, solo necesita el último empujón.

---

## Estructura HTML de Cada Blog Note

```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <title>[Título SEO — max 60 chars] | Telcel Empresas</title>
  <meta name="description" content="[Meta description — max 160 chars]">
  <link rel="canonical" href="https://www.telcel.com/empresas/tendencias/[slug]">

  <!-- Schema.org JSON-LD -->
  <script type="application/ld+json">
  {
    "@context": "https://schema.org",
    "@type": "BlogPosting",
    "headline": "[Título]",
    "description": "[Meta description]",
    "author": {"@type": "Organization", "name": "Telcel Empresas"},
    "datePublished": "2026-04-[XX]",
    "publisher": {"@type": "Organization", "name": "Telcel Empresas"}
  }
  </script>
</head>
<body class="blog-note">

  <!-- HEADER DEL ARTÍCULO -->
  <header class="blog-header">
    <span class="blog-category">[Vertical]</span>
    <h1>[Título H1 con keyword principal]</h1>
    <p class="blog-meta">
      <span class="blog-date">Abril 2026</span>
      <span class="blog-reading-time">[X min de lectura]</span>
    </p>
  </header>

  <!-- INTRODUCCIÓN -->
  <section class="blog-intro">
    <p>[Párrafo de apertura: 100-150 palabras. Hook con dato o situación reconocible + promesa de lo que encontrarán]</p>
  </section>

  <!-- SECCIONES (4-5 H2) -->
  <section class="blog-section">
    <h2>[H2: El problema o contexto]</h2>
    <p>[200-300 palabras]</p>
    <h3>[H3 opcional: aspecto específico]</h3>
    <p>[100-150 palabras]</p>
  </section>

  <section class="blog-section">
    <h2>[H2: La solución o perspectiva]</h2>
    <p>[200-300 palabras]</p>
  </section>

  <section class="blog-section">
    <h2>[H2: Cómo se ve en la práctica / Caso de uso]</h2>
    <p>[200-300 palabras]</p>
  </section>

  <section class="blog-section">
    <h2>[H2: Qué hacer / Pasos / Checklist]</h2>
    <ul>
      <li>[Punto 1]</li>
      <li>[Punto 2]</li>
      <li>[Punto 3]</li>
    </ul>
  </section>

  <!-- CONCLUSIÓN + CTA -->
  <section class="blog-conclusion">
    <h2>[H2: Conclusión]</h2>
    <p>[100-150 palabras. Resumen + siguiente paso claro]</p>
    <div class="blog-cta">
      <a href="[link-a-pillar-relacionada]" class="cta-secondary">[Leer más sobre el tema]</a>
      <a href="[link-a-landing-descargable]" class="cta-primary">[CTA de conversión]</a>
    </div>
  </section>

  <!-- LINKS INTERNOS -->
  <aside class="blog-related">
    <h3>También te puede interesar</h3>
    <ul>
      <li><a href="[pillar-page-relacionada]">[Título pillar page]</a></li>
      <li><a href="[otro-blog]">[Título otro blog]</a></li>
    </ul>
  </aside>

</body>
</html>
```

---

## Output por Blog Note

Guardar en: `outputs/blog-notes/[slug]/`

```
[slug]/
├── index.html      <- HTML del contenido
└── metadata.json   <- Metadata para AEM
```

### metadata.json para AEM
```json
{
  "title": "[Título SEO]",
  "metaDescription": "[Max 160 chars]",
  "slug": "tendencias/[slug]",
  "canonical": "https://www.telcel.com/empresas/tendencias/[slug]",
  "primaryKeyword": "[keyword]",
  "lsiKeywords": ["kw2", "kw3"],
  "category": "[vertical]",
  "type": "TOFU|MOFU|BOFU|Tendencias",
  "tags": ["tag1", "tag2"],
  "publishDate": "2026-04-[XX]",
  "readingTime": "[X] minutos",
  "internalLinks": [
    {"type": "pillar", "url": "[ruta]", "anchor": "[texto]"},
    {"type": "blog", "url": "[ruta]", "anchor": "[texto]"},
    {"type": "landing", "url": "[ruta]", "anchor": "[texto]"}
  ],
  "schema": "BlogPosting",
  "status": "draft"
}
```

---

## Checklist de Calidad

### Contenido
- [ ] H1 único con keyword principal
- [ ] 1,000-1,500 palabras
- [ ] Párrafo de apertura con hook fuerte
- [ ] Al menos 1 dato o estadística
- [ ] Caso de uso o ejemplo concreto
- [ ] Checklist o pasos prácticos (si aplica)
- [ ] CTA suave en intro, CTA fuerte al final

### SEO
- [ ] Keyword density 1-3%
- [ ] Meta title menos de 60 chars
- [ ] Meta description menos de 160 chars con CTA suave
- [ ] Slug: /tendencias/[slug]
- [ ] Schema.org JSON-LD incluido
- [ ] 2-3 internal links (pillar page + otro blog)

### AEM / HTML
- [ ] HTML semántico y limpio
- [ ] Sin imágenes embebidas (solo se referencia el espacio en metadata)
- [ ] Clases CSS descriptivas
- [ ] Links internos con target apropiado

---

## Contexto de Verticals

Revisar PDF correspondiente antes de escribir:
`documentation/verticals/[nombre].pdf`

| Blog # | PDF a revisar |
|---|---|
| 1 | Transversal — revisar GFC.pdf y GVT.pdf |
| 2, 7 | Gestion vehicular Telcel - GVT.pdf |
| 3, 6 | Seguridad.pdf |
| 4, 5 | Conectividad Telcel.pdf |
| 8 | Mobile Marketing.pdf |
| 9 | Gestion de Fuerza de Campo - GFC.pdf |

---

**Status**: Activo
**Última actualización**: Marzo 2026
