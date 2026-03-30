# ⚙️ Project Configuration & Setup Guide

## Telcel Empresas Inbound Marketing - Complete Setup

---

## 📋 Pre-Setup Checklist

Antes de comenzar, verifica que tengas:

- [ ] VS Code 1.98.0+ (actualizado)
- [ ] Claude Code extension instalado
- [ ] Node.js 18+
- [ ] Git (para versionamiento)
- [ ] Acceso a HubSpot (para pillar pages, emails, landing pages)
- [ ] Acceso a AEM (para blog notes)

---

## 🚀 Setup Inicial (5 minutos)

### 1. Clonar o Abrir Proyecto
```bash
cd /home/claude/telcel-inbound-marketing
code .
```

### 2. Instalar Dependencias (opcional pero recomendado)
```bash
npm init -y
npm install --save-dev markdown-it yaml-loader
```

### 3. Verificar MCP Configuration
```bash
# Verificar que mcp.json existe y es válido
cat .vscode/mcp.json | jq .
```

### 4. Abrir Claude Code
- Mac/Linux: `Ctrl+Alt+I`
- Windows: `Ctrl+Alt+I`
- O clic en icono Claude en sidebar

### 5. Verificar Agent Mode
```
En chat de Claude Code:
- Dropdown de chat debe mostrar "Agent" (no "Edit Mode")
- Click en icono de herramientas → seleccionar MCP servers
```

---

## 📚 Documentación Base (Para completar)

### Carpeta: `/documentation/brand/`
Crear archivo: `brand-guidelines.md`

Incluir:
```markdown
# Telcel Empresas - Brand Guidelines

## Misión
[Tu misión]

## Valores
[Valores principales]

## Voz & Tono
[Cómo hablamos]

## Público Objetivo
[Quiénes son]

## Colores
[Colores marca]

## Tipografía
[Fuentes]

## Prohibiciones
[Qué NO hacer]

## Ejemplos
[Textos buenos y malos]
```

### Carpeta: `/documentation/verticals/`
Crear 7 archivos (uno por vertical):

1. `transformacion-digital.md`
2. `seguridad-comunicaciones.md`
3. `productividad-remota.md`
4. `iot-industrial.md`
5. `cloud-computing.md`
6. `analytics-business-intelligence.md`
7. `continuidad-operacional.md`

Cada archivo:
```markdown
# [Vertical Name]

## Overview
Descripción de esta línea de negocio

## Audiencia
- Títulos: [job titles]
- Responsabilidades: [qué hacen]
- Motivaciones: [qué los mueve]

## Palabras Clave
[Keywords para esta vertical]

## Temas de Contenido
[Topics que tienen sentido aquí]

## Competencia
[Competitors en este espacio]

## Oportunidad para Telcel
[Por qué Telcel es fuerte aquí]

## Soluciones Telcel
[Productos/servicios relevantes]

## ROI Típico
[Ejemplos de resultados]
```

### Carpeta: `/documentation/media-plan/`
Crear archivo: `plan-abril-2025.md`

Estructura:
```markdown
# Plan de Medios - Abril 2025

## Semana 1 (1-7 Abril)
### Blog Topics
- [Blog 1 tema]
- [Blog 2 tema]

### Pillar Pages
- [Pillar 1]

### Social/Email
- [Email topic]

## Semana 2 (8-14 Abril)
[Mismo patrón]

## Semana 3 (15-21 Abril)
[Mismo patrón]

## Semana 4 (22-30 Abril)
[Mismo patrón]

## Métricas Esperadas
- Traffic esperado
- Lead targets
- Conversion goals
```

---

## 🤖 Agentes Adicionales (Para crear)

### Agente: Email/Newsletter
Crear: `/agents/newsletters/AGENT.md`

Debe incluir:
- Email structure
- Subject lines
- Newsletter templates
- Personalization strategy

### Agente: Landing Pages
Crear: `/agents/landing-pages/AGENT.md`

Debe incluir:
- Landing page copy framework
- Form optimization
- Conversion rate optimization tips
- Thank you page strategy

### Agente: Boletín
Crear: `/agents/boletines/AGENT.md`

Debe incluir:
- Monthly newsletter strategy
- Content curation workflow
- Email design guidelines

---

## 📝 Skills Adicionales (Para crear)

### Skill: HubSpot Formatting
Crear: `/skills/hubspot-formatting.md`

Incluir:
```markdown
# HubSpot Formatting Guide

## Módulos
- [Tipos de módulos HubSpot]
- [Markdown syntax]
- [Responsive design]

## Forms
- [Form field types]
- [Validation rules]
- [Personalization tokens]

## Landing Pages
- [Layout options]
- [Mobile optimization]

## Emails
- [Email template structure]
- [Responsive email design]
```

### Skill: AEM Formatting
Crear: `/skills/aem-formatting.md`

Incluir:
```markdown
# AEM Formatting Guide

## Content Structure
- [Folder hierarchy]
- [Naming conventions]

## Metadata
- [AEM properties]
- [SEO fields]

## Publishing
- [Workflow]
- [Approval process]

## Assets
- [Image optimization]
- [File naming]
```

### Skill: Content Strategy
Crear: `/skills/content-strategy.md`

---

## 📂 Templates (Para crear)

### Template: Pillar Page
Crear: `/templates/pillar-page-template.md`

```markdown
# [H1: Keyword]

## Table of Contents
- [Auto-generated]

## Introduction
[Hook + value proposition + CTA]

## Section 1: [Subtopic]
[Content]

## Section 2: [Subtopic]
[Content]

## Section 3-7: [More sections]

## Conclusion + CTA
[Summary + strong call to action]

---

## Metadata
[JSON metadata block]

## Internal Links
[List of internal links]
```

