# Memoria de AGENTE_08_AUDIOVISUAL

## OT-2026-009 (revisión de diapositivas y tríptico, ACT-2026-001)

### Técnicas que funcionaron
- `download_file_content` guarda los binarios en disco y devuelve la ruta. Un Google Slides se exporta con `exportMimeType` `application/pdf` y también como `.pptx`; el `.pptx` sirve para auditar con python-pptx.
- Revisión visual: `pdftoppm -r 60` del PDF de Slides y del PDF de referencia, comparados lado a lado con PIL. Una hoja de contactos de 4x5 pesa menos de 1 MB y se sube sin problemas.
- Auditoría con python-pptx: listar los runs de menos de 24 pt o con una fuente distinta de la declarada, y comprobar que cada diapositiva tiene notas. Calibri o MS-PGothic en `pdffonts` pueden venir solo de las notas y del tema, así que hay que comprobarlo antes de reportarlo.
- `pdffonts` sobre el PDF del tríptico muestra si las fuentes quedaron como Type 3 (Chromium/Skia).
- Para rastrear la fidelidad hay que buscar cada dato en el documento de apoyo y también en la ficha normativa: algunos datos solo están en la ficha.

### Errores que hay que evitar
- Al recortar rótulos para llegar a 24 pt se pierden calificativos clave (deficiente, vigente, firmado). En D15 eso cambió el sentido de la falta grave.
- Un ejemplo ficticio tiene que ilustrar las mismas reglas que enuncia la diapositiva.
- Un impreso necesita sangrado de 3 mm si lleva fondo a sangre, una solapa 2-3 mm más corta en plegado en rodillo y la fuente embebida o declarada con @font-face.
- Contar dos veces las tablas de resumen antes de subir un Google Doc: el informe no se puede editar después y la corrección exige una versión nueva o una fe de erratas.

## OT-2026-012 (diapositivas y tríptico v1.1, ACT-2026-001)

