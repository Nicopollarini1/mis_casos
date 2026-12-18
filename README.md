# Mis casos

App simple para seguir casos de trabajo: empresa, fecha, qué pasó, capturas, estado
(pendiente, esperando respuesta, resuelto) y cómo se resolvió.

Todo se guarda **en una carpeta de tu PC** (no en la nube): `casos.json` con los casos y
`capturas/` con las imágenes y `adjuntos/` con los archivos (PDF, Excel, Word, TXT…). GitHub solo sirve la app; tus datos nunca se suben.

## Publicar en GitHub Pages

1. Subí todos estos archivos a la raíz del repositorio (`index.html`, `manifest.webmanifest`,
   `sw.js`, la carpeta `icons/` y este README).
2. En el repositorio: **Settings › Pages › Build and deployment**
   - Source: **Deploy from a branch**
   - Branch: **main** y carpeta **/ (root)** › **Save**
3. Al minuto queda en `https://TU-USUARIO.github.io/NOMBRE-DEL-REPO/`.

## Instalar como app

Abrí esa dirección en **Chrome o Edge** y tocá **Instalar app** (arriba a la derecha) o el ícono
de instalar en la barra de direcciones. Queda con su ícono en el menú Inicio y la barra de tareas,
y abre aunque no haya internet.

La primera vez elegí la carpeta donde guardar (por ejemplo `Documentos\MisCasos`). Si ya venías
usando el archivo `Mis casos.html`, elegí **la misma carpeta** y aparecen todos tus casos.
Cuando el navegador pregunte por el acceso a la carpeta, elegí **Permitir en cada visita**.

## Uso rápido

- `Ctrl+V` con una captura o un texto copiado › se crea un caso nuevo.
- Estado con un clic; al marcar *Resuelto* se abre "Cómo lo resolví".
- **Archivos adjuntos**: arrastrá o elegí PDF, Excel, Word, TXT o lo que sea. *Abrir* muestra PDF y TXT
  en el navegador; Excel y Word se descargan para abrirlos con su programa. *Guardar* hace una copia donde elijas.
- Lo que quitás no se borra: queda en `capturas/borradas` o `adjuntos/borrados`.
- Cada vez que abrís la app se guarda una copia en `casos-respaldo.json`.

## Actualizar la app

Después de cambiar algún archivo, subí el número de `VERSION` en `sw.js`
(por ejemplo `mis-casos-v2`) para que la app instalada tome los cambios.

## Nota sobre el repositorio

Si el repositorio es **privado**, GitHub Pages necesita un plan pago (Pro, Team o Enterprise).
Con un plan gratuito el repositorio tiene que ser **público**. No pasa nada: el código no
contiene ningún dato tuyo.
