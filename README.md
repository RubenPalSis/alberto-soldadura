# Alberto · Soldadura industrial

Web profesional para un soldador autónomo en Zaragoza, orientada a presentar sus servicios y facilitar solicitudes de información.

**[Ver la web publicada](https://rubenpalsis.github.io/alberto-soldadura/)**

## Funcionalidades

- Presentación de experiencia y servicios de soldadura industrial.
- Diseño responsive, con fotografías e información de contacto.
- Formulario de consulta con validación en el navegador que prepara un mensaje de WhatsApp, sin backend propio.
- Metadatos orientados a búsquedas locales.

## Tecnologías

HTML5, CSS3 y JavaScript vanilla. Sitio estático sin dependencias de compilación.

## Desarrollo local

```bash
python3 -m http.server 8000
```

Abre <http://localhost:8000/>. Comprueba la vista móvil, la navegación y la validación del formulario con datos ficticios; no envíes consultas reales durante las pruebas.

## Estructura

- `index.html`: contenido, servicios y contacto.
- `styles.css`: identidad visual y estilos responsive.
- `main.js`: comportamiento del formulario.
- `image/`: recursos gráficos.

Publicación estática mediante GitHub Pages.