### Técnicas que funcionaron
- Medir antes de guardar: PIL ImageFont con LiberationSans (métricas de Arial), ajuste de línea por palabras y alto de línea de 1,2 veces el cuerpo, con aviso por caja. Es algo conservador (Slides y LibreOffice usan unos 1,15) y evita recortar rótulos para llegar a 24 pt.
- Script de cobertura: cada palabra del texto aprobado de la estructura tiene que aparecer en su diapositiva. Detecta omisiones al instante.
- Cuando el texto aprobado no cabe a 24 pt: llevar las etiquetas a pestañas sobre el borde de la caja, poner a lo ancho las cajas de ejemplo, usar márgenes de 0,5 in en las diapositivas densas, poner el número de artículo en negrita al inicio del bloque y dejar los pies de dos líneas a 12 pt.
- Fijar en el tema del .pptx la fuente latina a Arial (reescribir ppt/theme/*.xml); así no aparece Calibri en la exportación.
- Evitar glifos que Arial no tiene (✗, ✓): LibreOffice los sustituye por otra fuente. Usar "X" o formas.
- Tríptico: las .ttf se incrustan como CID TrueType en Chromium y las .otf (CFF), como Inter, salen como Type 3. Carlito (OFL) con subconjunto de pyftsubset en base64 dentro de @font-face hace la maqueta portable. Página de 303 x 216 mm y TrimBox/BleedBox con pypdf.
- Playwright de Python no está instalado. El de Node funciona con executablePath de google-chrome. Medir el desborde de cada panel con scrollHeight - clientHeight.
- Generar las vistas PNG del tríptico desde el PDF con pdftoppm (sin la franja de la captura de pantalla).
- Hora: escribir siempre la hora de Panamá (TZ=America/Panama date). El reloj del contenedor está en UTC.

### Errores que hay que evitar
- Google Slides corta la línea después de "°" incluso con espacio de no separación ("4 °" / "C"). Solo se ve en la exportación de Slides, no en el PDF de LibreOffice. Verificar cada carga y, si ocurre, mover el salto de línea (párrafo propio o ancho distinto). Me costó dos recargas.
- Antes de subir otra carga, comprobar con search_files qué existe ya en la carpeta, para no duplicar después de una interrupción.
- Una nota visual que pide marcar en verde lo que el ejemplo no dice afirma de forma implícita algo no aprobado. Usar "por comprobar" y declararlo.

## OT-2026-017 (diapositivas v1.2, cambio puntual en una diapositiva, ACT-2026-001)

### Técnicas que funcionaron
- Cambio puntual sobre una versión aprobada: regenerar primero la versión anterior con su script y comprobar que el .pptx sale idéntico parte a parte (zipfile, comparar cada entrada). Luego aplicar solo el cambio y comprobar que solo difieren `slideN.xml` y `notesSlideN.xml`.
- Prueba de "el resto es idéntico": exportar a PDF el Slides anterior y el nuevo, `pdftoppm -r 60` y `ImageChops.difference(...).getbbox()` por página. `None` significa que no hay diferencia de píxeles; en la página cambiada, la caja delimita la zona exacta del cambio.
- El script de cobertura ampliado compara además, por diapositiva, el texto, las notas y la geometría de las formas entre dos .pptx exportados de Slides.
- Una marca de verificación dibujada con `build_freeform` (dos segmentos, línea blanca de 3 pt sobre un cuadrado verde) se conserva bien en Google Slides y evita glifos que Arial no tiene.
- Guardar los scripts de cada OT en la carpeta del scratchpad de esa OT: el de la OT anterior seguía allí y permitió reproducir la versión exacta.

### Errores que hay que evitar
- Si un cambio visual contradice la nota del expositor (por ejemplo, la nota dice "llevan '?'"), hay que ajustar la nota y declararlo como pendiente para el Coordinador, porque la OT puede pedir "sin cambios de texto".
- El handoff-validator del repositorio valida HANDOFF v1.0, no v2.1: no sirve para la v2.1 (OT-2026-005 pendiente). Basta con comprobar que el YAML se puede analizar.

## OT-2026-015 (guía visual de estudio y versión de primer día, ACT-2026-002)

### Técnicas que funcionaron
- Generar todo el contenido desde una lista en Python: cada afirmación lleva su sección de origen y fragmentos literales de la fuente. Con una sola lista salen la guía, el primer día y la tabla de fidelidad (xlsx convertido a Sheet), y el validador busca cada fragmento en el texto exportado (Doc a text/plain, CRLF quitado y espacios normalizados). 664 de 664 hallados.
- Copiar de forma literal las tablas del documento aprobado (filas separadas por tabuladores en la exportación de texto) y extraerlas por número de línea a JSON. Después, comprobar con pdftotext que todas aparecen en el PDF.
- SVG escritos a mano a 1 unidad = 1 px CSS, sin escalar y con texto de 12 px o más (9 pt). Calcular la altura de cada caja por el número de líneas (función de ajuste por palabras de unos 0,47 x cuerpo por carácter) en vez de fijarla.
- Auditoría de Chromium antes del PDF: elementos más anchos que la página y fuentes de menos de 12 px fuera de los SVG. Pie con displayHeaderFooter y footerTemplate (Carlito del sistema a 9 pt).
- Hojas de contactos con PIL desde pdftoppm (-r 40 para el documento completo y -r 80 para las figuras). Con 32 páginas a 40 ppp, el PNG pesa unos 1,9 MB.
- Una subcarpeta nueva: comprobar antes con search_files que no existe en la carpeta del agente (había otras con el mismo nombre en otras carpetas).

### Errores que hay que evitar
- Una figura de página completa que rebasa el alto útil arrastra el pie de figura y deja una página casi vacía. El alto útil de un A4 con márgenes de 12 y 15 mm es de unos 1 000 px, menos el h2, la leyenda y el pie.
- Si los rótulos de un esquema se ponen en una columna estrecha, se superponen. Es mejor apilar los paneles a todo el ancho con una columna de rótulos de unos 60 caracteres.
- Una tabla pequeña dentro de una cuadrícula de dos columnas parte las cifras ("≥ 8" / "h"): usar table-layout fixed y white-space nowrap en los valores.
- No usar `rm` con comodines relativos después de `cd`: el control de seguridad lo bloquea. Escribir los archivos nuevos con otro nombre o usar rutas absolutas en Python.
- Los glifos ✓ ▶ ◆ ■ no están en Carlito; usar formas en CSS o SVG.

## OT-2026-024 (diapositivas de 30 láminas con figuras de PMC, ACT-2026-003)

### Técnicas que funcionaron
- Figuras de PubMed Central: las páginas de figura de PMC y de Europe PMC devuelven "Just a moment..." (verificación de navegador). El PMC Open Access Subset (repositorio público `pmc-oa-opendata` en S3, sin credenciales) trae los JPG originales: listar `?list-type=2&prefix=PMCnnnnnnn.` y bajar `<PMCID>.<v>/<archivo>.jpg`. El `<PMCID>.<v>.json` trae license_code, DOI y cita. El nombre del archivo sale de `<graphic xlink:href>` dentro de `<fig id=...>` del XML (o del fullTextXML de la API REST de Europe PMC, que sí responde).
- Notas del expositor con texto literal: cargar el esquema exportado a text/plain como lista de líneas y armar cada nota con las líneas de los mensajes clave (función L(n...)). Así las notas son literales por construcción.
- Altura de caja calculada con need() (PIL y LiberationSans) y cajas apiladas con esa altura: resolvió los solapamientos de diapositivas densas. La medida a 1,15-1,2 es conservadora: Slides y LibreOffice ocupan menos.
- Control automático de fidelidad: cada número de la pantalla tiene que aparecer en el texto de las fuentes (esquema, informe, ficha); y los títulos se comparan literalmente con la tabla del esquema.
- La conversión pptx a Slides fue fiel a la primera: formas nativas, flechas con tailEnd, triángulos rotados y rótulos en rectángulos redondeados se conservan.

### Errores que hay que evitar
- No superponer una caja de texto sobre una forma del flujo (en D25 tapó el tercer paso). Revisar el render antes de subir.
- Las cajas de texto "laterales" al lado de un diagrama se solapan si el diagrama crece; ponerlas debajo con y calculada.
- Un esquema con mucho texto normativo literal no cabe a 24 pt: declararlo en riesgos y ofrecer pasar texto a las notas, en vez de recortar calificativos.

## OT-2026-025 (exportación a .pptx de las diapositivas aprobadas, ACT-2026-003)

### Técnicas que funcionaron
- Exportar un Slides a .pptx: `download_file_content` con exportMimeType pptx y subir ese mismo archivo con `disableConversionToGoogleType: true`. Comprobar con `cmp` que el archivo subido es el exportado y que los bytes coinciden con la respuesta de Drive.
- Comparar el .pptx exportado con el .pptx de referencia de la OT anterior (texto, notas y número de imágenes por diapositiva) con python-pptx. Si coinciden, la conversión no perdió contenido.
- Detector de recortes: buscar cada palabra de cada diapositiva del pptx en el pdftotext de su página (en el PDF de Slides y en el de LibreOffice). Una palabra ausente indica texto fuera del borde. Así apareció en D7 una línea de créditos cortada que la revisión visual a 60 ppp no había detectado.
- Las fuentes no se incrustan en el pptx que exporta Slides (no lleva ppt/fonts). Hay que declararlo y pedir que se pruebe en el equipo del proyector.

### Errores que hay que evitar
- Las cajas de créditos al pie, de varias líneas a 12 pt, pueden salirse del borde inferior. Revisar siempre la última línea de cada pie, en el render a 90-100 ppp o con el detector de palabras, antes de entregar la versión original.
- handoff_validator_v2 da la advertencia "formato fuera del catálogo" con 'pptx'. Es aceptable, pero hay que declararlo.

## OT-2026-026 (v1.1, corrección de maquetación en una diapositiva, ACT-2026-003)

### Técnicas que funcionaron
- Regenerar la versión aprobada con el script de la OT original y aplicar el mismo posproceso (fijar Arial en ppt/theme/*.xml, guardado ahora como fixtheme.py). Así sale idéntica parte a parte; sin el posproceso solo diferían theme1 y theme2.
- Para que un pie de créditos quepa: medir su altura con need() a 12 pt, colocar la caja de modo que su borde inferior quede a 7,42 in o menos y reducir la fila de fotos con la misma función image() (mantiene la proporción y centra la imagen en la celda). No hace falta tocar el texto.
- Para que un rótulo que sobresale de su caja quepa sin cambiar el texto: bajar 1 pt el cuerpo y centrarlo con tagw(). La anchura que da PIL coincide con la del render de Slides.
- Controles: el detector de palabras con pdftotext da 0 faltantes en la versión corregida y 13 en la anterior, lo que sirve de control positivo. `pdftotext -bbox` da las coordenadas exactas del texto para demostrar que queda dentro de la caja o de la página.
- El pptx exportado desde Slides renumera ppt/media. Las imágenes deben compararse por sha256, no por el nombre de la parte.

### Errores que hay que evitar
- El pie de texto de la propia captura de comparación se salía por la derecha. Medir con textlength (assert) cada línea de las anotaciones en PIL.
