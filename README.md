# Curso Data Analyst Chile (app)

Esta carpeta es el curso como app instalable (PWA): funciona en el celular y el computador, se abre desde su propio ícono y sirve sin internet después de la primera visita.

## Qué contiene cada archivo

| Archivo | Para qué sirve |
| --- | --- |
| `index.html` | El curso completo: lecciones, ejercicios, soluciones y los datos para descargar |
| `manifest.webmanifest` | La "ficha" de la app: nombre, ícono y colores. El navegador la lee para ofrecer instalarla |
| `sw.js` | El *service worker*: guarda la app en el dispositivo para que funcione sin internet |
| `icons/` | Los íconos de la app en distintos tamaños |
| `.nojekyll` | Le dice a GitHub Pages que publique los archivos tal cual, sin procesarlos |

## Por qué hay que publicarla

Una PWA solo se puede instalar si se abre desde una dirección `https://`. Si abres `index.html` con doble clic, el curso funciona, pero el navegador no ofrecerá instalarlo. GitHub Pages publica la carpeta gratis en `https://TU-USUARIO.github.io/curso-data-analyst-app/`. Además es práctica real del Módulo 0.

## Publicar en GitHub Pages

Abre la terminal (Git Bash en Windows) dentro de esta carpeta y ejecuta:

```bash
git init
```
Convierte la carpeta en un repositorio de Git.

```bash
git add .
```
Prepara todos los archivos de la carpeta para el commit (el punto significa "todo lo que hay aquí").

```bash
git commit -m "Publica el curso como app"
```
Guarda esa versión en la historia con un mensaje que explica qué es.

```bash
gh repo create curso-data-analyst-app --public --source=. --push
```
Crea el repositorio en tu GitHub (`--public`, porque GitHub Pages gratis requiere repositorios públicos), lo conecta con esta carpeta (`--source=.`) y sube los archivos (`--push`).

```bash
gh api -X POST repos/{owner}/curso-data-analyst-app/pages -f "source[branch]=main" -f "source[path]=/"
```
Activa GitHub Pages llamando a la API de GitHub: `-X POST` crea la configuración, `{owner}` lo reemplaza `gh` por tu usuario, y los `-f` indican que publique la rama `main` desde la raíz de la carpeta.

Si prefieres hacer este último paso en la web: en el repositorio, **Settings → Pages → Build and deployment**, elige *Deploy from a branch*, rama `main`, carpeta `/ (root)` y **Save**.

Espera uno o dos minutos y abre `https://TU-USUARIO.github.io/curso-data-analyst-app/`.

## Instalarla

- **Android (Chrome):** abre la dirección, toca el menú ⋮ y luego **Instalar app** (o **Agregar a la pantalla principal**). También aparece el botón **Instalar la app** en el menú del curso.
- **iPhone (Safari):** abre la dirección, toca **Compartir** y luego **Agregar a pantalla de inicio**.
- **Computador (Chrome o Edge):** usa el botón **Instalar la app** del menú del curso o el ícono de instalar en la barra de direcciones.

## Actualizarla

Cuando cambies un archivo:

```bash
git add .
git commit -m "Actualiza el curso"
git push
```
Preparas los cambios, los guardas con un mensaje y los subes. GitHub Pages publica la nueva versión en uno o dos minutos y la app la descarga la próxima vez que la abras con internet.

## Tu avance

El avance (ejercicios marcados y lecciones completadas) se guarda en cada navegador y dispositivo por separado. Si antes marcaste avance en el archivo HTML o en la versión online, la app empieza de cero.
