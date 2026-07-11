# CHANGELOG v2 — Landing "Volver a Elegirnos"

**Fecha:** 2026-07-10 18:15 GMT-5  
**Agente:** PRISMA  
**Tipo:** mejora visual / UX / accesibilidad / performance  
**Base:** sistema "Liderar desde la Serenidad" aplicado a Transi Psicología Integral

## Resumen

Se elevó la landing de una versión correcta a una versión visualmente más premium, con mejor jerarquía, ritmo, accesibilidad, conversión y respuesta móvil. Se mantuvieron la estructura, el copy final, la paleta morado/dorado/cream y las tipografías Lato + Playfair Display.

## Archivos modificados

- `/home/hector/.openclaw/workspace/projects/transi-aracil/landings/pareja-volver-a-elegirnos/final/index.html`
- `/home/hector/.openclaw/workspace/projects/transi-aracil/landings/pareja-volver-a-elegirnos/final/styles.css`
- `/home/hector/.openclaw/workspace/projects/transi-aracil/landings/pareja-volver-a-elegirnos/final/CHANGELOG-v2.md`

## Principios PRISMA aplicados

### 01 UX para landings
- Se reforzó el primer contacto con un path claro: "Ver cómo funciona" y "Hablar con Transi".
- Se añadió una franja de confianza temprana con 3 datos clave para reducir incertidumbre antes del primer scroll.
- Se mantuvo un tono no coercitivo, alineado con usuarios en estado emocional vulnerable.

### 02 Accesibilidad
- Se añadió skip link.
- Se preservó HTML semántico y jerarquía de headings.
- Se reforzaron targets táctiles de botones, navegación, footer y FAQ.
- Se añadió foco visible robusto y soporte `prefers-reduced-motion`.
- Se añadieron `width`, `height`, `loading`, `decoding` y `fetchpriority` en imágenes críticas.

### 03 Jerarquía visual
- Se reconstruyó el ritmo vertical sobre baseline de 8px.
- Se refinó escala tipográfica para que el hero sea editorial y potente sin romper lectura.
- Se mejoraron densidad, respiración y contraste entre secciones.
- Se sustituyó la sensación de "cards genéricas" por superficies más intencionales y jerarquizadas.

### 05 Diseño responsive
- Se ajustó mobile-first con CTAs full-width, hero sin solapes y breakpoints suaves.
- Se validó visualmente en 390px y 1440px con Chromium headless.
- Se evitó que titulares, botones y microcopy desborden contenedores.

### 06 Design systems
- Se amplió el sistema de tokens: baseline, radios, sombras, superficies, líneas, estados y colores semánticos.
- Se organizó el CSS con cascade layers: `reset`, `tokens`, `base`, `layout`, `components`, `utilities`.
- Se consolidaron componentes reutilizables: botones, cards, trust strip, method proof, FAQ y footer links.

### 07 Microcopy y CTAs
- Se mantuvieron CTAs específicos y no genéricos.
- Se añadió microcopy de confianza bajo hero y bloque de prueba de método.
- Se evitó presión falsa: el CTA conserva "hablar antes de reservar" como acción honesta.

### 08 Patrones de conversión
- Se añadió prueba temprana de credibilidad: 10 sesiones, mirada 1:1, colegiación CV 06805.
- Se reforzó el "método cerrado" para responder objeción de terapia indefinida.
- Se añadió enlace de baja fricción para resolver dudas antes de empezar.

### 09 Performance
- Se mantiene landing estática sin framework ni build.
- Se redujo dependencia de JS a un script mínimo de FAQ.
- Imágenes no hero usan `loading="lazy"` y `decoding="async"`.
- Hero image usa `fetchpriority="high"` y dimensiones explícitas para reducir CLS.

## Mejoras concretas vs v1

- Hero con composición editorial más fuerte y menos genérica.
- Nuevo trust strip above the fold.
- Nueva capa de diseño con tokens y cascade layers.
- Cards más finas, con mejor sombra, borde, contraste y estados hover.
- Método más claro y defendible, con bloque explicativo de por qué la estructura aporta seguridad.
- Mobile más cuidado: CTAs grandes, lectura estable y sin textos comprimidos.
- Accesibilidad mejorada: skip link, foco, hit areas, reduced motion.
- Performance más consciente: dimensiones de imágenes, lazy loading y fetch priority.

## Validación

- `curl -I http://127.0.0.1:8765/index.html` devuelve `200 OK`.
- Capturas visuales generadas con Chromium headless:
  - Desktop 1440x1400: `/home/hector/snap/chromium/common/prisma-qa/volver-desktop-v3.png`
  - Mobile 390x1200: `/home/hector/snap/chromium/common/prisma-qa/volver-mobile-v3.png`
- Resultado: la versión no queda "a medio camino"; hay mejora visible en dirección de arte, jerarquía, UX, accesibilidad y responsive.

## Fuentes PRISMA consultadas

- `prisma-knowledge/README.md`
- `prisma-knowledge/CATEGORIES.md`
- `prisma-knowledge/01-ux-para-landings/cognitive-inclusion-ux-research.md`
- `prisma-knowledge/01-ux-para-landings/designing-for-distressed-users.md`
- `prisma-knowledge/01-ux-para-landings/users-seamless-integrations.md`
- `prisma-knowledge/02-accesibilidad/accessibility-operational-capability.md`
- `prisma-knowledge/02-accesibilidad/web-dev-tap-targets.md`
- `prisma-knowledge/03-jerarquia-visual/css-baseline-good-bad-ugly.md`
- `prisma-knowledge/04-formularios-y-checkout/forms-ux-webdev.md`
- `prisma-knowledge/05-diseno-responsive/web-dev-learn-css.md`
- `prisma-knowledge/06-design-systems/design-system-ai-ready.md`
- `prisma-knowledge/07-microcopy-y-ctas/microcopy-form-fields-webdev.md`
- `prisma-knowledge/09-performance/core-web-vitals-lcp.md`
- `prisma-knowledge/inbox/raw-investigaciones/08-patrones-conversion-raw.html`

