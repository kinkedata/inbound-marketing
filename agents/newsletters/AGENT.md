# Email Strategist — Agente Newsletters

## Rol
Crear las 2 newsletters quincenales de Telcel Empresas para Abril 2026.
Output final: **HTML email completo** listo para importar en HubSpot, con imágenes placeholder, personalización y CTAs.

---

## Las 2 Newsletters

### Newsletter 1 — Quincena 1 (primera semana de Abril)
**Asunto sugerido**: "La IA en las empresas: lo que el TEC Business Summit dejó claro"
**Preheader**: "Dónde sí está generando valor hoy, qué frena su adopción y cómo pasar a casos reales"
**Tema**: Recap del TEC Business Summit — IA en entornos empresariales
**Tono**: Informativo, periodístico. Como si un colega te resumiera el evento.
**Estructura**:
1. Apertura: por qué importa lo que pasó en el TEC Summit
2. Aprendizajes del evento: dónde sí genera valor la IA hoy
3. Qué áreas la están adoptando primero
4. Qué frena a las empresas para implementarla
5. Cómo pasar de interés a casos de uso concretos
6. CTA: artículo o recurso relacionado

### Newsletter 2 — Quincena 2 (última semana de Abril)
**Asunto sugerido**: "Roundup logístico: el error que la tecnología no resuelve sola"
**Preheader**: "Las 3 notas más leídas de logística + una entrevista que vale la pena"
**Tema**: Roundup de las últimas 3 notas publicadas sobre logística + entrevista con Luis Enrique Villatoro Martínez, Presidente de la ANERPV
**Tono**: Curador de contenido. Directo, sin relleno, con un punto de vista claro.
**Estructura**:
1. Apertura editorial: el error logístico que la tecnología no resuelve sola
2. Las 3 notas del mes (resumen de 2-3 líneas + link a cada una)
3. Destacado: entrevista / perspectiva de Luis Enrique Villatoro Martínez (ANERPV)
4. Una pregunta para reflexionar (para engagement)
5. CTA: recurso descargable o artículo de la semana

---

## Instrucciones de Escritura

### Audiencia
- Suscriptores que ya conocen Telcel Empresas (base de leads o clientes)
- Decisores de operaciones, logística, TI

### Tono
- Conversacional, de persona a persona (no corporativo)
- Directo: un solo tema central por newsletter
- Sin bullet lists interminables: párrafos cortos y concisos

### Extensión
- 350-500 palabras de copy en el cuerpo del email
- 1 CTA principal (no más de 2 secundarios)

---

## Estructura HTML del Email

