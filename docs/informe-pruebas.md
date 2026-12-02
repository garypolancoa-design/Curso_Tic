# Informe de pruebas

Verificaciones realizadas:
- Extracción directa de la versión Final(6) del diseño instruccional y conservación de los textos, tablas de rúbricas y enlaces recuperados.
- Node.js `--check`: sintaxis válida de `js/app.js` y `data/course.js`.
- Validación de datos mediante Node.js: 22 páginas internas, 16 recursos HTTPS, seis lecturas, tres enlaces Google Forms; 30 preguntas distribuidas 5/5/20, todas con cuatro opciones, clave dentro del rango y justificación.
- Archivos locales y rutas relativas; no se utilizan dependencias externas para la interfaz principal.

No ejecutado con éxito: prueba en navegador automatizado Chromium. El entorno bloqueó tanto `http://127.0.0.1` como `file://` con ERR_BLOCKED_BY_ADMINISTRATOR. Por ello no se certifica funcionamiento visual, auditivo, móvil o persistencia real en el navegador. No se comprobó publicación en GitHub Pages ni permisos de recursos externos.

## Prueba de aceptación manual
- Abrir Inicio, navegar por cada tema, probar menú móvil y teclado.
- Abrir los cuatro Genially, seis lecturas, dos carpetas de video y tres Google Forms.
- Escribir en ambas fichas, recargar, exportar e imprimir.
- Resolver los quices, verificar nota, temporizador, segundo intento, bloqueo tras dos y mejor nota.
- En evaluación final comprobar 10 preguntas distintas por intento, retroalimentación diferida y nota máxima 5.
- Escuchar los cinco sonidos, comprobar reintento, navegación y cierre; sustituir audio sintético por grabaciones naturales si se requiere mayor fidelidad.
- Comprobar avance tras recargar, exportación y reinicio.
- Confirmar que los avisos distinguen guardado local y entrega institucional.
- Verificar contraste, lector de pantalla y accesibilidad en dispositivos reales; no se afirma conformidad WCAG certificada.
