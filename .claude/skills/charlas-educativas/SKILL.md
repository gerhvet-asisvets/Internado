---
name: charlas-educativas
description: Procedimiento de AGENTE_01 para charlas técnicas con documento de apoyo de lectura previa, guion con tiempos, estructura de diapositivas, cuestionario pre/post y ejercicio práctico, adaptados al público.
user-invocable: false
---

# Charlas educativas — v1.3

## Procedimiento
1. **Perfil del público:** qué sabe ya, qué necesita hacer después de la charla y qué errores comete.
2. **Documento de apoyo, lectura previa de 8 a 15 páginas.** En cada sección: qué es, por qué importa, cómo se aplica en el trabajo del público y qué norma lo sostiene (con artículo). Incluye datos con fuente, casos, errores frecuentes, glosario, y preguntas probables con su respuesta.
3. **Guion** con minutos por bloque. La suma tiene que cuadrar con la duración pedida.
4. **Estructura de diapositivas:** título, contenido y nota visual de cada una, para AGENTE_08.
5. **Cuestionario pre/post** con respuestas. **Ejercicio** con un caso ficticio marcado como tal. Si la OT los excluye, se omiten; los objetivos se redactan entonces como capacidades operativas y se declara cómo se apoya su logro (exposición, turno de preguntas, documento de apoyo), sin presentarlo como evaluación.
6. **Esquema previo** (cuando el SUPERVISOR pida aprobar el esquema antes de las diapositivas), en un Doc con:
   1. 3-4 objetivos operativos con fuente.
   2. Por bloque: mensajes clave con código de fuente (F§n ficha, I§n informe), secuencia y transición.
   3. Tabla número | bloque | título | idea clave | visual | minutos | fuente, con fila TOTAL y una línea de comprobación de la suma por bloque. La suma se comprueba con un script filtrado solo a esa tabla (no contar otras tablas con filas D1...).
   4. Tabla de correcciones aplicadas por diapositiva.
   5. Vacíos que se dicen en la charla, con la diapositiva donde se dicen.
   6. Decisiones pendientes como opciones A/B/C, sin darlas por tomadas.
   - En una versión nueva: conservar la numeración ya revisada por otros agentes cuando sea posible, entregar siempre una tabla de correspondencia vAnterior → vNueva y avisar que las etiquetas de fuente con número de diapositiva (F 5-Dnn, I 8-Dnn) siguen la numeración que revisaron las fuentes.
   - Si la versión nueva libera tiempo (se quita cuestionario o ejercicio): tabla de redistribución con minutos liberados, diapositiva que los recibe, prioridad atendida y sección de la fuente que justifica el contenido añadido, con fila TOTAL; marcar en el texto cada contenido añadido con [nuevo vX.Y].

## Checklist
- [ ] Los minutos del cuestionario PRE, del POST, de las preguntas y del ejercicio son bloques propios del guion, con un único valor repetido igual en guion, diapositivas y cuestionario. La suma de todos los bloques no supera la duración pedida en la OT. Si el ejercicio no cabe, se dice en el HANDOFF y se propone una versión exprés que sí quepa.
- [ ] Cuestionario: las claves correctas se reparten entre las opciones (ninguna letra en más del 40 % de las preguntas), los distractores son plausibles y al menos la mitad de las preguntas son de aplicación (un caso o un registro), no de memoria.
- [ ] Para charlas de 30 minutos o menos: el cuestionario PRE/POST tiene como máximo 6 preguntas (unos 30 segundos por pregunta) y el ejercicio va en versión exprés dentro de la duración (una sola tarea, por ejemplo redactar una no conformidad); el ejercicio completo queda como material opcional declarado.
- [ ] La extensión del documento de apoyo se mide en el PDF exportado desde Drive (pdfinfo), no se estima por palabras. Los anexos de control (trazabilidad, comparativas) se declaran aparte del cuerpo de lectura.
- [ ] Se usan la misma terminología y las mismas fuentes que los HANDOFF de entrada.
- [ ] Obligación legal separada de recomendación técnica.
- [ ] No se atribuyen opiniones a MINSA.
- [ ] Algoritmos de decisión: los criterios diagnósticos salen del informe de AGENTE_02 y los destinos legales solo de la ficha de AGENTE_06. Todo destino que la ficha no verifique (aunque aparezca en un anexo o manual previo) se lista aparte como "no incluido" con el motivo, y la diapositiva se marca para revisión del Coordinador.

## Lecciones
- **Público de inspectores y control de calidad** (ACT-2026-001): enfocar en cómo verificar un plan HACCP, qué documentos pedir, cómo leer registros, no conformidades típicas y fundamento normativo por artículo. Dar por sabidas las BPM y los POES. Además de qué verificar, enseñar:
  - a redactar la no conformidad (requisito, evidencia objetiva, hallazgo), con un ejemplo;
  - una regla de muestreo de registros;
  - criterios para aceptar una validación (mismo producto, calibre y equipo; punto más frío; peligro de referencia);
  - a verificar la competencia del equipo HACCP;
  - qué hace con el hallazgo el auditor interno y qué hace el inspector oficial.
  Dedicar al menos la mitad del tiempo de exposición al bloque operativo.
- **Cifras técnicas:** toda cifra de una referencia técnica (9 CFR, FSIS, FDA) que pase al documento de apoyo se comprueba en el texto primario y se cita con el subapartado y el tipo de producto exactos. Error visto: nitrito en tocino, 120 ppm inyectado o por inmersión frente a 200 ppm solo curado en seco (9 CFR 424.22(b)).
- **Extensión real de un Doc con tablas** (ACT-2026-001 v1.1): un Doc creado desde markdown con muchas tablas se infla (unas 150 palabras por página en tablas; la primera carga dio 34 páginas). Para controlar la extensión, generar un .docx (pandoc con A4, Arial 10 y tablas a 8,5 pt), subirlo convertido a Google Doc, exportarlo a PDF y contar las páginas.
