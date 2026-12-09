# SEO Radar

Herramienta de trabajo SEO que conecta tus exportaciones de **Search Console,
GA4 y SEMrush**, detecta oportunidades y te dice **quÃ© optimizar primero**.
Todo corre en tu navegador: los datos nunca salen de la mÃ¡quina (salvo que
actives la IA opcional).

Se inspira en la filosofÃ­a del [Job Alerts](https://github.com/BabylonMood/job-alerts): estÃ¡tico,
rÃ¡pido, sin servidores y listo para GitHub Pages.

---

## Quickstart

**La forma mÃ¡s rÃ¡pida (sin instalar nada):** abrÃ­ `seo-radar/index.html` con
doble clic. Al estar todo embebido, funciona hasta desde `file://` â€” y al
primero abrirlo carga automÃ¡ticamente los datos de ejemplo para que veas el
radar andando.

Con servidor local (opcional, necesario si en algÃºn momento agregamos carga de
archivos externos):
```bash
cd seo-radar
npx serve .        # Node
# o:  python3 -m http.server
```
Y si querÃ©s que los ejemplos se carguen solos por URL:
`http://localhost:8000/index.html?demo=1`

PublicaciÃ³n gratis: GitHub Pages (Deploy from branch â†’ main â†’ `/seo-radar`).

## QuÃ© te devuelve

| PestaÃ±a | QuÃ© hace |
|---|---|
| **Inicio** | KPIs (clics, impresiones, CTR, posiciÃ³n), clics recuperables estimados y prioridades de hoy |
| **Datos** | Importar/recargar/quitar datasets; autodetecciÃ³n de plataforma |
| **AnÃ¡lisis** | Queries ganando/perdiendo, oportunidades por query (snippet / rank / invisibles), pÃ¡ginas con seÃ±ales, canibalizaciÃ³n, SEMrush quick wins + gaps |
| **Recomendaciones** | Motor de scoring impacto vs esfuerzo + insights redactados por IA (opt-in) |
| **Contenido** | Content reviewer: score on-page, checklist accionable, schema sugerido y temas relacionados extraÃ­dos de tu GSC |
| **Reporte** | Exporta un .md ejecutivo con todo el anÃ¡lisis y plan de acciÃ³n |
| **Ajustes** | Umbrales de detecciÃ³n y configuraciÃ³n de IA |

## CÃ³mo exportar los CSVs

**Google Search Console** (`Rendimiento`):
- Resultados de bÃºsqueda â†’ pestaÃ±a **Queries** o **PÃ¡ginas** â†’ slider de fechas
  (para tendencias conviene un rango tipo 28-90 dÃ­as) â†’ **Exportar â†’ CSV**.
- El parser entiende el formato nuevo y el legacy (con columna `Date`).

**Google Analytics 4**:
- Informe de pÃ¡ginas (Acquisition â†’ Traffic acquisition; o ExploraciÃ³n con
  dimensiÃ³n `Landing page + query string`) â†’ **Export â†’ CSV**.
- Tolera las filas de metadata y los encabezados numerados (`1. Land Page, â€¦`) de GA4.

**SEMrush**:
- `Organic Research` â†’ `Organic Research Positions` (ver vistas), o
  `Position Tracking`, exportando **CSV**.

Los encabezados se mapean en inglÃ©s o espaÃ±ol. Lo que no matchee se descarta;
el mensaje despuÃ©s de importar te dice cuÃ¡ntas filas entraron.

## AnÃ¡lisis que hace por reglas

- **Oportunidades de snippet**: top 5 con CTR bajo y muchas impresiones.
- **Escalar posiciones**: queries en el rango medio con volumen.
- **Invisibles**: aparecÃ©s pero con 0 clics.
- **Tendencias**: compara la primera vs segunda mitad de las fechas importadas.
- **CanibalizaciÃ³n**: misma query en varias URLs.
- **SEMrush**: quick wins (pos 11-20, KD baja), near top (2-4) y keyword gaps
  (volumen sin posicionar, cruzado contra tu GSC).
- **Content reviewer**: length de title/meta, keyword, H1/H2, densidad, alt,
  enlaces y temas relacionados de tus propios datos.

## IA hÃ­brida (opcional)

En **Ajustes** podÃ©s conectar un endpoint compatible con OpenAI
(`/chat/completions`, modelo, API key). El motor de reglas detecta los
hallazgos; la IA se encarga de **redactarlos** en lenguaje natural. Se envÃ­a
solo un resumen compacto, no las filas completas. La key queda en
`localStorage` de ese navegador.

## LÃ­mites conocidos

- No hay conexiÃ³n OAuth en vivo todavÃ­a: se alimenta de exportaciones. Un
  prÃ³ximo paso serÃ­a conectar las APIs de Google con credenciales propias.
- Las tendencias necesitan la columna de fecha en el CSV.
- Los umbrales de detecciÃ³n se ajustan en **Ajustes** para reflejar tu
  realidad (volumen, industria, objetivo).
- Los datos viven en `localStorage`: se mantienen por navegador/dispositivo.
  UsÃ¡ **Borrar todos los datos** para empezar de cero.

## Archivos

| Archivo | QuÃ© hace |
|---|---|
| `index.html` | Estructura de la app |
| `css/styles.css` | Estilos (misma identidad que Job Alerts) |
| `js/store.js` | Estado, localStorage, normalizaciÃ³n numÃ©rica/URL/keyword |
| `js/importers.js` | Parseo de CSV + autodetecciÃ³n de plataforma y columnas |
| `js/analyze.js` | Motor de anÃ¡lisis por reglas + scoring de recomendaciones |
| `js/content.js` | Content reviewer (checklist + score + temas relacionados) |
| `js/ai.js` | ConexiÃ³n IA opt-in (OpenAI-compatible) |
| `js/report.js` | Reporte ejecutivo en Markdown |
| `js/samples.js` | Datos de ejemplo embebidos (demo sin servidor de datos) |
| `js/app.js` | Vistas, navegaciÃ³n y eventos |

## Propiedad y uso

Copyright (c) 2027 Iara Carrero. Todos los derechos reservados.

Este proyecto y su contenido son propiedad de Iara Carrero. No se permite su copia, modificación, redistribución ni uso sin autorización escrita previa.

