# Zen Flow — sitio web

Sitio estático de [zenflow.com.ar](https://www.zenflow.com.ar/), migrado desde Framer a HTML/CSS puro para hostear gratis en GitHub Pages.

## Estructura

```
index.html              → Home
comofunciona/index.html → /comofunciona
contacto/index.html     → /contacto
assets/css/styles.css   → estilos compartidos
assets/img/             → imágenes (bajadas del CDN de Framer y optimizadas)
CNAME                   → dominio custom (www.zenflow.com.ar)
```

Sin build, sin dependencias: se edita el HTML/CSS directo y se pushea.

## Deploy en GitHub Pages

1. Crear un repo en GitHub (por ej. `zenflow-web`) y pushear este directorio.
2. En el repo: **Settings → Pages → Source: Deploy from a branch → `main` / root**.
3. En **Settings → Pages → Custom domain** poner `www.zenflow.com.ar` (el archivo `CNAME` ya lo deja configurado en cada deploy).
4. En el DNS del dominio (donde esté delegado `zenflow.com.ar`):
   - `www` → CNAME → `<usuario>.github.io.`
   - raíz (`@`) → registros A → `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
5. Esperar la validación DNS en GitHub y activar **Enforce HTTPS**.
6. Verificar que todo funcione y recién ahí dar de baja el plan de Framer.

## Notas

- El formulario de contacto no tiene backend: al enviar abre WhatsApp (+54 9 223 624-4791) con el mensaje precargado.
- Las URLs `/comofunciona` y `/contacto` se mantienen iguales que en Framer para no perder SEO.
