# 🚀 Telcel Empresas - Inbound Marketing Project

## Quick Start

### 1. Abrir en VS Code
```bash
cd /home/claude/telcel-inbound-marketing
code .
```

### 2. Activar Claude Code
- **Mac/Linux**: `Ctrl+Alt+I`
- **Windows**: `Ctrl+Alt+I`
- O clic en icono Claude en VS Code

### 3. Seleccionar Agent Mode
En el dropdown de chat, selecciona **"Agent"** (no "Edit Mode")

### 4. Cargar MCP Servers
- Click en icono de herramientas en chat
- Configura MCP servers desde `.vscode/mcp.json`
- Habilita: `filesystem`, `web-browser`

---

## 📂 Estructura del Proyecto

```
telcel-inbound-marketing/
├── CLAUDE.md                          # ← LEER PRIMERO
├── README.md                          # Este archivo
├── .vscode/
│   └── mcp.json                       # Configuración MCP servers
├── documentation/
│   ├── brand/                         # Brand guidelines
│   ├── verticals/                     # Descripciones verticales
│   └── media-plan/                    # Plan de medios Abril 2025
├── agents/
│   ├── pillar-pages/
│   │   └── AGENT.md                   # Agente para pillar pages
│   ├── blog-notes/
│   │   └── AGENT.md                   # Agente para blogs
│   ├── newsletters/
│   │   └── AGENT.md                   # Agente para emails
│   ├── landing-pages/
│   │   └── AGENT.md                   # Agente para landing pages
│   └── boletines/
│       └── AGENT.md                   # Agente para boletín
├── skills/
│   ├── copywriting.md                 # Guía de escritura
│   ├── seo-optimization.md            # Optimización SEO
│   ├── hubspot-formatting.md          # Formato HubSpot
│   ├── aem-formatting.md              # Formato AEM
│   └── content-strategy.md            # Estrategia contenido
├── templates/
│   ├── pillar-page-template.md        # Template para pillar pages
│   ├── blog-template.md               # Template para blogs
│   └── email-template.html            # Template para emails
└── outputs/                           # Aquí van todos los archivos generados
    ├── pillar-pages/
    ├── blog-notes/
    ├── newsletters/
    ├── landing-pages/
    └── boletines/
```

---

## 🤖 Cómo Usar los Agentes

### Opción 1: Mención directa (recomendado)
```
@pillar-page-strategist
Crea la pillar page sobre "Cloud Computing y Infraestructura"
- Audiencia: CTOs y Gerentes IT
- Incluir: 7 secciones, ROI data, 5 links internos
- Output: Markdown + metadata para HubSpot
```

### Opción 2: Por skill
```
#copywriting #seo-optimization
Escribe blog post sobre "5 errores de migración a cloud"
- 1000-1200 palabras
- Incluir checklist práctico
- Optimizar para "cloud migration mistakes"
```

### Opción 3: Instrucción general
```
Crea contenido de inbound marketing para Telcel
Tipo: Blog note sobre "Zero Trust Architecture"
Formato: AEM (Markdown + metadata)
Audiencia: CISOs y Security Managers
```

---

## 📝 Workflow: Paso a Paso

### 1. Leer Documentación Base (Antes de empezar)
```
Abrir y leer:
- /documentation/brand/[archivo de marca]
- /documentation/verticals/[archivo vertical]
- /documentation/media-plan/plan-abril-2025.md
```

### 2. Crear Contenido
```
Claude Code:
@agente-nombre
Crea [tipo contenido] sobre [tema]
Usa skills: #copywriting #seo-optimization
Incluir: [requisitos específicos]
```

### 3. Revisar en VS Code
```
Archivo generado en: /outputs/[tipo]/[nombre].md
Abrir, revisar, editar si es necesario
```

### 4. Exportar a Plataforma
```
Copiar contenido a:
- HubSpot (para pillar pages, newsletters, landing pages)
- AEM (para blog notes)
```

---

## 🎯 20 Piezas de Contenido a Crear

### Pillar Pages (7) - HubSpot
- [ ] Transformación Digital para Empresas
- [ ] Seguridad en Comunicaciones Empresariales
- [ ] Productividad y Colaboración Remota
- [ ] IoT y Conectividad Industrial
- [ ] Cloud Computing y Infraestructura
- [ ] Análisis de Datos y Business Intelligence
- [ ] Continuidad Operacional y Disaster Recovery

### Blog Notes (9) - AEM
- [ ] Migración a Cloud: 5 errores comunes
- [ ] Automatización de procesos: ROI en 6 meses
- [ ] IA en la empresa: Casos de uso reales
- [ ] Zero Trust Architecture: Protección remota
- [ ] Encriptación end-to-end: Cumplimiento normativo
- [ ] Comunicaciones unificadas: +40% productividad
- [ ] VPN corporativo vs. SASE: ¿Cuál elegir?
- [ ] 5G Industrial: Transformación manufacturing
- [ ] Real-time Analytics: Decisiones con datos

### Emails (3) - HubSpot
- [ ] Newsletter 1: [Tema Abril Semana 1-2]
- [ ] Newsletter 2: [Tema Abril Semana 3-4]
- [ ] Boletín: [Compilado mensual]