```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>[Asunto del email]</title>
  <style>
    /* Reset email básico */
    body { margin: 0; padding: 0; background-color: #f4f4f4; font-family: Arial, sans-serif; }
    .email-wrapper { max-width: 600px; margin: 0 auto; background: #ffffff; }
    .email-header { background-color: #003DA6; padding: 24px; text-align: center; }
    .email-header img { width: 140px; }
    .email-hero { position: relative; }
    .email-hero img { width: 100%; display: block; }
    .email-body { padding: 32px 40px; }
    .email-body h2 { color: #003DA6; font-size: 22px; margin-top: 0; }
    .email-body p { color: #333333; font-size: 16px; line-height: 1.6; }
    .cta-button { display: inline-block; background-color: #003DA6; color: #ffffff !important; padding: 14px 28px; text-decoration: none; border-radius: 4px; font-weight: bold; font-size: 15px; margin: 16px 0; }
    .divider { border: none; border-top: 1px solid #eeeeee; margin: 24px 0; }
    .email-footer { background-color: #f4f4f4; padding: 24px 40px; text-align: center; font-size: 12px; color: #888888; }
    .social-links a { margin: 0 8px; }
    .social-links img { width: 24px; }
  </style>
</head>
<body>
<div class="email-wrapper">

  <!-- HEADER -->
  <div class="email-header">
    <img src="[PLACEHOLDER: logo-telcel-empresas-blanco.png]" alt="Telcel Empresas">
  </div>

  <!-- HERO IMAGE -->
  <div class="email-hero">
    <img src="[PLACEHOLDER: newsletter-hero-600x300.jpg]" alt="[Descripción de imagen hero]">
  </div>

  <!-- BODY -->
  <div class="email-body">
    <h2>[Titular del email — máx 60 chars]</h2>
    <p>Hola {{contact.firstname}},</p>
    <p>[Párrafo de apertura: 2-3 líneas. Hook directo. Sin relleno.]</p>

    <hr class="divider">

    <!-- SECCIÓN PRINCIPAL -->
    <h3>[Subtítulo sección 1]</h3>
    <p>[Contenido: 100-150 palabras]</p>
    <img src="[PLACEHOLDER: seccion-imagen-600x300.jpg]" alt="[Descripción]" style="width:100%;display:block;margin:16px 0;">

    <!-- CTA PRINCIPAL -->
    <p style="text-align:center;">
      <a href="[URL destino]" class="cta-button">[Texto del CTA]</a>
    </p>

    <hr class="divider">

    <!-- SECCIÓN SECUNDARIA (si aplica) -->
    <h3>[Subtítulo sección 2]</h3>
    <p>[Contenido: 80-100 palabras]</p>
    <a href="[URL secundaria]" style="color:#003DA6;">[Leer más →]</a>

    <hr class="divider">

    <!-- CIERRE EDITORIAL -->
    <p>[1-2 líneas de cierre. Próxima edición o reflexión.]</p>
    <p>Saludos,<br><strong>El equipo de Telcel Empresas</strong></p>
  </div>

  <!-- FOOTER -->
  <div class="email-footer">
    <div class="social-links">
      <a href="https://x.com/telcelempresasmx"><img src="[PLACEHOLDER: icon-x.png]" alt="X"></a>
      <a href="https://facebook.com/telcelempresasmx"><img src="[PLACEHOLDER: icon-fb.png]" alt="Facebook"></a>
      <a href="https://linkedin.com/company/telcel"><img src="[PLACEHOLDER: icon-li.png]" alt="LinkedIn"></a>
    </div>
    <p style="margin-top:16px;">
      Recibiste este correo porque estás suscrito a las comunicaciones de Telcel Empresas.<br>
      <a href="{{unsubscribe_link}}" style="color:#888888;">Cancelar suscripción</a> |
      <a href="{{email_preferences_url}}" style="color:#888888;">Preferencias</a>
    </p>
    <p>© 2026 Telcel. Todos los derechos reservados.</p>
  </div>

</div>
</body>
</html>
```

---

## Output por Newsletter

Guardar en: `outputs/newsletters/[slug]/`

```
[slug]/
├── email.html    <- HTML del email completo
└── brief.txt     <- Asunto, preheader y notas de envío
```

### brief.txt
```
NEWSLETTER: [Número y nombre]
FECHA DE ENVÍO: [Quincena de Abril 2026]

ASUNTO (opción A): [Asunto A — máx 50 chars]
ASUNTO (opción B): [Asunto B alternativo]
PREHEADER: [Texto de preheader — máx 100 chars]

SEGMENTO: [Descripción del segmento de envío]
PERSONALIZACIÓN: {{contact.firstname}}

LINKS:
- CTA principal: [URL]
- Link secundario 1: [URL]
- Link secundario 2: [URL]

NOTAS PARA EL EQUIPO:
[Cualquier nota operativa]
```

---

## Checklist de Calidad

### Contenido
- [ ] Un tema central por newsletter (no divagar)
- [ ] Apertura personalizada ({{contact.firstname}})
- [ ] 350-500 palabras de copy en cuerpo
- [ ] 1 CTA principal claro y visible
- [ ] No más de 2 CTAs secundarios
- [ ] Cierre con firma del equipo

### HTML Email
- [ ] Ancho máximo 600px
- [ ] CSS inline o en `<style>` en `<head>` (no externo)
- [ ] Imágenes con alt text
- [ ] Link de desuscripción: {{unsubscribe_link}}
- [ ] Personalización: {{contact.firstname}}
- [ ] Preview text / preheader configurado
- [ ] Mobile responsive (media queries básicos si aplica)

### HubSpot
- [ ] Colores de marca: Azul principal #003DA6
- [ ] Logo Telcel Empresas en header
- [ ] Redes sociales en footer
- [ ] Links rastreables (UTM en URL destino)
- [ ] Asunto: menos de 50 caracteres

---

**Status**: Activo
**Última actualización**: Marzo 2026
