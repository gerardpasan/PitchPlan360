# PitchPlan360 by GpM1978

**PitchPlan360** forma parte de **[Appsis360](https://appsis360.com)**, el catálogo de apps de Gerard Pasan Mora.

Usar la app: [pitchplan360.appsis360.com](https://pitchplan360.appsis360.com) · Ficha y capturas: [appsis360.com/apps/pitchplan360/](https://appsis360.com/apps/pitchplan360/) · Manual: [appsis360.com/apps/pitchplan360/manual/](https://appsis360.com/apps/pitchplan360/manual/)

Planificador de entrenos de fútbol base: horario tipo de la temporada, ajustes semana a semana (partidos, festivos, equipos que no entrenan), propuestas automáticas a confirmar, PDF y envío por WhatsApp.

## Archivos

| Archivo | Para qué sirve |
|---|---|
| `index.html` | La aplicación completa |
| `pdf-fonts.js` | Tipografía DM Sans para los PDF |
| `manifest.webmanifest` | Permite instalarla como app en el móvil |
| `sw.js` | Hace que funcione sin conexión |
| `icon-*.png`, `apple-touch-icon.png`, `favicon-32.png` | Iconos de la app (todos en la raíz, sin carpetas) |
| `.nojekyll` | Indica a GitHub Pages que publique los archivos tal cual |

## Publicar en GitHub Pages

1. Sube **todos** los archivos (incluida la carpeta `icons` y el archivo `.nojekyll`) a la raíz del repositorio.
2. En el repositorio: **Settings → Pages**.
3. En *Build and deployment*, elige **Deploy from a branch**, rama `main` y carpeta `/ (root)`. Guarda.
4. En uno o dos minutos la app estará en `https://TU-USUARIO.github.io/NOMBRE-DEL-REPOSITORIO/`.

## Instalar en el móvil

- **Android (Chrome):** abre la dirección y pulsa **Más → Instalar la app en este dispositivo** (o el aviso «Añadir a pantalla de inicio»).
- **iPhone (Safari):** botón Compartir → **Añadir a pantalla de inicio**.

## Dónde se guardan los datos

En esta versión los datos se guardan **en el navegador de cada dispositivo**. Si usas la app en el móvil y en el ordenador, cada uno tiene sus datos.

- **Copia de seguridad:** pestaña *Campos y franjas → Copiar datos (JSON)*. Guarda ese texto.
- **Pasar los datos a otro dispositivo:** pega el texto en *Campos y franjas → Importar datos pegados*.
- Borrar los datos del navegador borra también los datos de la app: haz copias de vez en cuando.

## Actualizar la app

1. Sustituye `index.html` (y el resto de archivos si han cambiado) en el repositorio.
2. En `sw.js`, cambia la línea `const VERSION = 'pitchplan360-v1';` por `v2`, `v3`… para que los móviles descarguen la versión nueva.
3. Al abrir la app, recarga una vez para ver los cambios.