### Landing Pages (2) - HubSpot
- [ ] Landing Page 1: Descargable (ebook/guía)
- [ ] Landing Page 2: Descargable (whitepaper/case study)

---

## 🔍 Skills - Cuándo Usar Cada Una

| Skill | Cuándo usar | Agente |
|-------|-----------|--------|
| `#copywriting` | Toda escritura | Todos |
| `#seo-optimization` | Optimizar para búsqueda | Blog, Pillar |
| `#hubspot-formatting` | Formatear para HubSpot | Pillar, Newsletter, Landing |
| `#aem-formatting` | Formatear para AEM | Blog |
| `#content-strategy` | Planificar estrategia | Pillar, Newsletter |

**Ejemplo**:
```
Blog post → #copywriting + #seo-optimization + #aem-formatting
Pillar page → #copywriting + #seo-optimization + #hubspot-formatting + #content-strategy
```

---

## 📊 Checklist de Entrega

Para cada tipo de contenido:

### Blog Note
- [ ] Markdown en `/outputs/blog-notes/[slug].md`
- [ ] Metadata JSON en `/outputs/blog-notes/[slug].meta.json`
- [ ] Schema.org en `/outputs/blog-notes/[slug].schema.json`
- [ ] Featured image en `/outputs/blog-notes/images/[slug].jpg`
- [ ] SEO report en `/outputs/blog-notes/[slug].seo.json`
- [ ] Copyedit revisado ✓
- [ ] Links internos verificados ✓

### Pillar Page
- [ ] Markdown en `/outputs/pillar-pages/[slug].md`
- [ ] Metadata JSON en `/outputs/pillar-pages/[slug].meta.json`
- [ ] HTML módulos en `/outputs/pillar-pages/[slug].html`
- [ ] Links internos map en `/outputs/pillar-pages/[slug].links.json`
- [ ] SEO report en `/outputs/pillar-pages/[slug].seo.json`

### Email/Newsletter
- [ ] HTML en `/outputs/newsletters/[nombre].html`
- [ ] Subject line + preheader en `/outputs/newsletters/[nombre].txt`
- [ ] Personalization tokens configurados ✓
- [ ] Links a landing pages verificados ✓

### Landing Page
- [ ] HTML en `/outputs/landing-pages/[nombre].html`
- [ ] Form fields config en `/outputs/landing-pages/[nombre].form.json`
- [ ] Thank you page en `/outputs/landing-pages/thank-you-[nombre].html`
- [ ] Descargable vinculado ✓

---

## 🔗 Integraciones Próximas

### HubSpot (después de generar contenido)
1. Crear módulos de contenido en HubSpot
2. Importar formularios para landing pages
3. Configurar workflows de email
4. Vinculación a lead scoring

### AEM (después de generar blog notes)
1. Crear estructura de carpetas en AEM
2. Importar Markdown + metadata
3. Publicar y verificar URL
4. Indexar en GSC

---

## 💡 Tips & Trucos

### Usar archivos de contexto
Si necesitas información específica, referencia el archivo:
```
Lee /documentation/verticals/cloud-computing.md
Luego crea blog post sobre [tema]
```

### Revisar agentes antes de usar
Antes de crear contenido, lee el AGENT.md correspondiente:
```
Abrir: /agents/pillar-pages/AGENT.md
Entender: Estructura, checklist, formato esperado
```

### Reutilizar templates
Si creaste un outline exitoso, úsalo como base:
```
Lee /templates/blog-template.md
Adapta estructura para nuevo tema
```

### Verificar outputs
Después de generar contenido:
```bash
# Ver archivos generados
ls -la outputs/

# Contar palabras
wc -w outputs/blog-notes/*.md

# Buscar errores
grep -i "TODO\|FIXME" outputs/**/*.md
```

---

## 🚨 Errores Comunes & Soluciones

### "MCP server no responde"
```
Solución: 
1. Verificar .vscode/mcp.json existe
2. Recargar VS Code (Ctrl+Shift+P → Reload)
3. Reactivar Claude Code
```

### "No puedo acceder a documentos"
```
Solución:
1. Verificar ruta en mcp.json: 
   /home/claude/telcel-inbound-marketing
2. Revisar permisos: chmod 755 en carpeta proyecto
```

### "Contenido generado sin SEO metadata"
```
Solución:
1. Especificar en prompt: "Incluir metadata JSON"
2. Usar skill #seo-optimization
3. Revisar AGENT.md para formato esperado
```

---

## 📞 Support & Next Steps

### Archivos a completar (documentación)
Antes de generar contenido, necesitas:
1. `documentation/brand/brand-guidelines.md`
2. `documentation/verticals/[7-archivos].md`
3. `documentation/media-plan/plan-abril-2025.md`

**¿Quieres que cree estos ahora?** 

Avísame cuándo estés listo para:
- [ ] Crear agentes adicionales (emails, landing pages)
- [ ] Agregar archivos de documentación
- [ ] Comenzar a generar contenido

---

**Versión**: 1.0  
**Última actualización**: Marzo 2025  
**Propietario**: Court Avenue + Telcel Empresas
