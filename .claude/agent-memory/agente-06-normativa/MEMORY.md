# Memoria de proyecto — AGENTE_06_NORMATIVA

Sin enlaces de Drive, IDs ni datos personales: este archivo está en un repositorio público.

## Fuentes que funcionan
- Infojurídica (Procuraduría de la Administración): la ficha `norma_screen.php?numsec=N` responde con curl e incluye fecha, Gaceta, vigencia y referencias posteriores.
- El buscador `busq_norma` (POST con `ajax=1`) devuelve 0 resultados aunque se le pasen filtros. Localizar la norma por numsec: los numsec son correlativos por fecha de Gaceta. Se prueban valores cercanos a una norma de fecha conocida, se ajusta el rango y luego se recorre en paralelo (unas 120 fichas en menos de 1 minuto).
- numsec útiles (públicos): DE 352/2001 = 31951; DE 81/2003 = 32977; Ley 430/2024 = 62157; DE 8/2026 = 66980; DE 99/2022 = 58917; DE 71/2023 = 61653; DE 6/2024 = 61658; DE 147/2022 (aves, vigente) = 59359; DE 368/1995 (aves, derogado) = 27854; Ley 23/1997 = 27416; DE 251/2013 (PRONSA, MIDA) = 67304; DE 5/2022 (bienestar, MIDA) = 57631; Res. OAL-017-ADM-2025 (IAAP) = 64223; OAL-036-ADM-2025 = 64348; Ley 70/2012 = 46391; Ley 133/2020 = 54152; DE 1617/2014 (notificación) = 48336; Res. 650/2007 (COPANIT 33 pollo) = 38287; DE 1768/2014 (RTCA BPH) = 58915.
- BUSCADOR QUE SÍ FUNCIONA: POST a `especifica.php?ajax=1` con `draw=1&start=0&length=1000` más `gaceta=N&exact_gaceta=1`, o `autoridad=<código>` (MINSA 246, MIDA 228, MICI 227, Asamblea Nacional 8, Asamblea Legislativa 7), o `numnorma=N`. Devuelve JSON con id = numsec. Para buscar por tema, filtrar los títulos en local; col6 sola no filtra.
- Antes de 2000 los numsec NO son correlativos por fecha: no barrerlos.
- Código Terrestre de la OMSA: PDF por capítulo en `woah.org/fileadmin/Home/eng/Health_standards/tahc/current/chapitre_<nombre>.pdf` (aw_slaughter, control_bio_hazard, biosecu_poul_production, avian_influenza_viruses, nd, notification, aw_land_transpt, aw_broiler_chicken).
- Gacetas en `gacetas.procuraduria-admon.gob.pa/<num>_<año>.pdf`. Hay fallos de DNS transitorios: reintentar 2 o 3 veces.
- eCFR: la API versioner exige `--compressed` y una fecha de versión igual o anterior a `up_to_date_as_of` (ver `titles.json`).

## Técnicas
- OCR: `pdftoppm -r 200 -gray` y luego `tesseract -l spa`, siempre con `OMP_THREAD_LIMIT=1` y xargs -P4 (unos 3 s por página). Sin limitar los hilos se bloquea.
- Antes de pasar el OCR, comprobar si la Gaceta tiene capa de texto (pdftotext): la Ley 430 y la G.O. 24411 la tienen.
- El OCR pierde las letras y números de las listas: contar los numerales en el texto o en la imagen y decirlo en el informe.
- Las firmas se confirman renderizando la página a 70 ppp y mirando la imagen.

## Lecciones de ACT-2026-002 (inspección avícola)
- La "norma de aves" que quedó faltante en ACT-2026-001 existía: el DE 147/2022. Antes de declarar que no existe una norma, abrir la ficha de la norma antigua y leer "DEROGADO POR".
- Competencias: inocuidad e inspección en planta = DINACAVV; sanidad animal, enfermedades de denuncia obligatoria, emergencias y bioseguridad de granja = MIDA-DINASA (Ley 23/1997, Título I).
- Panamá adopta los RTCA uno a uno por decreto: no se halló ningún RTCA de carne de aves.
- No dividir PDF escaneados grandes con pdfunite: cada parte multiplica el tamaño (de 4 MB a 72 MB).
- La hora de la bitácora debe tomarse con `TZ=America/Panama date`, porque el reloj del contenedor está en UTC.
- Al reanudar tras una interrupción, revisar en Drive los archivos creados y en BITACORA las filas propias antes de crear nada.

## Errores que hay que evitar (vistos en ACT-2026-001)
- Al resumir una falta, conservar su finalidad u objeto: DE 8/2026 art. 125 num. 3 lit. a dice "para obtener autorización"; la información errónea en la inspección es falta leve (num. 1 lit. e).
- No fechar la competencia de la DINACAVV en el DE 8/2026: viene de la Ley 430/2024.
- DE 71 art. 20: la etiqueta lleva la fecha de empaque, no la de sacrificio (esta va en el documento del distribuidor, art. 36).
- Derogación de artículos modificatorios (DE 8/2026 art. 126 sobre DE 81/2003 arts. 10 y 11): la ficha del DE 352 en Infojurídica no la refleja. Consultar siempre las dos fichas y presentar el efecto como INTERPRETACION.
- Los materiales que circulan sin el expositor (trípticos) deben repetir la reserva de "pendiente de criterio jurídico".

## Lecciones de ACT-2026-003 (pechuga de madera, OT-2026-020)
- El DE 147/2022 no nombra la pechuga de madera, pero sí la "miopatía pectoral exudativa" (art. 43, num. 1, lit. h, decomiso total), sin definirla. Buscar siempre la raíz técnica ("miopat", "pectoral") en el OCR, no solo el nombre común.
- Criterio general para lo no previsto: DE 147, art. 42 (prevalece el MV oficial) y art. 43, num. 2, lits. a, e y f.
- Calidad del pollo: DGNTI-COPANIT 33-2007 (Res. 650/2007), apartados 5.1 y 5.2 (5.2.2: músculo firme y elástico). No hay grados por textura. Está en las págs. 3 a 12 de la G.O. 25936 (escaneada, 52 págs.).
- La competencia de la DINACAVV incluye la calidad (Ley 430, art. 17). APA = Ley 206/2021 (numsec 56108): solo trámites de comercio exterior; sustituyó a la AUPSA. DE 57/2024 (numsec 62543) reglamenta la inspección de alimentos importados.
- FSIS: fsis.usda.gov devuelve 403 a curl y a WebFetch. No intentar rodeos por archivos web (el sistema de permisos los deniega). La directiva estatal de Texas DSHS (MSA 6100.3 Rev. 1) reproduce la 6100.3 y sí se descarga con WebFetch (el binario se guarda y se lee con pdftotext).
- FSIS 6100.3, cap. VII sec. I: el tejido inflamatorio asociado a la pechuga de madera es adulterado y se recorta; la estriación blanca sola es calidad. No aceptar la premisa "solo calidad, no inocuidad" sin matizar.
- woah.org bloquea curl (403), pero WebFetch obtiene el PDF del capítulo. El PDF de FAO del Codex CXC 58 tiene fragmentos con letras desplazadas una posición: descodificar restando 1 al carácter.
- tesseract no viene instalado en contenedores nuevos: apt-get install tesseract-ocr tesseract-ocr-spa (unos 2 min).
