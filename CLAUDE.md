# Telcel Empresas - Proyecto Inbound Marketing Abril 2026

## Contexto del Proyecto
Sistema de generación de contenido de Inbound Marketing para **Telcel Empresas**.
Narrativa central: *"En 2026, la complejidad crece y los picos (planeados o no) exponen fragilidades. Operar bien ya no es resolver el día: es construir la operación que aguanta cuando el día se complica."*

**Objetivo**: Generar 20 piezas de contenido que construyan autoridad en conectividad, logística y seguridad, con vista al Mundial y el TEC Business Summit (20-30 Abril).

---

## Verticales de Telcel Empresas

| Vertical | URL | Eje del mes |
|---|---|---|
| Conectividad Telcel | /soluciones/conectividad-telcel | Continuidad operativa |
| Localización Vehicular (GVT) | /soluciones/localizacion-vehicular | Saber qué hacer, no solo dónde |
| Seguridad | /soluciones/seguridad | Operar sin drama |
| Servicios Cloud | /soluciones/servicios-cloud | Menos fricción |
| Comunicación Empresarial | /soluciones/comunicacion-empresarial | No perder contexto |
| Mobile Marketing (RCS) | /soluciones/mobile-marketing | Ser útil en cada momento |
| Gestión de Fuerza en Campo (GFC) | /soluciones/gestion-fuerza-campo | Visibilidad en campo |
| Business Intelligence | /soluciones/busines-intelligence | Decisiones con datos |

**Base URL**: `https://www.telcel.com/empresas`
**URL Blog**: `https://www.telcel.com/empresas/tendencias`

---

## Deliverables: 20 Piezas de Contenido

### Pillar Pages (7) — HubSpot
**Formato de salida: HTML completo con secciones, imágenes placeholder y CTAs**

| # | Título | Vertical |
|---|---|---|
| 1 | 5 preguntas antes de contratar: Cuando tu operación no puede parar | Conectividad |
| 2 | Saber dónde está tu flotilla no te dice qué hacer | Localización (GVT) |
| 3 | Seguridad sin drama: el mínimo que sí cambia la historia | Seguridad |
| 4 | Del caos silencioso a decisiones claras | Servicios Cloud |
| 5 | Cómo evitar retrasos y reclamos en entregas (sin perder control) | GFC / Última milla |
| 6 | ¿Qué canal usar en cada momento de la venta? | Mobile Marketing (RCS) |
| 7 | Si el cobro depende de Internet, tu conectividad es parte de tu caja | Conectividad / 5G |

### Blog Notes (9) — AEM Telcel Empresas
**Formato de salida: HTML solo contenido (sin imágenes embebidas)**

| # | Título | Tipo | Vertical |
|---|---|---|---|
| 1 | Cuando el cliente deja de reclamar y simplemente se va | TOFU | Operaciones |
| 2 | "Lo vi venir" vs "ya valió": por qué la gestión de flotillas se volvió el nuevo centro de control | TOFU | GVT |
| 3 | La seguridad empieza con rutina: 3 hábitos a corregir esta semana | TOFU | Seguridad |
| 4 | Prepararse para una fecha comercial no es "hacer promo" | Tendencias | Operaciones / Mundial |
| 5 | Los picos de demanda ya no son excepción: son una prueba real de venta, cobro y atención | Tendencias | Conectividad |
| 6 | El mayor riesgo para un emprendimiento no siempre es el mercado: a veces es la prisa | Tendencias | Seguridad (Día Emprendedor 16 Abr) |
| 7 | ¿Tienes GPS pero sigues en riesgo? El error logístico que la tecnología no resuelve sola | MOFU | GVT |
| 8 | SMS vs WhatsApp vs RCS: ¿Qué canal usar en cada momento de la venta? | MOFU | Mobile Marketing |
| 9 | El problema real no es salir a campo; es perder visibilidad al hacerlo | BOFU | GFC |

### Newsletters (2) — HubSpot
**Formato de salida: HTML email con imágenes, CTA y personalización**

| # | Título | Tema |
|---|---|---|
| 1 | Cómo la IA empieza a generar valor real en las empresas | Recap TEC Business Summit |
| 2 | El error logístico que la tecnología no resuelve sola | Roundup logística + entrevista Luis Enrique Villatoro (ANERPV) |

### Descargables / Landing Pages (2) — HubSpot
**Formato de salida: (A) HTML landing page con form + (B) HTML visual del descargable (estilo whitepaper)**

