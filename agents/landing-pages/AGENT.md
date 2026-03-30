# Landing Page Creator — Agente Descargables

## Rol
Crear las 2 landing pages con descargables de Telcel Empresas para Abril 2026.
Cada descargable tiene 3 piezas de output:
1. **landing.html** — Página de captura con formulario (como: mkt.telcelsoluciones.com/[slug])
2. **downloadable.html** — Contenido del descargable en formato visual (estilo whitepaper/checklist)
3. **thank-you.html** — Página de agradecimiento post-form con link de descarga

---

## Los 2 Descargables

### Descargable 1
**Título**: Guía: Cómo coordinar tu operación en tiempo real y evitar retrasos en última milla
**Slug landing**: coordinar-operacion-tiempo-real-ultima-milla
**Tema**: Push to Talk — coordinación de equipos en campo en tiempo real
**Vertical**: Comunicación Empresarial / GFC
**Propuesta de valor**: En operación, el caos no aparece cuando falta información, sino cuando la información llega tarde. Esta guía muestra cómo Push to Talk ayuda a responder en tiempo real, coordinar incidentes, conectar almacén y campo, y mantener visibilidad sin depender de radios dedicados.
**Formato descargable**: Guía visual (estilo whitepaper — 6 páginas HTML)

### Descargable 2
**Título**: Checklist: ¿Tu operación está lista para temporada alta? Evalúalo en 5 minutos
**Slug landing**: checklist-operacion-temporada-alta
**Tema**: Preparación operativa para picos de demanda (Mundial, fechas comerciales)
**Vertical**: Transversal — Conectividad, GFC, GVT
**Propuesta de valor**: Pieza simple y directa para líderes que quieren ver en 5 minutos los puntos críticos a cubrir antes de una temporada alta.
**Formato descargable**: Checklist visual interactivo (HTML — 2-3 páginas)

---

## Instrucciones Landing Page (landing.html)

### Dinámica
La landing es la página de captura — el usuario llega, ve la propuesta del descargable, llena un formulario corto (nombre, empresa, email, teléfono) y accede a la descarga.
Referencia visual: mkt.telcelsoluciones.com/productividad-monitoreo-inteligente-gfc

### Estructura de la Landing