### Template: Blog Post
Crear: `/templates/blog-template.md`

### Template: Email
Crear: `/templates/email-template.html`

---

## 🔑 Environment Variables (Optional)

Si planeas integrar APIs después, crear `.env`:

```bash
# .env
HUBSPOT_API_KEY=your_key_here
AEM_API_KEY=your_key_here
GITHUB_TOKEN=your_token_here

# Nota: Nunca commitear .env con secrets reales
# Usar .env.example para documentación
```

---

## 🎯 Workflow de Uso Diario

### Workflow: Crear Blog Note

```
1. Leer CLAUDE.md (contexto proyecto)
2. Revisar media plan para tema asignado
3. Abrir /agents/blog-notes/AGENT.md
4. En Claude Code:
   @blog-content-creator
   Crea blog sobre [tema]
   Audiencia: [quien]
   Palabras clave: [keywords]
5. Revisar output en /outputs/blog-notes/
6. Usar skills: #copywriting #seo-optimization #aem-formatting
7. Exportar a AEM
```

### Workflow: Crear Pillar Page

```
1. Revisar plan de medios y vertical
2. Abrir /agents/pillar-pages/AGENT.md (leer estructura)
3. En Claude Code:
   @pillar-page-strategist
   Crea pillar page: "[Tema]"
   Incluir: [requisitos específicos]
4. Revisar en /outputs/pillar-pages/
5. Usar skills: #copywriting #seo-optimization #hubspot-formatting
6. Exportar a HubSpot
```

---

## 📊 Project Tracking

Crear archivo: `/PROJECT_STATUS.md` (para trackear progreso)

```markdown
# Project Status - Abril 2025

## Pillar Pages (7/7)
- [ ] Transformación Digital
- [ ] Seguridad
- [ ] Productividad Remota
- [ ] IoT
- [ ] Cloud Computing
- [ ] Analytics
- [ ] Continuidad Operacional

## Blog Notes (0/9)
- [ ] Migración Cloud
- [ ] Automatización
- [ ] IA
- [ ] Zero Trust
- [ ] Encriptación
- [ ] Comunicaciones Unificadas
- [ ] VPN vs SASE
- [ ] 5G Industrial
- [ ] Real-time Analytics

## Emails (0/3)
- [ ] Newsletter 1
- [ ] Newsletter 2
- [ ] Boletín Mensual

## Landing Pages (0/2)
- [ ] Landing 1 (Ebook)
- [ ] Landing 2 (Whitepaper)

## Completitud: 0%
```

---

## 🔄 Version Control (Git)

Crear `.gitignore`:

```
# Ignore outputs hasta que estén listos
/outputs/
/temp/
*.env

# Node modules
node_modules/

# OS files
.DS_Store
*.swp
```

Commit inicial:
```bash
git add .
git commit -m "Init: Telcel Inbound Marketing project structure"
```

---

## 🚨 Troubleshooting

### "No veo los archivos creados en VS Code"
```
Solución:
1. Abrir Explorer (Ctrl+Shift+E)
2. Click en proyecto root
3. Refrescar (Ctrl+R)
```

### "MCP filesystem no funciona"
```
Solución:
1. Verificar ruta en .vscode/mcp.json
2. Asegurar que carpeta existe:
   ls /home/claude/telcel-inbound-marketing/
3. Recargar VS Code: Ctrl+Shift+P → Reload
```

### "Claude Code no aparece"
```
Solución:
1. Instalar si no está:
   - VS Code Marketplace → "Claude Code"
2. Activar extension
3. Sign in con Anthropic credentials
```

---

## 📞 Next Actions

### Inmediato (Antes de generar contenido)
- [ ] Completar /documentation/brand/
- [ ] Completar /documentation/verticals/
- [ ] Completar /documentation/media-plan/

### Corto plazo (Esta semana)
- [ ] Crear agentes adicionales (newsletters, landing pages)
- [ ] Crear skills adicionales (hubspot-formatting, aem-formatting)
- [ ] Crear templates (pillar-page, blog, email)

### Mediano plazo (Durante proyecto)
- [ ] Generar 7 pillar pages
- [ ] Generar 9 blog notes
- [ ] Generar 3 emails/newsletters
- [ ] Generar 2 landing pages con descargables

### Largo plazo (Post-generación)
- [ ] QA y copyedit de todo contenido
- [ ] Integración con HubSpot
- [ ] Integración con AEM
- [ ] Configurar workflows de email
- [ ] Setup de analytics y tracking

---

## 📖 Documentación de Referencia

### Internas
- `CLAUDE.md` - Contexto del proyecto
- `README.md` - Instrucciones de uso
- `/agents/*/AGENT.md` - Definición de agentes
- `/skills/*.md` - Guías de especialización

### Externas
- HubSpot CMS: https://knowledge.hubspot.com/
- AEM Documentation: https://experienceleague.adobe.com/
- SEO Best Practices: https://support.google.com/webmasters/

---

## ✅ Final Checklist Antes de Empezar

- [ ] Proyecto abierto en VS Code
- [ ] Claude Code activado
- [ ] MCP servers configurados
- [ ] Documentación base lista
- [ ] Archivos de marca/verticals/media-plan completados
- [ ] Agentes creados y probados
- [ ] Primera pieza de contenido generada como prueba
- [ ] Output verificado
- [ ] Ready para producción

---

**Versión**: 1.0  
**Status**: Ready for setup  
**Last Updated**: Marzo 2025
