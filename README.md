# TIC y primera infancia — Aula virtual

Prototipo académico para la Especialización en Pedagogía de la Uniautónoma del Cauca. Construido a partir de `Diseno Instruccional TIC Primera Infancia Final(6).docx` (29 páginas). No requiere compilación, dependencias ni backend.

## Publicación en GitHub Pages
1. Descomprime el ZIP. Conserva la estructura de carpetas.
2. Crea un repositorio público en GitHub (por ejemplo, `tic-primera-infancia`).
3. Sube los archivos y carpetas descomprimidos, no el ZIP. `index.html` debe quedar en la raíz del repositorio. Incluye `.nojekyll` si tu interfaz lo permite.
4. En Settings > Pages, elige Deploy from a branch, `main` y `/ (root)`; guarda.
5. Una vez que GitHub indique la publicación, abre la URL que muestra Pages. Ejemplo orientativo: `https://TU-USUARIO.github.io/tic-primera-infancia/`.
6. Prueba los enlaces externos y los cuestionarios. El proyecto no ha sido publicado desde este entorno.

## Abrir localmente
Abre `index.html` en tu navegador, o usa `python -m http.server 8000` desde esta carpeta y entra en `http://localhost:8000`. El servidor local es preferible para comprobar el almacenamiento y la navegación. Los recursos externos requieren conexión y permisos adecuados.

## Contenido y edición
- `data/course.js`: objeto COURSE con páginas, recursos y banco de preguntas. Los enlaces de cada página están en `embed`, `external` y en el HTML de su campo `body`. Al modificar un enlace, actualiza también su entrada en `resources`.
- `css/styles.css`: estilo responsive, paleta, tipografía y presentación de las fichas.
- `js/app.js`: navegación por hash, progreso, fichas, evaluación y experiencia sonora.
- `assets/logo.png`: logo extraído del encabezado del documento original.
- `assets/forest.svg`: ilustración vectorial original del proyecto.
- Para añadir un recurso colaborativo real, sustituye el aviso correspondiente en `render()` por un enlace autorizado. Para entregas y coevaluación, añade los enlaces institucionales en `worksheet()`; no compartas datos identificables de niños.

## Exploradores sonoros
Entra a Tema 2 > Exploradores sonoros o añade `#sonidos` a la URL. Los cinco audios son aproximaciones sintéticas de Web Audio API; no son grabaciones reales. Se reproducen tras pulsar el botón y se detienen al avanzar. Para usar grabaciones, coloca cinco MP3 autorizados en `assets/audio/`, modifica `playSound(i)` para reproducirlos mediante `new Audio('assets/audio/'+nombre)` y detén el audio al navegar; conserva los cinco índices (ave, lluvia, viento, río, rana). Comprueba que los sonidos sean reconocibles y el volumen moderado. No se ha verificado la percepción sonora en un dispositivo real.

## Alcance y privacidad
Los tres cuestionarios contienen las preguntas y claves originales (5, 5, 20), con 10 preguntas aleatorias por intento final. Los tiempos son 20, 20 y 40 minutos, dos intentos y mejor nota. Las claves son inspeccionables y los registros de LocalStorage modificables. No se trata de una evaluación institucional segura.
Las fichas se guardan en el navegador y pueden exportarse como texto o imprimirse. No equivalen a entregas al tutor. Los foros Genially son orientación; la publicación compartida, comentarios, coevaluación, notas centrales y autenticación necesitan servicios externos. Los enlaces de Moodle, Padlet específico y encuentros no están configurados. Los enlaces existentes de Google Forms y Genially se conservan, pero sus permisos y funcionamiento externo no se comprobaron. La actividad sonora es complementaria y no cambia la nota ni duración académica del curso. No se certifica asistencia ni aprobación.

## Sustentación
Abre Inicio, presenta la ruta, muestra Tema 1 y su laboratorio, Tema 2 y las evaluaciones, y finaliza con Exploradores sonoros. Ensaya el recurso con el navegador y dispositivo que usarás en clase.

Consulta `docs/informe-pruebas.md` antes de publicar.