| # | Título | Tema |
|---|---|---|
| 1 | Guía: Cómo coordinar tu operación en tiempo real y evitar retrasos en última milla | Push to Talk — coordinación en campo |
| 2 | Checklist: ¿Tu operación está lista para temporada alta? Evalúalo en 5 minutos | Preparación operativa para picos de demanda |

### Boletín (1) — HubSpot
**Formato de salida: HTML email con imágenes, secciones y CTAs**

| # | Edición | Tema |
|---|---|---|
| 1 | Boletín Lanzamiento | Primera edición — compilado mensual Abril 2026 |

---

## Agentes Disponibles

### Cómo funcionan los agentes
Los agentes son archivos AGENT.md con instrucciones especializadas. Se activan diciendo:
*"Usando el agente [nombre], crea [contenido]"* o referenciando el archivo AGENT.md antes de dar la instrucción.

| Agente | Archivo | Responsabilidad |
|---|---|---|
| Pillar Page Strategist | `agents/pillar-pages/AGENT.md` | 7 pillar pages HTML para HubSpot |
| Blog Content Creator | `agents/blog-notes/AGENT.md` | 9 notas de blog HTML para AEM |
| Email Strategist | `agents/newsletters/AGENT.md` | 2 newsletters HTML para HubSpot |
| Landing Page Creator | `agents/landing-pages/AGENT.md` | 2 landing pages + descargables HTML |
| Boletín Editor | `agents/boletines/AGENT.md` | 1 boletín mensual HTML |

---

## Skills Disponibles

| Skill | Archivo | Uso |
|---|---|---|
| Copywriting | `skills/copywriting.md` | Voz, tono y estructura de escritura |
| SEO Optimization | `skills/seo-optimization.md` | Keywords, metadata, estructura SEO |
| HubSpot Formatting | `skills/hubspot-formatting.md` | HTML y módulos para HubSpot |
| AEM Formatting | `skills/aem-formatting.md` | HTML y metadata para AEM |
| Content Strategy | `skills/content-strategy.md` | Topic clusters y estrategia |

---

## Formato de Output por Tipo

### Pillar Pages (HubSpot)
```
outputs/pillar-pages/[slug]/
├── index.html          <- HTML completo listo para HubSpot
└── metadata.json       <- SEO metadata
```

### Blog Notes (AEM)
```
outputs/blog-notes/[slug]/
├── index.html          <- HTML del contenido (sin imágenes)
└── metadata.json       <- Metadata + schema.org para AEM
```

### Newsletters (HubSpot)
```
outputs/newsletters/[slug]/
├── email.html          <- HTML del email completo
└── brief.txt           <- Subject line, preheader, notas
```

### Landing Pages + Descargables (HubSpot)
```
outputs/landing-pages/[slug]/
├── landing.html        <- Página de captura con form
├── downloadable.html   <- Contenido del descargable (whitepaper/checklist)
└── thank-you.html      <- Página de agradecimiento post-form
```

### Boletín (HubSpot)
```
outputs/boletines/boletin-lanzamiento/
├── email.html          <- HTML del boletín completo
└── brief.txt           <- Subject, preheader, notas editoriales
```

---

## Estándares de Contenido

### Voz y Tono (Telcel Empresas)
- Profesional pero directo: sin fluff, sin palabras vacías
- Orientado a operación: habla de procesos, no de tecnología por tecnología
- Audiencia: dueños de negocio, directores de operaciones, gerentes de logística, CTOs
- Evitar: superlatives vacíos, promesas sin datos, jerga técnica innecesaria

### SEO
- Primary keyword density: 1-3%
- H1: único, contiene palabra clave
- Meta description: menos de 160 caracteres
- Title tag: menos de 60 caracteres
- Internal links: 3-5 por pieza

### HTML Output
- Clases CSS genéricas y semánticas (compatibles con HubSpot/AEM)
- Imágenes con alt descriptivo y src como placeholder comentado
- Mobile-first structure
- Sin style inline excesivo

---

## Recursos de Referencia

- Verticales detalladas: `documentation/verticals/[nombre].pdf`
- UI Kit Telcel: `documentation/brand/ui-kit-telcel2025.pdf`
- Plan de Medios: `documentation/media-plan/Planeación inbound_abril_2026.pptx`
- URLs de soluciones: `documentation/url/url.txt`

---

## Estado del Proyecto

| Tipo | Total | Completados |
|---|---|---|
| Pillar Pages | 7 | 0 |
| Blog Notes | 9 | 0 |
| Newsletters | 2 | 0 |
| Landing Pages | 2 | 0 |
| Boletín | 1 | 0 |
| **Total** | **20** | **0** |

**Última actualización**: Marzo 2026
**Responsable**: Court Avenue Team
