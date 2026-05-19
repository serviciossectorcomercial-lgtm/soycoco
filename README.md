# Soy Coco — Sitio Web

## Estructura
```
soycoco/
├── index.html        ← Página principal
├── vercel.json       ← Config de Vercel
├── assets/
│   └── coco.png     ← Imagen del personaje
└── README.md
```

## Cómo subir a Vercel

### Opción 1: Drag & Drop (más fácil)
1. Ve a https://vercel.com y crea cuenta gratis
2. En el dashboard, haz clic en "Add New → Project"
3. Arrastra la carpeta `soycoco/` directamente
4. Vercel detecta que es HTML estático y lo publica
5. ¡Listo! Te da una URL tipo `soycoco.vercel.app`

### Opción 2: GitHub (recomendado para actualizar fácil)
1. Sube la carpeta a un repositorio en GitHub
2. En Vercel, conecta tu cuenta de GitHub
3. Importa el repositorio
4. Cada vez que hagas push, el sitio se actualiza solo

## Cómo agregar tus videos de YouTube
En `index.html`, busca estas líneas y reemplaza `VIDEO_ID_1`, `VIDEO_ID_2`, `VIDEO_ID_3`:
```
onclick="loadVideo('thumb1','VIDEO_ID_1')"
```
El ID de YouTube es la parte después de `?v=` en la URL.
Ejemplo: `https://youtube.com/watch?v=dQw4w9WgXcQ` → ID es `dQw4w9WgXcQ`

También actualiza los títulos y categorías de cada video en las tarjetas.

## Dominio personalizado
En Vercel puedes conectar un dominio propio (ej: soycoco.com) gratis en Settings → Domains.

## Formulario de email
El formulario actualmente es visual. Para que guarde correos reales:
- Usa **Formspree** (gratis): reemplaza el `onsubmit` con action de Formspree
- O conecta **Mailchimp** / **ConvertKit** para email marketing