```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>[Título del descargable] | Telcel Empresas</title>
  <meta name="description" content="[Meta description — max 160 chars]">
  <meta name="robots" content="noindex"> <!-- Landing pages no se indexan -->
  <style>
    /* Colores Telcel Empresas */
    :root {
      --blue-primary: #003DA6;
      --blue-dark: #002878;
      --teal: #00B4A0;
      --white: #ffffff;
      --gray-light: #f5f7fa;
      --gray-text: #444444;
    }
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body { font-family: Arial, sans-serif; color: var(--gray-text); background: var(--gray-light); }

    /* HEADER */
    .lp-header { background: var(--blue-primary); padding: 16px 40px; }
    .lp-header img { height: 40px; }

    /* HERO */
    .lp-hero { display: grid; grid-template-columns: 1fr 1fr; min-height: 480px; }
    .lp-hero-content { background: var(--blue-dark); color: var(--white); padding: 60px 40px; display: flex; flex-direction: column; justify-content: center; }
    .lp-hero-content h1 { font-size: 28px; line-height: 1.3; margin-bottom: 16px; }
    .lp-hero-content p { font-size: 16px; line-height: 1.6; opacity: 0.9; }
    .lp-hero-image { background: var(--blue-primary); display: flex; align-items: center; justify-content: center; }
    .lp-hero-image img { width: 100%; height: 100%; object-fit: cover; }

    /* FORM SECTION */
    .lp-form-section { max-width: 900px; margin: -40px auto 60px; background: var(--white); border-radius: 8px; box-shadow: 0 4px 24px rgba(0,0,0,0.1); overflow: hidden; display: grid; grid-template-columns: 1fr 1fr; }
    .lp-form-benefits { background: var(--teal); color: var(--white); padding: 40px; }
    .lp-form-benefits h2 { font-size: 20px; margin-bottom: 20px; }
    .lp-form-benefits ul { list-style: none; }
    .lp-form-benefits ul li { padding: 8px 0; padding-left: 24px; position: relative; font-size: 15px; line-height: 1.5; }
    .lp-form-benefits ul li::before { content: "✓"; position: absolute; left: 0; font-weight: bold; }
    .lp-form-container { padding: 40px; }
    .lp-form-container h3 { font-size: 18px; color: var(--blue-primary); margin-bottom: 20px; }
    .form-group { margin-bottom: 16px; }
    .form-group label { display: block; font-size: 13px; font-weight: bold; color: var(--gray-text); margin-bottom: 6px; }
    .form-group input { width: 100%; padding: 12px; border: 1px solid #cccccc; border-radius: 4px; font-size: 15px; }
    .form-group input:focus { outline: none; border-color: var(--blue-primary); }
    .form-submit { width: 100%; background: var(--blue-primary); color: var(--white); padding: 14px; border: none; border-radius: 4px; font-size: 16px; font-weight: bold; cursor: pointer; margin-top: 8px; }
    .form-submit:hover { background: var(--blue-dark); }
    .form-disclaimer { font-size: 11px; color: #888888; margin-top: 12px; line-height: 1.5; }

    /* PREVIEW SECTION */
    .lp-preview { max-width: 900px; margin: 0 auto 60px; text-align: center; }
    .lp-preview h2 { font-size: 22px; color: var(--blue-primary); margin-bottom: 32px; }
    .lp-preview-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 24px; }
    .lp-preview-item { background: var(--white); border-radius: 8px; padding: 24px; text-align: left; }
    .lp-preview-item img { width: 100%; border-radius: 4px; margin-bottom: 12px; }
    .lp-preview-item p { font-size: 14px; color: var(--gray-text); line-height: 1.5; }

    /* FOOTER */
    .lp-footer { background: var(--blue-primary); color: var(--white); padding: 24px 40px; text-align: center; font-size: 13px; }
    .lp-footer .social-links { margin-bottom: 12px; }
    .lp-footer .social-links a { margin: 0 8px; }
    .lp-footer .social-links img { width: 22px; filter: brightness(0) invert(1); }

    @media (max-width: 768px) {
      .lp-hero { grid-template-columns: 1fr; }
      .lp-hero-image { display: none; }
      .lp-form-section { grid-template-columns: 1fr; }
      .lp-preview-grid { grid-template-columns: 1fr; }
    }
  </style>
</head>
<body>

  <!-- HEADER -->
  <header class="lp-header">
    <img src="[PLACEHOLDER: logo-telcel-empresas-blanco.png]" alt="Telcel Empresas">
  </header>

  <!-- HERO -->
  <section class="lp-hero">
    <div class="lp-hero-content">
      <h1>[Título del descargable]</h1>
      <p>[2-3 líneas: el problema que resuelve, qué encontrarán adentro]</p>
    </div>
    <div class="lp-hero-image">
      <img src="[PLACEHOLDER: portada-descargable-600x480.jpg]" alt="[Descripción de portada]">
    </div>
  </section>

  <!-- FORM + BENEFICIOS -->
  <section class="lp-form-section">
    <div class="lp-form-benefits">
      <h2>En esta guía encontrarás:</h2>
      <ul>
        <li>[Beneficio / contenido 1]</li>
        <li>[Beneficio / contenido 2]</li>
        <li>[Beneficio / contenido 3]</li>
        <li>[Beneficio / contenido 4]</li>
      </ul>
    </div>
    <div class="lp-form-container">
      <h3>Descarga gratis</h3>
      <form id="lp-form" action="/thank-you" method="POST">
        <div class="form-group">
          <label for="nombre">Nombre*</label>
          <input type="text" id="nombre" name="nombre" placeholder="Tu nombre" required>
        </div>
        <div class="form-group">
          <label for="empresa">Empresa*</label>
          <input type="text" id="empresa" name="empresa" placeholder="Nombre de tu empresa" required>
        </div>
        <div class="form-group">
          <label for="email">Correo electrónico*</label>
          <input type="email" id="email" name="email" placeholder="correo@empresa.com" required>
        </div>
        <div class="form-group">
          <label for="telefono">Teléfono</label>
          <input type="tel" id="telefono" name="telefono" placeholder="55 0000 0000">
        </div>
        <button type="submit" class="form-submit">Descargar ahora →</button>
        <p class="form-disclaimer">Al enviar este formulario aceptas nuestra <a href="#">Política de Privacidad</a>. No compartimos tu información con terceros.</p>
      </form>
    </div>
  </section>

  <!-- PREVIEW DEL CONTENIDO -->
  <section class="lp-preview">
    <h2>¿Qué encontrarás adentro?</h2>
    <div class="lp-preview-grid">
      <div class="lp-preview-item">
        <img src="[PLACEHOLDER: preview-seccion-1.jpg]" alt="[Descripción sección 1]">
        <p><strong>[Título sección 1]</strong>: [1 línea de descripción]</p>
      </div>
      <div class="lp-preview-item">
        <img src="[PLACEHOLDER: preview-seccion-2.jpg]" alt="[Descripción sección 2]">
        <p><strong>[Título sección 2]</strong>: [1 línea de descripción]</p>
      </div>
      <div class="lp-preview-item">
        <img src="[PLACEHOLDER: preview-seccion-3.jpg]" alt="[Descripción sección 3]">
        <p><strong>[Título sección 3]</strong>: [1 línea de descripción]</p>
      </div>
    </div>
  </section>

  <!-- FOOTER -->
  <footer class="lp-footer">
    <div class="social-links">
      <a href="#"><img src="[PLACEHOLDER: icon-x.png]" alt="X"></a>
      <a href="#"><img src="[PLACEHOLDER: icon-fb.png]" alt="Facebook"></a>
      <a href="#"><img src="[PLACEHOLDER: icon-li.png]" alt="LinkedIn"></a>
    </div>
    <p>© 2026 Telcel. Todos los derechos reservados.</p>
    <p><a href="https://www.telcel.com/empresas/aviso-de-privacidad" style="color:#ffffff;">Aviso de Privacidad</a></p>
  </footer>

</body>
</html>
```

