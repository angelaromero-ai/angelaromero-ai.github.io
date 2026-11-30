# Fuentes de imágenes

Esta carpeta no se publica (GitHub Pages ignora las carpetas que empiezan por `_`).

- `og.html` → genera `og.png` (imagen al compartir el enlace, 1200×630)
- `touch-icon.html` → genera `apple-touch-icon.png` (icono al guardar la web en el móvil, 180×180)

Para regenerarlas, desde la carpeta de la web:

```
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless --hide-scrollbars --window-size=1200,630 --screenshot=og.png _fuentes/og.html
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless --hide-scrollbars --window-size=180,180 --screenshot=apple-touch-icon.png _fuentes/touch-icon.html
```
