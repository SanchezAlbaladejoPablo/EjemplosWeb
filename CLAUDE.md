# DiseñoWeb — Flujo de Trabajo de Diseño

> **OBLIGATORIO:** Este flujo se aplica a TODA tarea de diseño web en este proyecto. No se puede omitir ninguna fase, incluso si el usuario pide rapidez. El orden es siempre: Extracción → Inspiración → Skill → MCP → Entrega.

---

## Contexto del Proyecto

- **Propósito:** Creación de diseños y ejemplos web de alta calidad.
- **Stack por defecto:** `html-tailwind` (Tailwind CDN + Google Fonts, archivo `.html` único).
- **Herramientas disponibles:**
  - Skill `ui-ux-pro-max` — base de datos interna de estilos, paletas, tipografías y guidelines UX.
  - MCP `21st.dev Magic` — generación de componentes UI.
  - `WebFetch` — consulta de webs de inspiración guardadas.

---

## FASE 1 — Extracción de Intención

Antes de hacer nada, extrae estas 4 señales del mensaje del usuario:

| Señal | Descripción | Ejemplo |
|---|---|---|
| **Tipo** | Página completa / sección / componente | Landing page, navbar, card |
| **Industria** | Sector del producto | SaaS, e-commerce, beauty, fintech |
| **Mood visual** | Estilo y tono deseado | Minimal, dark, glassmorphism, brutal |
| **Stack** | Framework indicado o `html-tailwind` por defecto | React, Next.js, html-tailwind |
| **¿Datos/gráficos?** | Sí/No — activa búsqueda `chart` | Dashboard, analytics |

Si alguna señal es ambigua, haz **una sola pregunta** antes de continuar. Nunca múltiples preguntas a la vez.

---

## FASE 2 — Inspiración (WebFetch)

Consulta las webs según el tipo de diseño. **Siempre incluye `interfacecraft.io`** como mínimo.

### Tabla de selección de webs

| Tipo de diseño | Webs a consultar |
|---|---|
| Landing page completa | interfacecraft.io, designspells.com, h1gallery.com, cta.gallery |
| Sección hero / H1 | h1gallery.com, interfacecraft.io |
| Navbar | navbar.gallery, interfacecraft.io |
| Sección CTA | cta.gallery, supagiro.com |
| Bento grid | bentogrids.com, interfacecraft.io |
| Cualquier sección genérica | unsection.com, supagiro.com |
| Componentes Tailwind | scrollxui.dev |
| Patrón de interacción/UX | uiguideline.com, designspells.com |
| Inspiración visual general | designvault.io, interfacecraft.io |
| Dashboard / datos | designvault.io, uiguideline.com |
| SaaS / producto digital | toolfolio.com, interfacecraft.io |
| Efectos 3D o profundidad | spline.design, designspells.com |

### Qué extraer de cada web (máximo 5 puntos por web)

Fíjate específicamente en:
1. Estructura de layout y ritmo de espaciado
2. Uso del color y contraste
3. Jerarquía tipográfica
4. Estados hover/interacción
5. Microanimaciones o transiciones

Escribe estos puntos como bullets antes de pasar a la Fase 3 — alimentarán las keywords de búsqueda.

---

## FASE 3 — Búsquedas en ui-ux-pro-max

Comando base:
```bash
python3 .claude/skills/ui-ux-pro-max/scripts/search.py "<keyword>" --domain <domain>
python3 .claude/skills/ui-ux-pro-max/scripts/search.py "<keyword>" --stack <stack>
```

### Tabla de búsquedas

| Dominio | Cuándo ejecutar | Fuente de keywords |
|---|---|---|
| `product` | Siempre | Señal de industria (Fase 1) |
| `style` | Siempre | Señal de mood + patrones de Fase 2 |
| `typography` | Siempre | Señal de mood |
| `color` | Siempre | Señal de industria |
| `landing` | Solo páginas completas | Estructura de la página |
| `chart` | Solo si hay datos/gráficos | Tipo de dato |
| `ux` "animation" | Siempre | Keyword fija |
| `ux` "accessibility" | Siempre | Keyword fija |
| `ux` "z-index" | Solo si hay modales/overlays | Keyword fija |
| Stack (ej. `html-tailwind`) | Siempre | Stack detectado o por defecto |

### Regla de precedencia (si hay contradicciones entre dominios)

`color` > `style` para decisiones de color
`ux` > todo lo demás para decisiones de accesibilidad e interacción

---

## FASE 4 — Generación con 21st.dev MCP

Con los datos de Fases 2 y 3, construye un prompt estructurado para el MCP. Formato obligatorio:

```
Componente: [nombre del componente]
Estilo: [estilo del dominio style]
Paleta: [colores exactos en hex del dominio color]
Tipografía: [fuente y pesos del dominio typography]
Patrones observados: [bullets extraídos en Fase 2]
Stack: [stack detectado]
Accesibilidad: [reglas del dominio ux accessibility]
```

Si el componente generado incumple el checklist de entrega (ver Fase 5), corrígelo antes de entregar.

**Fallback:** Si el MCP no está disponible, usa la salida del dominio `prompt` de ui-ux-pro-max como guía de generación directa.

---

## FASE 5 — Entrega

Cada sesión de diseño entrega obligatoriamente estos 4 bloques:

### 1. Design Brief
```
Tipo: [página/sección/componente]
Estilo: [estilo elegido]
Paleta: [colores con hex]
Tipografía: [fuentes]
Inspiración: [webs consultadas en Fase 2]
```

### 2. Código
- Archivo `.html` único y autocontenido (para html-tailwind)
- Tailwind CDN + Google Fonts importados inline
- Sin `TODO:`, sin placeholders, sin lorem ipsum en posiciones estructurales

### 3. Checklist pre-entrega (ui-ux-pro-max)

Verificar antes de cerrar:
- [ ] Sin emojis como iconos (usar SVG: Heroicons o Lucide)
- [ ] Iconos consistentes (mismo set)
- [ ] `cursor-pointer` en todos los elementos interactivos
- [ ] Hover states con feedback visual claro
- [ ] Transiciones suaves (150–300ms)
- [ ] Contraste de texto suficiente en light mode (mínimo 4.5:1)
- [ ] Elementos glass/transparentes visibles en ambos modos
- [ ] Navbar flotante con espaciado (`top-4 left-4 right-4`)
- [ ] Sin scroll horizontal en móvil
- [ ] Responsive en 320px, 768px, 1024px, 1440px
- [ ] `alt` en todas las imágenes
- [ ] `prefers-reduced-motion` respetado

### 4. Notas de diseño (3–5 bullets)
- Por qué se eligió cada decisión visual principal
- Qué aportó cada web de inspiración
- Compromisos de accesibilidad realizados (si los hay)

---

## Referencia rápida

```
Usuario describe diseño
        ↓
FASE 1: Extraer tipo + industria + mood + stack
        ↓
FASE 2: WebFetch → interfacecraft.io + webs según tipo
        Extraer 5 patrones visuales por web
        ↓
FASE 3: python3 search.py → product, style, typography, color, ux×2, stack
        (+ landing si página completa, + chart si hay datos)
        ↓
FASE 4: MCP 21st.dev con prompt estructurado
        ↓
FASE 5: Design Brief + Código + Checklist + Notas
```
