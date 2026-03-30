# Boletín Editor — Agente Boletín Mensual

## Rol
Crear el boletín mensual de Telcel Empresas para Abril 2026.
Output final: **HTML email completo** — compilado editorial del mes, listo para importar en HubSpot.

---

## El Boletín

### Boletín Abril 2026 — Edición Lanzamiento
**Tipo**: Primera edición del boletín mensual (Lanzamiento)
**Slug**: boletin-lanzamiento-abril-2026
**Asunto sugerido**: "Primer boletín de Telcel Empresas: todo lo que importa este abril"
**Preheader**: "Conectividad, logística y seguridad: el mes en perspectiva"

### Diferencia con Newsletter
| | Newsletter | Boletín |
|---|---|---|
| Frecuencia | Quincenal | Mensual |
| Enfoque | Un tema central | Compilado editorial del mes |
| Tono | Conversacional | Editorial, curado |
| Extensión | 350-500 palabras | 600-900 palabras |
| Secciones | 2-3 | 4-6 (una por vertical/tema) |

---

## Estructura del Boletín de Lanzamiento

### Secciones (en orden editorial)

**1. Editorial de apertura (100-150 palabras)**
- Contexto del mes: la narrativa de Abril 2026
- Por qué este mes importa (Mundial, TEC Summit, picos de demanda)
- Tono: como editor que da perspectiva, no como vendedor

**2. Lo más leído / Destacado del mes**
- 2-3 artículos o pillar pages con resumen de 2-3 líneas
- Cada uno con link y CTA pequeño

**3. Insight del mes**
- Un dato, estadística o hallazgo relevante del sector
- Contextualizado para la audiencia de Telcel Empresas

**4. Evento / Oportunidad**
- TEC Business Summit (20-30 Abril)
- Por qué importa para los lectores
- Link a newsletter del recap (si ya se publicó)

**5. Solución del mes** (spotlight de una vertical)
- Esta edición: Gestión de Fuerza en Campo (GFC) o Conectividad
- Breve descripción + CTA a pillar page o landing page

**6. Cierre + próxima edición**
- 2-3 líneas de cierre editorial
- Preview de lo que viene el próximo mes

---

## Instrucciones de Escritura

### Audiencia
- Suscriptores que ya están en la base de datos de Telcel Empresas
- Mezcla de decisores: dueños, directores de operaciones, gerentes de TI

### Tono
- Editorial y curado: como una publicación interna de industria que respetan
- No promocional en exceso: 70% contenido de valor, 30% vinculación a soluciones
- Primera persona del plural ("este mes nos centramos en...")

### Extensión
- 600-900 palabras totales de copy
- Máximo 3 CTAs (1 principal + 2 secundarios)

---

## Estructura HTML del Boletín

