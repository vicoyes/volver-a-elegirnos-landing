# Landing Volver a Elegirnos

Landing estatica en HTML/CSS para Transi Psicologia Integral, construida con el mismo sistema visual usado en `clientes/transi-aracil/landing-reencuentro/`.

## Estructura

- `index.html`: landing completa, semantica y sin framework.
- `styles.css`: CSS nativo con variables del sistema Liderar.
- `assets/favicon.svg`: favicon minimalista.
- `assets/img/logo-transi.png`: logo local de Transi.

## Assets remotos

Las imagenes editoriales se sirven desde Cloudinary con `w_600,q_auto,f_auto`:

- Hero: `842A5192_mo9n6q.jpg`
- Beneficios: `842A5231_ffuqly.jpg`
- Cierre: `842A5205_oxj42k.jpg`

Las fuentes externas son Google Fonts (`Lato`, `Playfair Display`) y Material Symbols Outlined.

## Deploy

No hay build step.

1. Publicar esta carpeta como raiz del sitio.
2. Mantener `index.html`, `styles.css` y `assets/` al mismo nivel.
3. Si se usa GitHub Pages, configurar la rama/carpeta en `Settings > Pages`.
4. Si se usa hosting propio, copiar el contenido de `final/` al directorio publico elegido.

## Pendientes antes de produccion

- Sustituir los enlaces `mailto:` si Transi define formulario, WhatsApp o URL de reserva.
- Confirmar que los enlaces sociales son los definitivos.
- Revisar textos legales finales si se publica fuera del dominio principal.
