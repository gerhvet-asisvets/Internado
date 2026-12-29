# Memoria de proyecto: AGENTE_01_CHARLAS

## Lecciones de revisión (OT de revisión independiente de la charla HACCP, nov 2026)
- Fallo recurrente de los tiempos: el cuestionario PRE y el POST se meten dentro de otros bloques y el ejercicio queda "opcional" fuera de la duración pedida. Hay que sumar cada bloque por separado (PRE, exposición, preguntas, POST, ejercicio) y usar el mismo número de minutos en el guion, las diapositivas y el cuestionario.
- Al cerrar un cuestionario, revisar cómo se reparten las claves. Una versión anterior tenía las 8 respuestas en "b".
- Unificar los conteos entre documentos (número de no conformidades del ejercicio, minutos del ejercicio).
- Toda cifra de 9 CFR, FSIS o FDA se comprueba en el texto primario, con el subapartado y el tipo de producto. Ejemplo: nitrito en tocino, 120 ppm inyectado o por inmersión y 200 ppm solo curado en seco (9 CFR 424.22(b)).
- Para inspectores y control de calidad, añadir: cómo redactar la no conformidad (requisito, evidencia, hallazgo), regla de muestreo de registros, criterios para aceptar una validación, competencia del equipo HACCP y diferencia de roles entre el auditor interno y el inspector oficial. Al menos la mitad del tiempo, para el bloque operativo.
- Comprobar que una norma por especie (DE 71/2023 y DE 6/2024, carne fresca) se aplica de verdad al tipo de planta del caso (por ejemplo, embutidos) antes de citarla como fundamento.

## Fuentes y bloqueos técnicos
- ecfr.gov redirige a una página de desbloqueo desde el entorno; Cornell LII (law.cornell.edu/cfr/text/9/...) sirve como espejo legible.
- El PDF del Codex CXC 1-1969 en openknowledge.fao.org devuelve 403; la numeración de secciones queda sin verificar.
- El conteo de páginas de un Google Doc no sale con read_file_content. Hay que estimarlo por palabras (unas 500 a 550 por página A4 en prosa) y declararlo como estimación.

## Lecciones de producción (OT de la charla HACCP v1.1, nov 2026)
- Extensión real: un Google Doc creado desde markdown con muchas tablas se infla (unas 150 palabras por página en tablas). La primera carga del documento de apoyo dio 34 páginas. Lo que funcionó: pandoc a .docx, formato con python-docx (A4, márgenes de 2 cm, Arial 10, tablas a 8,5 con interlineado 1), subirlo convertido a Google Doc y medir las páginas exportando a PDF con pdfinfo. Medir antes de subir con soffice --headless --convert-to pdf (da un número parecido; Drive dio 2 páginas más).
- Subir archivos locales a Drive: usar la referencia sha256:<hex>:<ruta> en base64Content; no hace falta pegar el texto. Comprobar después el contenido exportando a text/plain.
- Si una carga sale mal: no se borra. Renombrarla con un sufijo y moverla a VERSIONES_ANTERIORES con update_file, y registrarla en BITACORA.
- Cuadre de 30 minutos que funcionó: apertura 1, PRE 3, contexto 5, operativo 10, ejercicio exprés 5, cierre 1, preguntas 2, POST 3. Cuestionario de 6 preguntas (30 s cada una), todas de aplicación; ejercicio exprés con una sola tarea (redactar una no conformidad) y ejercicio completo como material opcional declarado.
- Para comprobar el reparto de claves, escribirlo en la hoja del expositor (letra y porcentaje) en el momento de redactar.
- Cifras técnicas: Cornell LII (9 CFR) y govinfo (Federal Register en HTML) se leen bien desde el entorno con curl más un extractor de texto.
- La sesión puede cortarse por el límite de uso: dejar los borradores en el scratchpad antes de subir nada y, al retomar, buscar en la carpeta los archivos _v1.x ya creados para no duplicarlos.

## Lecciones de la OT de esquema previo (pechuga de madera, dic 2026)
- Cuando el SUPERVISOR quiere aprobar el esquema antes de las diapositivas, el producto es un Doc corto: objetivos, mensajes por bloque con código de fuente (F§n de la ficha, I§n del informe), secuencia, transición, tabla de diapositivas con fila TOTAL y línea de comprobación de la suma, tabla de correcciones aplicadas por diapositiva, vacíos y decisiones como opciones A/B/C.
- Conservar la numeración de las diapositivas que ya revisaron otros agentes; renumerar solo las que siguen a la eliminada. Así el Coordinador coteja cada corrección por número.
- Algoritmos de decisión: los criterios salen del informe de AGENTE_02 y los destinos solo de la ficha de AGENTE_06. Los anexos del investigador pueden traer destinos de manuales previos que la ficha no verificó: listarlos como "no incluidos".
- Cuadre de 35 min sin ejercicio: apertura 1,5; PRE 3; contenido 24,5; conclusiones 1; preguntas 2; POST 3.
- Al sumar minutos con un script sobre el markdown, filtrar solo la sección de la tabla de diapositivas: otras tablas con filas "D1..." inflan el conteo.
- El reloj del sistema puede ir por detrás de las horas que anota el Coordinador; registrar la hora real y declararlo en riesgos del HANDOFF.
- El validador de HANDOFF está en herramientas/handoff-validator/handoff_validator_v2.py; usarlo antes de subir el YAML.

## Lecciones de la OT de esquema v1.1 (pechuga de madera, dic 2026)
- Al quitar cuestionarios, el tiempo liberado se justifica con una tabla de redistribución (minutos, diapositiva, prioridad, sección de la fuente) y se marca cada contenido añadido con [nuevo vX.Y]: así el Coordinador comprueba que no hay afirmaciones nuevas.
- Colocar la diapositiva nueva donde las siguientes recuperen su número anterior (se quitó la D4 y se añadió D21: D22 a D30 conservaron número). Dar siempre la tabla de correspondencia y avisar que las etiquetas F§5-Dnn e I§8-Dnn usan la numeración vieja.
- Cuadre de 35 min sin cuestionarios ni ejercicio que funcionó: apertura 1,5; patología 7; diferencial 6,5; salud pública 4,5; legal 8; comercial 4; conclusiones 1; preguntas 2; referencias y créditos 0,5.
- Contenido legal extra que la ficha ya tenía y no se había usado: vocabulario del dictamen (apto, retenido, no comestible), ruta del decomiso, retención de lote y faltas del acta. Revisar la tabla normativa completa de la ficha antes de pedir más fuentes.
- El Coordinador puede mandar datos nuevos a mitad de la OT (fecha y lugar): aplicarlos antes de subir y anotarlos en la tabla de cambios como dato recibido durante la OT.
- Si la charla es inminente, declararlo en riesgos del HANDOFF: el circuito esquema, aprobación, documento de apoyo y diapositivas no cabe en un día sin priorizar.
- Decisión "no incluir" un tema: aplicarla de forma estricta (quitar también las frases sueltas) y declarar en riesgos que es reversible.