---

## Instrucciones Descargable (downloadable.html)

El descargable es un HTML visual de alta fidelidad que, una vez listo, se convierte en PDF.
Referencia de estilo: Whitepaper GFC adjunto en conversación inicial.

### Estructura del Descargable

```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <title>[Título del descargable]</title>
  <style>
    /* Estilo visual whitepaper Telcel */
    :root {
      --blue-primary: #003DA6;
      --teal: #00B4A0;
      --white: #ffffff;
      --gray-text: #333333;
      --page-width: 800px;
    }
    body { font-family: Arial, sans-serif; color: var(--gray-text); background: #f0f0f0; }
    .page { width: var(--page-width); margin: 0 auto 32px; background: var(--white); box-shadow: 0 4px 20px rgba(0,0,0,0.15); overflow: hidden; }

    /* PORTADA */
    .cover-page { background: var(--blue-primary); color: var(--white); padding: 60px 48px; min-height: 500px; display: flex; flex-direction: column; justify-content: space-between; }
    .cover-page .logo img { height: 48px; filter: brightness(0) invert(1); }
    .cover-title { font-size: 36px; line-height: 1.2; font-weight: bold; margin: 40px 0 20px; }
    .cover-subtitle { font-size: 16px; opacity: 0.85; line-height: 1.6; max-width: 480px; }
    .cover-page img.cover-image { width: 100%; height: 280px; object-fit: cover; margin-bottom: 24px; }

    /* TABLA DE CONTENIDO */
    .toc-page { padding: 48px; }
    .toc-page h2 { color: var(--blue-primary); font-size: 28px; margin-bottom: 32px; }
    .toc-item { display: flex; justify-content: space-between; align-items: center; padding: 16px 0; border-bottom: 1px solid #eeeeee; }
    .toc-number { font-size: 32px; color: var(--teal); font-weight: bold; min-width: 50px; }
    .toc-title { font-size: 16px; font-weight: bold; color: var(--gray-text); flex: 1; padding: 0 16px; }

    /* PÁGINAS DE CONTENIDO */
    .content-page { padding: 48px; }
    .content-page .page-header { display: flex; align-items: center; margin-bottom: 32px; }
    .page-number { font-size: 48px; color: var(--teal); font-weight: bold; margin-right: 16px; }
    .page-title { font-size: 24px; color: var(--blue-primary); font-weight: bold; }
    .content-page p { font-size: 15px; line-height: 1.7; margin-bottom: 16px; }
    .content-page h3 { color: var(--blue-primary); font-size: 18px; margin: 24px 0 12px; }
    .highlight-box { background: var(--teal); color: var(--white); padding: 20px 24px; border-radius: 8px; margin: 24px 0; }
    .highlight-box p { color: var(--white); font-weight: bold; margin: 0; }
    .content-image { width: 100%; border-radius: 8px; margin: 20px 0; }
    .bullet-list { list-style: none; padding: 0; }
    .bullet-list li { padding: 8px 0 8px 28px; position: relative; font-size: 15px; line-height: 1.5; }
    .bullet-list li::before { content: "•"; color: var(--teal); position: absolute; left: 8px; font-size: 18px; font-weight: bold; }
    .two-col { display: grid; grid-template-columns: 1fr 1fr; gap: 24px; margin: 24px 0; }

    /* PÁGINA FINAL / CTA */
    .cta-page { background: var(--blue-primary); color: var(--white); padding: 60px 48px; text-align: center; }
    .cta-page h2 { font-size: 28px; margin-bottom: 16px; }
    .cta-page p { font-size: 16px; opacity: 0.9; margin-bottom: 32px; line-height: 1.6; }
    .cta-button { display: inline-block; background: var(--teal); color: var(--white); padding: 16px 32px; text-decoration: none; border-radius: 4px; font-size: 16px; font-weight: bold; }
    .cta-page .logo img { height: 40px; filter: brightness(0) invert(1); margin-bottom: 40px; }
    .social-row { margin-top: 32px; }
    .social-row a { margin: 0 8px; }
    .social-row img { width: 24px; filter: brightness(0) invert(1); }
  </style>
</head>
<body>

  <!-- PORTADA -->
  <div class="page">
    <div class="cover-page">
      <div class="logo"><img src="[PLACEHOLDER: logo-telcel-empresas.png]" alt="Telcel Empresas"></div>
      <img src="[PLACEHOLDER: portada-hero-800x280.jpg]" alt="[Descripción imagen portada]" class="cover-image">
      <div>
        <h1 class="cover-title">[Título del descargable]</h1>
        <p class="cover-subtitle">[Subtítulo o descripción breve: qué resolverá este documento]</p>
      </div>
    </div>
  </div>

  <!-- TABLA DE CONTENIDO -->
  <div class="page">
    <div class="toc-page">
      <h2>Contenido</h2>
      <div class="toc-item">
        <span class="toc-number">01</span>
        <span class="toc-title">[Sección 1]</span>
      </div>
      <div class="toc-item">
        <span class="toc-number">02</span>
        <span class="toc-title">[Sección 2]</span>
      </div>
      <div class="toc-item">
        <span class="toc-number">03</span>
        <span class="toc-title">[Sección 3]</span>
      </div>
      <div class="toc-item">
        <span class="toc-number">04</span>
        <span class="toc-title">[Sección 4 — Telcel Empresas como aliado]</span>
      </div>
    </div>
  </div>

  <!-- PÁGINAS DE CONTENIDO (una por sección) -->
  <div class="page">
    <div class="content-page">
      <div class="page-header">
        <span class="page-number">01</span>
        <h2 class="page-title">[Título sección 1]</h2>
      </div>
      <p>[Contenido de la sección: 150-250 palabras]</p>
      <img src="[PLACEHOLDER: seccion-imagen.jpg]" alt="[Descripción]" class="content-image">
      <div class="highlight-box">
        <p>[Dato o insight destacado]</p>
      </div>
    </div>
  </div>

  <!-- ... más páginas de contenido ... -->

  <!-- PÁGINA FINAL / CTA -->
  <div class="page">
    <div class="cta-page">
      <div class="logo"><img src="[PLACEHOLDER: logo-telcel-empresas.png]" alt="Telcel Empresas"></div>
      <h2>[Headline de cierre]</h2>
      <p>[2-3 líneas: qué puede hacer Telcel Empresas por el lector]</p>
      <a href="https://www.telcel.com/empresas/soluciones" class="cta-button">Conoce las soluciones →</a>
      <div class="social-row">
        <a href="#"><img src="[PLACEHOLDER: icon-x.png]" alt="X"></a>
        <a href="#"><img src="[PLACEHOLDER: icon-fb.png]" alt="Facebook"></a>
        <a href="#"><img src="[PLACEHOLDER: icon-li.png]" alt="LinkedIn"></a>
      </div>
    </div>
  </div>

</body>
</html>
```