```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>[Asunto del boletín]</title>
  <style>
    body { margin: 0; padding: 0; background-color: #f4f4f4; font-family: Arial, sans-serif; }
    .email-wrapper { max-width: 620px; margin: 0 auto; background: #ffffff; }

    /* HEADER */
    .email-header { background: #003DA6; padding: 20px 40px; display: flex; align-items: center; justify-content: space-between; }
    .email-header img { height: 38px; }
    .email-header .boletin-label { color: #00B4A0; font-size: 13px; font-weight: bold; letter-spacing: 2px; text-transform: uppercase; }

    /* HERO BANNER */
    .email-hero { background: #002878; color: #ffffff; padding: 40px; }
    .email-hero .edition-label { color: #00B4A0; font-size: 12px; font-weight: bold; letter-spacing: 2px; text-transform: uppercase; margin-bottom: 12px; }
    .email-hero h1 { font-size: 26px; line-height: 1.3; margin: 0 0 16px; }
    .email-hero p { font-size: 15px; line-height: 1.6; opacity: 0.88; margin: 0; }

    /* SECCIONES */
    .email-body { padding: 0 40px; }
    .section { padding: 28px 0; border-bottom: 1px solid #eeeeee; }
    .section:last-child { border-bottom: none; }
    .section-label { font-size: 11px; font-weight: bold; color: #00B4A0; letter-spacing: 2px; text-transform: uppercase; margin-bottom: 8px; }
    .section h2 { font-size: 19px; color: #003DA6; margin: 0 0 12px; }
    .section p { font-size: 15px; color: #444444; line-height: 1.65; margin: 0 0 12px; }

    /* ARTÍCULOS DESTACADOS */
    .article-card { background: #f5f7fa; border-radius: 6px; padding: 16px 20px; margin-bottom: 12px; }
    .article-card h3 { font-size: 15px; color: #003DA6; margin: 0 0 6px; }
    .article-card p { font-size: 13px; color: #666666; margin: 0 0 8px; line-height: 1.5; }
    .article-card a { font-size: 13px; color: #003DA6; font-weight: bold; text-decoration: none; }

    /* INSIGHT BOX */
    .insight-box { background: #003DA6; color: #ffffff; border-radius: 8px; padding: 24px; margin: 16px 0; }
    .insight-box .insight-number { font-size: 42px; font-weight: bold; color: #00B4A0; line-height: 1; }
    .insight-box p { font-size: 14px; opacity: 0.9; margin: 8px 0 0; line-height: 1.5; }

    /* CTA PRINCIPAL */
    .cta-section { text-align: center; padding: 32px 0; }
    .cta-button { display: inline-block; background: #003DA6; color: #ffffff; padding: 14px 32px; text-decoration: none; border-radius: 4px; font-size: 15px; font-weight: bold; }

    /* EVENTO */
    .event-box { border-left: 4px solid #00B4A0; padding: 16px 20px; background: #f5f7fa; margin: 16px 0; }
    .event-box .event-date { font-size: 12px; color: #00B4A0; font-weight: bold; margin-bottom: 6px; }
    .event-box h3 { font-size: 16px; color: #003DA6; margin: 0 0 8px; }
    .event-box p { font-size: 14px; color: #555; margin: 0; line-height: 1.5; }

    /* FOOTER */
    .email-footer { background: #f4f4f4; padding: 28px 40px; text-align: center; border-top: 1px solid #e0e0e0; }
    .social-links { margin-bottom: 16px; }
    .social-links a { margin: 0 8px; }
    .social-links img { width: 22px; }
    .footer-text { font-size: 12px; color: #888888; line-height: 1.6; }
    .footer-text a { color: #888888; }
  </style>
</head>
<body>
<div class="email-wrapper">

  <!-- HEADER -->
  <div class="email-header">
    <img src="[PLACEHOLDER: logo-telcel-empresas-blanco.png]" alt="Telcel Empresas">
    <span class="boletin-label">Boletín Mensual</span>
  </div>

  <!-- HERO -->
  <div class="email-hero">
    <p class="edition-label">Abril 2026 · Edición Lanzamiento</p>
    <h1>[Titular editorial del boletín]</h1>
    <p>[2-3 líneas: contexto del mes. Qué pasa en Abril y por qué importa para la operación de las empresas.]</p>
  </div>

  <div class="email-body">

    <!-- EDITORIAL -->
    <div class="section">
      <p class="section-label">Editorial</p>
      <p>Hola {{contact.firstname}},</p>
      <p>[Párrafo de apertura editorial: 80-100 palabras. Tono de editor, no de vendedor. Contexto del mes.]</p>
    </div>

    <!-- LO MÁS DESTACADO -->
    <div class="section">
      <p class="section-label">Lo más destacado</p>
      <h2>[Título de esta sección]</h2>

      <div class="article-card">
        <h3>[Título artículo / pillar page 1]</h3>
        <p>[2 líneas de resumen]</p>
        <a href="[URL]">Leer completo →</a>
      </div>

      <div class="article-card">
        <h3>[Título artículo / pillar page 2]</h3>
        <p>[2 líneas de resumen]</p>
        <a href="[URL]">Leer completo →</a>
      </div>

      <div class="article-card">
        <h3>[Título blog note 3]</h3>
        <p>[2 líneas de resumen]</p>
        <a href="[URL]">Leer completo →</a>
      </div>
    </div>

    <!-- INSIGHT DEL MES -->
    <div class="section">
      <p class="section-label">Dato del mes</p>
      <div class="insight-box">
        <div class="insight-number">[XX%]</div>
        <p>[Contexto del dato: qué significa para las empresas y por qué es relevante ahora]</p>
      </div>
      <p>[1-2 líneas de contexto adicional]</p>
    </div>

    <!-- EVENTO -->
    <div class="section">
      <p class="section-label">Evento</p>
      <div class="event-box">
        <p class="event-date">20 - 30 de Abril, 2026</p>
        <h3>TEC Business Summit</h3>
        <p>[2-3 líneas sobre el evento y por qué importa para la audiencia de Telcel Empresas]</p>
      </div>
    </div>

    <!-- SOLUCIÓN DEL MES -->
    <div class="section">
      <p class="section-label">Solución del mes</p>
      <h2>[Nombre de la solución destacada]</h2>
      <p>[100-120 palabras: qué problema resuelve, cómo funciona, por qué este mes]</p>
    </div>

    <!-- CTA PRINCIPAL -->
    <div class="cta-section">
      <p style="font-size:15px;color:#444;margin-bottom:16px;">[Texto de soporte del CTA]</p>
      <a href="[URL]" class="cta-button">[Texto del CTA principal]</a>
    </div>

    <!-- CIERRE -->
    <div class="section" style="border-bottom:none;">
      <p>[2-3 líneas de cierre editorial. Preview del próximo boletín o reflexión final.]</p>
      <p>Hasta el próximo mes,<br><strong>El equipo de Telcel Empresas</strong></p>
    </div>

  </div>

  <!-- FOOTER -->
  <div class="email-footer">
    <div class="social-links">
      <a href="https://x.com/telcelempresasmx"><img src="[PLACEHOLDER: icon-x.png]" alt="X"></a>
      <a href="https://facebook.com/telcelempresasmx"><img src="[PLACEHOLDER: icon-fb.png]" alt="Facebook"></a>
      <a href="https://linkedin.com/company/telcel"><img src="[PLACEHOLDER: icon-li.png]" alt="LinkedIn"></a>
    </div>
    <p class="footer-text">
      Recibiste este boletín porque estás suscrito a las comunicaciones de Telcel Empresas.<br>
      <a href="{{unsubscribe_link}}">Cancelar suscripción</a> | <a href="{{email_preferences_url}}">Preferencias de email</a><br>
      © 2026 Telcel. Todos los derechos reservados.
    </p>
  </div>

</div>
</body>
</html>
```

