# The Founder · El Arte de Decidir

Infografía web interactiva estilo **libreta de apuntes** sobre la película
**The Founder (2016)** — toma de decisiones, espíritu emprendedor, mentalidad
de negocios, expansión, psicología del fundador y el camino autodidacta de emprender.

**Creado por:** Yáñez Vladimir

## ⚠️ ¿Por qué no se veían las imágenes? (importante)

La primera versión usaba rutas relativas (`img/foto.jpg`). Eso **solo funciona
si la carpeta `img/` está al lado del `index.html`**. Si abrías el HTML suelto,
o subías solo ese archivo (sin la carpeta `img/`) a GitHub Pages, las fotos
quedaban rotas.

**Este ZIP incluye dos versiones y las dos funcionan:**

| Archivo | Cómo lleva las imágenes | Úsalo si… |
| --- | --- | --- |
| `index.html` | Carpeta `img/` (rutas relativas) | Vas a subir el contenido completo del ZIP al repositorio (recomendado: carga más rápida) |
| `index_embedded.html` | Incrustadas en base64 dentro del propio archivo | Quieres mover/enviar **un solo archivo** y abrirlo en cualquier sitio sin carpeta extra |

> Para GitHub Pages con `index.html`: sube **todo** el contenido del ZIP
> (`index.html` **y** la carpeta `img/`). Para la versión de archivo único:
> renombra `index_embedded.html` a `index.html` y sube solo ese archivo.

## Cómo publicarlo en GitHub Pages

1. Crea un repositorio nuevo en GitHub (por ejemplo `the-founder-analisis`).
2. Sube el contenido de esta carpeta: `index.html` y la carpeta `img/`
   (en la web de GitHub: "Add file → Upload files", arrastra ambos, o con git):

   ```bash
   git init
   git add .
   git commit -m "Infografía The Founder"
   git branch -M main
   git remote add origin https://github.com/TU-USUARIO/the-founder-analisis.git
   git push -u origin main
   ```

3. En el repositorio: **Settings → Pages → Source: Deploy from a branch**,
   selecciona `main` y carpeta `/ (root)`. Guarda.
4. En 1–2 minutos tu página estará en:
   `https://TU-USUARIO.github.io/the-founder-analisis/`

## Detalles técnicos

- HTML + CSS puro, sin build ni dependencias. Animaciones con
  `IntersectionObserver` (soporte `prefers-reduced-motion`).
- Tipografías vía Google Fonts (Inter, Caveat, Archivo Black).
- Diseño: libreta cuadriculada con línea de margen roja, polaroids con cinta
  adhesiva, post-its, paleta McDonald's (rojo #C0161D / amarillo #FFC72C).
- Responsive: móvil (375px), tablet y escritorio.
- Imágenes: material promocional de la película obtenido de la web,
  con fines educativos.