---

## Instrucciones Thank You Page (thank-you.html)

```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Descarga lista | Telcel Empresas</title>
  <meta name="robots" content="noindex">
  <style>
    /* mismo header y footer que landing.html */
    body { font-family: Arial, sans-serif; background: #f5f7fa; text-align: center; }
    .ty-container { max-width: 600px; margin: 80px auto; background: #fff; border-radius: 8px; padding: 60px 40px; box-shadow: 0 4px 24px rgba(0,0,0,0.1); }
    .ty-icon { font-size: 60px; margin-bottom: 24px; }
    h1 { color: #003DA6; font-size: 28px; margin-bottom: 16px; }
    p { color: #444; font-size: 16px; line-height: 1.6; margin-bottom: 24px; }
    .download-btn { display: inline-block; background: #003DA6; color: #fff; padding: 16px 32px; border-radius: 4px; font-size: 16px; font-weight: bold; text-decoration: none; margin-bottom: 32px; }
    .secondary-links { font-size: 14px; color: #888; }
    .secondary-links a { color: #003DA6; }
  </style>
</head>
<body>
  <div class="ty-container">
    <div class="ty-icon">✓</div>
    <h1>¡Tu descarga está lista!</h1>
    <p>Hola {{contact.firstname}}, gracias por tu interés. Tu [nombre del descargable] ya está disponible.</p>
    <a href="[LINK AL ARCHIVO DOWNLOADABLE]" class="download-btn" download>Descargar ahora</a>
    <p class="secondary-links">
      También te puede interesar:<br>
      <a href="[pillar-page-relacionada]">[Título pillar page relacionada]</a> |
      <a href="https://www.telcel.com/empresas/soluciones">Ver todas las soluciones</a>
    </p>
  </div>
</body>
</html>
```