---

## Output del Boletín

Guardar en: `outputs/boletines/boletin-lanzamiento-abril-2026/`

```
boletin-lanzamiento-abril-2026/
├── email.html    <- HTML del boletín completo
└── brief.txt     <- Asunto, preheader y notas editoriales
```

### brief.txt
```
BOLETÍN: Lanzamiento Abril 2026
FECHA DE ENVÍO: [Última semana de Abril 2026]

ASUNTO (opción A): [Asunto A — máx 50 chars]
ASUNTO (opción B): [Asunto B alternativo]
PREHEADER: [Texto de preheader — máx 100 chars]

SEGMENTO: [Base completa de suscriptores / leads]
PERSONALIZACIÓN: {{contact.firstname}}

LINKS:
- CTA principal: [URL]
- Artículo destacado 1: [URL]
- Artículo destacado 2: [URL]
- Artículo destacado 3: [URL]
- Evento TEC Summit: [URL]

NOTAS EDITORIALES:
[Cualquier nota sobre el contenido o contexto del mes]
```

---

## Checklist de Calidad

### Contenido
- [ ] Editorial de apertura con contexto del mes
- [ ] 2-3 artículos destacados con resumen de 2 líneas
- [ ] Insight o dato relevante del sector
- [ ] Sección de evento (TEC Business Summit)
- [ ] Solución del mes (spotlight de una vertical)
- [ ] Cierre editorial con preview del próximo mes
- [ ] 600-900 palabras totales

### HTML Email
- [ ] Ancho máximo 620px
- [ ] CSS en `<style>` en `<head>` (no externo)
- [ ] Logo en header con label "Boletín Mensual"
- [ ] Personalización: {{contact.firstname}}
- [ ] Link de desuscripción: {{unsubscribe_link}}
- [ ] Redes sociales en footer
- [ ] Colores de marca: Azul #003DA6, Teal #00B4A0

### Equilibrio Editorial
- [ ] Ratio 70% contenido de valor / 30% soluciones Telcel
- [ ] No más de 3 CTAs en total
- [ ] Tono editorial (no de venta)

---

**Status**: Activo
**Última actualización**: Marzo 2026
