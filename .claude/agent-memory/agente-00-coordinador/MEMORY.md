# Memoria del Coordinador

## Tarea programada de lectura 6h (2026-11-16)
- create_trigger desde la sesión no guarda conectores (parámetro no disponible en la organización) ni el repositorio como fuente: la sesión disparada arranca sin Drive/Sheets y sin repo. El supervisor los añade editando la tarea en claude.ai; después, "ejecutar ahora" sirve de prueba.
- La sesión disparada con repo carga el coordinador, los agentes y la skill, y tiene Agent. Coste observado: unos 1,5 USD por ciclo en solo lectura.
- Colisión de IDs de BITACORA entre el ciclo programado y la sesión del Coordinador: usar bloques distintos (el ciclo continúa la serie 00xx; la sesión interactiva usa un bloque reservado).
- Un subagente lanzado aunque sea "en primer plano" corre async; un límite de uso lo corta y se reanuda con SendMessage, revisando antes qué archivos ya creó.

## Charla con cadena 06 → 02 → 01 → 08 (2026-12-28)
- Tiempos reales: normativa unos 14 min, investigación unos 17 min, esquema de charla unos 8 min, diapositivas unos 18 min. La cadena completa, con evaluaciones, entra en unas 3 h.
- Los cuatro especialistas corrieron async aunque se pidió primer plano. Aun así escribieron en Drive y Sheets y 08 generó pptx, PDF y capturas sin problema.
- Las horas de la bitácora se toman siempre del reloj (`TZ=America/Panama date`). No estimarlas: en esta sesión quedaron horas adelantadas y hubo que corregirlas con una fila de modificación.
- Al pedir que se verifique un borrador que solo existe en la conversación, hay que pegar en el despacho el texto completo de cada diapositiva. Si no, el verificador deja huecos (pasó con D15).
- Asignar los IDs DOC en la OT de normativa, para que el especialista no tenga que dejarlos "pendientes".
- Si la charla es al día siguiente, proponer pronto que el diseño se haga directamente desde el esquema y dejar el documento de apoyo y el guion para después.
- Al evaluar diapositivas, revisar cada una a tamaño completo, sobre todo el borde inferior: en la hoja de contactos reducida no se vio una línea de créditos cortada en D7 (EV-2026-023), que sí detectó un control automático por palabras.