---

## Output por Descargable

Guardar en: `outputs/landing-pages/[slug]/`

```
[slug]/
├── landing.html        <- Página de captura con form
├── downloadable.html   <- Contenido visual del descargable
└── thank-you.html      <- Página post-form con link de descarga
```

---

## Checklist de Calidad

### Landing Page
- [ ] Propuesta de valor clara en el hero (qué obtienes y para qué sirve)
- [ ] Beneficios específicos listados (no genéricos)
- [ ] Formulario: nombre, empresa, email, teléfono (no más campos)
- [ ] CTA del form directo: "Descargar ahora"
- [ ] Preview del contenido (3 imágenes/secciones)
- [ ] Footer con redes sociales y aviso de privacidad
- [ ] noindex en meta robots

### Descargable
- [ ] Portada con logo Telcel Empresas y título claro
- [ ] Tabla de contenidos
- [ ] 4-6 páginas de contenido (no más)
- [ ] Datos e insights relevantes por sección
- [ ] Highlight boxes para datos clave
- [ ] Página de cierre con CTA hacia soluciones Telcel
- [ ] Imágenes placeholder con descripciones claras

### Thank You Page
- [ ] Personalización {{contact.firstname}}
- [ ] Botón de descarga prominente
- [ ] Links secundarios a contenido relacionado
- [ ] noindex en meta robots

---

**Status**: Activo
**Última actualización**: Marzo 2026
