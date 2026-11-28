# SEO Radar

[English](README.md) · [Español](README.es.md)

Los datos de SEO viven repartidos entre exportaciones de Search Console, GA4 y SEMrush, y decidir por dónde empezar se lleva más tiempo que el análisis. SEO Radar es un banco de trabajo en el navegador que cruza esas exportaciones, puntúa oportunidades por impacto contra esfuerzo y devuelve un plan de acción concreto. Está pensado para dueños de sitios, equipos internos de marketing y agencias que necesitan prioridades claras sin mandar datos de clientes a un servidor. Cargás los CSV (o arrancás con los datos de ejemplo), y la app detecta queries que pierden posiciones, canibalización, quick wins y fallas on-page en pestañas de Datos, Análisis, Recomendaciones, Contenido y Reporte. El resultado es una herramienta estática, lista para GitHub Pages, hecha con JavaScript y HTML/CSS, que exporta un reporte ejecutivo en Markdown y mantiene los datos en tu máquina salvo que actives la IA opcional.

## Arranque rápido

Abrí `index.html` con doble clic. Todo está embebido, así que funciona hasta desde `file://`, y al primer arranque carga datos de ejemplo.

Servidor local opcional:

```bash
cd seo-radar
npx serve .
# o: python3 -m http.server
```

Forzá los ejemplos con `http://localhost:8000/index.html?demo=1`. Publicación gratis: GitHub Pages (rama `main`, carpeta raíz).

## Qué te devuelve

| Pestaña | Qué hace |
| --- | --- |
| **Inicio** | KPIs de clics, impresiones, CTR y posición, clics recuperables y prioridades del día. |
| **Datos** | Importar, recargar o quitar datasets con autodetección de plataforma. |
| **Análisis** | Queries ganando/perdiendo, oportunidades de snippet/rank/invisibles, páginas con señales, canibalización, quick wins y gaps de SEMrush. |
| **Recomendaciones** | Scoring impacto vs. esfuerzo e insights redactados por IA (opt-in). |
| **Contenido** | Content reviewer: score on-page, checklist accionable, schema sugerido y temas relacionados desde tu GSC. |
| **Reporte** | Exporta un `.md` ejecutivo con análisis y plan de acción. |
| **Ajustes** | Umbrales de detección y configuración de IA. |

## Cómo exportar los CSV

- **Search Console → Rendimiento:** pestaña Queries o Páginas, rango de 28-90 días y **Exportar → CSV**. Admite el formato nuevo y el legacy.
- **GA4:** exportá el informe de páginas de destino o adquisición que quieras cruzar.
- **SEMrush:** exportá investigación orgánica o posiciones como CSV.

## Stack

JavaScript · HTML · CSS · GitHub Pages. Sin backend. La IA es opcional y se activa a mano.

[Read in English](README.md)
