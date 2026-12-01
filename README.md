# Portal Editorial Inteligente

Plataforma editorial moderna orientada a la lectura profunda, la arquitectura de contenido tipado y la inteligencia lectora ejecutada 100% en el cliente (sin rastreadores externos). Construida con **Astro**, **TypeScript (strict)** y **Tailwind CSS v4.3**.

## Arquitectura del Proyecto

```text
├── public/
│   ├── favicon.svg
│   └── images/covers/          # Ilustraciones SVG editoriales locales
├── src/
│   ├── content.config.ts       # Content Layer API con validación estricta en Zod
│   ├── content/
│   │   ├── articles/           # 8 ensayos/análisis en Markdown con digest estructurado
│   │   ├── authors/            # Perfiles del consejo editorial (JSON)
│   │   └── editions/           # Dossiers monográficos curados (JSON)
│   ├── lib/
│   │   ├── content-repository.ts
│   │   └── editorial-engine/   # Dominio puro en TypeScript (isomórfico y testeado)
│   │       ├── types.ts
│   │       ├── reading-metrics.ts   # Palabras, tiempo lectura, riqueza léxica
│   │       ├── recommendations.ts   # TF-IDF en español + afinidad personalizada
│   │       ├── search.ts            # Búsqueda ponderada insensible a acentos
│   │       └── storage.ts           # Perfil lector local en localStorage
│   ├── styles/
│   │   └── global.css          # Tailwind CSS v4.3 (@theme OKLCH, @custom-variant, @utility)
│   ├── layouts/
│   │   └── BaseLayout.astro
│   ├── components/
│   │   ├── SiteHeader.astro
│   │   ├── SiteFooter.astro
│   │   ├── ArticleCard.astro
│   │   ├── CommandSearchModal.astro   # Paleta global Ctrl/Cmd + K
│   │   ├── SmartReadingAssistant.astro # Síntesis 30s/Claves/Glosario/Debate + TTS + Ergonomía
│   │   ├── PersonalizedCurator.astro  # Feed "Recomendado para tu sesión"
│   │   └── NewsletterBox.astro
│   └── pages/
│       ├── index.astro                # Portada editorial asimétrica
│       ├── articulos/index.astro      # Archivo y explorador con filtros combinados
│       ├── articulos/[slug].astro     # Lector inteligente + TOC scroll-spy + progreso
│       ├── ediciones/index.astro      # Índice de dossiers temáticos
│       ├── ediciones/[slug].astro     # Dossier monográfico secuenciado
│       ├── autores/index.astro        # Redacción y publicaciones por autor
│       ├── biblioteca.astro           # Guardados, historial, mapa de afinidad y export JSON
│       ├── api/search-index.json.ts   # Endpoint estático del índice semántico
│       ├── rss.xml.ts                 # Feed RSS 2.0
│       └── 404.astro
└── tests/
    └── editorial-engine.test.ts       # Suite Vitest del motor editorial
```

## Capacidades Destacadas

- **Tailwind CSS v4.3 CSS-First**: Paleta perceptual en **OKLCH** (Papel de Archivo / Edición Nocturna), `@theme`, `@custom-variant dark`, `@utility` editoriales y `@container` queries en tarjetas.
- **Motor Editorial Inteligente (TypeScript puro)**:
  - Cálculo lingüístico automático (tiempo de lectura en español, riqueza léxica y complejidad).
  - Similitud semántica **TF-IDF + coseno** en español con explicabilidad transparente de cada recomendación.
  - Búsqueda instantánea ponderada (título, etiquetas, glosario, subtítulo, autor, resumen) disponible en el Archivo y vía paleta global `Ctrl/⌘ + K`.
- **Asistente de Lectura en cada artículo**:
  - Síntesis en 4 vistas: *Flash 30s*, *Claves*, *Glosario contextual* y *Preguntas de debate*.
  - Narrador de audio nativo (Web Speech API en español), ajuste de tamaño tipográfico (`A-`/`A`/`A+`), Modo Enfoque y copia de cita bibliográfica.
- **Privacidad Local-First**: Marcadores, progreso real de lectura y mapa de afinidad viven solo en `localStorage`, con exportación a JSON y restablecimiento en un clic desde `/biblioteca`.

## Comandos

| Comando | Descripción |
| --- | --- |
| `npm run dev` | Inicia el servidor de desarrollo de Astro |
| `npm run check` | Verifica tipos TypeScript y plantillas `.astro` con `astro check` |
| `npm run test` | Ejecuta las pruebas unitarias del motor editorial con Vitest |
| `npm run build` | Genera el sitio estático optimizado en `dist/` |
| `npm run preview` | Previsualiza el build de producción localmente |
