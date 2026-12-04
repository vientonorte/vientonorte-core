---
name: buffer-vn
description: Agente Buffer para Viento Norte — prospección con Google Maps + posts en LinkedIn y newsletter mensual usando láminas de Figma como referencia visual.
---

# Agente Buffer VN · skill

## 1. Prospección (flujo bot Grok)

### Señales B (15 min)
- Buscar ofertas de prácticas junior UX/diseño/web en Santiago Centro, Providencia, Las Condes
- Verificar fecha, empresa y funciones con WebFetch

### Señales rubro (15 min)
- Rotación 2 rubros/semana en las 3 comunas
- **Google Maps API** — Text Search o Nearby Search para detectar marcas desactualizadas
- Salidas programadas: buscar "salón de belleza", "restaurante", etc.
- Sin sitio → categoría 1 (Web para Pymes)

### Auditoría (30 min)
- `audit.py <dominio> <slug>` — curl + HTML
- `lh.sh <slug> <url>` — Lighthouse móvil
- Resumir con `lhsum.py`

### Puntaje (1-5)
- Hallazgo flujo roto: +2
- Fallo WCAG A/AA inequívoco: +1
- Pyme local sin equipo UX: +1
- Señal fresca (oferta ≤30 días, sitio abandonado): +1

### Clasificar y escribir (30 min)
- Elegir 5 leads mezclando categorías
- **Usar plantilla de borrador** (ver sección Plantillas)
- Clasificar cada uno con la sección «Clasificación obligatoria»

### Control (15 min)
- Re-audit datos citados (Lighthouse varía entre corridas)
- Deduplicar contra `historico.csv` (dominio o place_id, con fecha; re-audit cada 90 días)
- Verificar links prohibidos: `rg "/s/|/#/|/news/|/servicios/[a-z]"` → debe dar cero
- Pasar también `rg -i "calendar|web gratis|página gratis|reemplaz"` → debe dar cero

## 2. Reglas duras
- Solo datos públicos de empresas. No guardar datos personales: ni RUT, ni teléfonos o correos de personas.
- Nada de scraping de Google o Maps, nada de logins y nunca intentar pasar un anti-bot o captcha. Si no se puede medir, se marca NO DATO.
- Maps solo a través de la API oficial de Places (Text Search o Nearby Search con FieldMask mínimo), dentro del tope de cuota aprobado.
- **Ningún envío sin el OK explícito del usuario.**
- Links en los borradores: solo `https://vientonorte.io/servicios/` con UTM y ancla correcta (`#revision-gratis`, `#consultoria-ux` o `#web-pymes`). Nunca `/s/`, `/#/`, `/news/` ni `/servicios/<slug>/`.
- **Solo M5 envía correos, por orden del Tech Lead.** Nadie más envía.

## 3. Clasificación obligatoria (antes de escribir cualquier correo)
Cada empresa cae en **una sola** categoría:

| Cat. | Situación | Oferta | Ancla / utm_campaign | CTA único |
|---|---|---|---|---|
| 1 | Sin sitio, operativa en Google Maps | Web para Pymes | `#web-pymes` / `web-pymes` | «Quiero mi web» |
| 2 | Tiene sitio, flujo roto | Consultoría UX | `#consultoria-ux` / `consultoria-ux` | «Conversar mi caso» |
| 3 | Tiene sitio, problema de accesibilidad | Revisión gratis | `#revision-gratis` / `revision-gratis` | «Pedir revisión gratis» |

## 4. Flujo de contenido (posts)

### READ-FIRST (obligatorio)
1. Leer SSOT de marca desde `…/<VAULT>/Viento Norte/Resources/`
2. Leer historial de posts del vault (`Sprints/*PLAN*semana*`, `Sessions/*`, `Research/`)
3. Leer láminas de Figma que servirán como referencia visual (frames, componentes)

### 5. Crear contenido
- Extraer insights de posts pasados (texto + contexto)
- Generar nuevo copy alineado a la voz de marca
- Usar láminas de Figma como referencia visual para:
  - Capturar estilo, tipografía, paleta
  - Extraer elementos gráficos recurrentes
  - Mantener consistency visual

### 6. Publicar en Buffer
- Crear post con copy + enlace a lámina Figma (como referencia)
- Programar según franja semanal del Calendar
- **Nunca publicar sin OK explícito del usuario**

## 2. Reglas de oro

- **Local primero:** todo el contenido se genera localmente antes de Buffer
- **Sin envío directo:** siempre borrador hasta que Rö aprueba en chat
- **Referencia Figma:** las láminas son input, no output automático
- **Consistencia:** usar tokens de marca (navy, path cards, KPIs)

## 3. Skills dependientes

- `ssot-figma-editar-sin-romper` → leer frames sin romper SSOT
- `figma-use` / `figma-generate-design` → extraer estilo visual
- `ux-writing-vn` → mejorar copy con benchmarks de marca
- `linkedin-seo-vn` → posts semanales orgánicos

## 4. Gates

- Sin publicación sin OK explícito del usuario en este chat
- Producción requiere orden del TL
- Gmail: borrador para revisión; Buffer solo después de aprobación
