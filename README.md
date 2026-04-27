# Economía Fácil (SvelteKit + Firebase)

Proyecto base para enseñar economía a personas sin conocimientos previos.

## Características

- SvelteKit con TypeScript.
- SEO y AEO (estructura orientada a respuestas + metadatos).
- Datos estructurados `schema.org` con `WebSite`, `LearningResource` y `FAQPage`.
- PWA con `vite-plugin-pwa` (instalable y actualización automática del service worker) usando iconos SVG para evitar binarios en PR.
- Integración con Firebase Firestore para guardar textos y enlaces de YouTube.
- Diseño con variables CSS en `:root`, CSS Grid y Flexbox (`space-between`).

## Configuración

1. Copia el archivo de ejemplo:

```bash
cp .env.example .env
```

2. Rellena tus variables de Firebase en `.env`:

```env
VITE_FIREBASE_API_KEY=
VITE_FIREBASE_AUTH_DOMAIN=
VITE_FIREBASE_PROJECT_ID=
VITE_FIREBASE_STORAGE_BUCKET=
VITE_FIREBASE_MESSAGING_SENDER_ID=
VITE_FIREBASE_APP_ID=
```

## Ejecutar

```bash
npm install
npm run dev
```

## Recomendación de producción

Configura reglas de Firestore para validar campos (`titulo`, `descripcion`, `youtubeUrl`, `categoria`) y evitar escritura malformada.


## Visualizar sin instalar dependencias

Si tu entorno bloquea `npm install`, puedes abrir una vista previa estática:

```bash
python -m http.server 4173
```

Luego entra a:

- `http://localhost:4173/static/demo.html` (vista visual rápida)
- `http://localhost:4173/` (archivos del proyecto)


## Solución al error de dependencias en `npm install`

Si veías un conflicto de peers con `@sveltejs/kit`, la causa habitual es mezclar `vite@6` con versiones de plugins que todavía esperan `vite@5`.

Este proyecto está fijado para compatibilidad estable en:

- `@sveltejs/kit@^2.17.1`
- `svelte@^5.16.0`
- `vite@^5.4.19`
- `vite-plugin-pwa@^0.20.5`

Con esa combinación no necesitas `--force` ni `--legacy-peer-deps`.
