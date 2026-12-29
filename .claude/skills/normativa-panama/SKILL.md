---
name: normativa-panama
description: Procedimiento de AGENTE_06 para identificar, verificar y citar por artículo la normativa sanitaria de Panamá (MINSA, DINACAVV, MIDA, APA/AUPSA) y separar las referencias internacionales (Codex, OMSA, FSIS).
user-invocable: false
---

# Normativa sanitaria de Panamá — v1.3

## Procedimiento
1. Listar las normas candidatas a partir de la OT y de las fichas previas, consultando CONTROL_INTERNO/FUENTES_NORMATIVAS para no duplicar.
2. Para cada norma, abrir el texto oficial y registrar:
   - entidad, tipo, número, fecha y Gaceta;
   - artículos pertinentes, con su número;
   - modificatorias y derogaciones;
   - vigencia y fecha de consulta.
3. Buscar las derogaciones posteriores dentro de las normas más recientes (por ejemplo, los artículos finales de "deroga"). Que una norma figure como vigente en un índice no basta.
4. Redactar la ficha normativa y el mensaje para el público, separando obligación legal de referencia técnica.
5. Proponer filas DOC para FUENTES_NORMATIVAS, sin repetir las ya registradas.

## Fuentes y accesos
- **gacetaoficial.gob.pa** bloquea el acceso automático (anti-bots). Usar las mismas Gacetas desde el repositorio de la Procuraduría de la Administración (infojuridica.procuraduria-admon.gob.pa), citando ambas.
- **Otros sitios que bloquean clientes automáticos (OT-2026-020):** fsis.usda.gov responde HTTP 403 a curl y a WebFetch. No intentar rodeos (espejos, archivos web). Buscar una reproducción oficial de otra autoridad pública (por ejemplo, Texas DSHS reproduce las directivas FSIS), citarla como tal y marcar la fuente federal pendiente de cotejo. Los PDF de woah.org sí se obtienen con WebFetch (el binario guardado se lee con pdftotext). El eCFR (API del versionador) sigue siendo la fuente primaria accesible del 9 CFR.
- **Buscador de Infojurídica sin resultados:** localizar la ficha por su numsec en `norma_screen.php?numsec=N`. Los numsec son correlativos por fecha de Gaceta: probar valores cercanos a los de una norma de fecha conocida y ajustar hasta dar con el número de Gaceta. Citar el numsec hallado. Solo si así tampoco se encuentra, marcar la norma `pendiente_verificacion`; nunca suponer su vigencia.
- **Derogación de artículos de un decreto modificatorio:** consultar la ficha del modificatorio y la de la norma modificada, porque la afectación puede figurar solo en la primera. Explicar que no revive el texto original y marcar como INTERPRETACION, pendiente de asesoría legal, el efecto sobre la norma de base.
- **Textos escaneados (OCR):** confirmar cada número de artículo en el encabezado del propio artículo antes de citarlo. Las firmas leídas por OCR quedan sin verificar.
- **OCR de Gacetas:** `tesseract -l spa` con `OMP_THREAD_LIMIT=1` y varias páginas en paralelo (unos 3 s por página). Sin limitar los hilos, el OCR en paralelo se bloquea.

- **Búsqueda en Infojurídica que funciona:** POST a `https://infojuridica.procuraduria-admon.gob.pa/especifica.php?ajax=1` con `draw=1&start=0&length=1000` y uno de estos filtros: `gaceta=<número>&exact_gaceta=1` (localiza la norma y su numsec por número de Gaceta); `autoridad=<código del select de especifica>` (MINSA=246, MIDA=228, MICI=227, Asamblea Nacional=8, Asamblea Legislativa=7); `numnorma=<número>`. Devuelve JSON con id (= numsec), tipo, número, fecha, Gaceta y título; para buscar por tema, filtrar los títulos en local. El filtro de columna col6 (título) no funciona solo. Antes de 2000 los numsec no son correlativos por fecha: no barrerlos.

## Checklist de entrega
- [ ] Cada norma lleva artículo, vigencia y fecha de consulta.
- [ ] Derogaciones verificadas dentro de la norma más reciente.
- [ ] Codex, FSIS y 9 CFR presentados como referencia técnica, no como obligación en Panamá.
- [ ] Las interpretaciones jurídicas están marcadas INTERPRETACION y recomiendan confirmar con asesoría legal.
- [ ] Antes de declarar DATO_FALTANTE porque "no existe norma" para una especie o proceso, se abre la ficha de la norma antigua conocida y se leen sus "referencias posteriores": la vigente suele aparecer como "DEROGADO POR". Para RTCA: Panamá los adopta uno a uno por decreto (Ley 26/2013); que un RTCA exista en SIECA no implica que rija en Panamá.
- [ ] Antes de declarar que la norma nacional "no menciona" una condición, buscar en el texto u OCR completo la raíz técnica (p. ej., "miopat", "pectoral"), no solo el nombre común. El DE 147/2022 no nombra la pechuga de madera, pero sí la "miopatía pectoral exudativa" (art. 43, num. 1, lit. h), con efecto de decomiso total.
- [ ] Para cada especie se separa la autoridad de inocuidad en planta (DINACAVV) de la de sanidad animal y emergencias (MIDA-DINASA, Ley 23/1997 Título I), y se revisa si hay resoluciones de emergencia zoosanitaria del MIDA vigentes; si Infojurídica no registra su levantamiento, se marca pendiente_verificacion.
- [ ] No se dividen PDF escaneados grandes con pdfunite (multiplica el tamaño): se deja el enlace oficial.
- [ ] Copias oficiales de más de unos 3 MB: se deja el enlace y se registra el error.
- [ ] Al resumir una falta para el público, se copian los requisitos del literal (finalidad, objeto) y no solo la conducta, y se comprueba que la misma conducta no figure también como falta leve. Ejemplo: DE 8/2026 art. 125 num. 3 lit. a ("para obtener autorización") frente a num. 1 lit. e.

## Lecciones
- **ACT-2026-001 (HACCP carnes):** el art. 126 del DE 8/2026 derogó los arts. 10 y 11 del DE 81/2003 (validación y auditoría HACCP anual). Vigente: inspección periódica según riesgo (DE 8/2026, art. 88). El DE 99/2022 está derogado íntegro. Infojurídica no registra modificatorias del DE 71/2023 ni del DE 6/2024 al 2026-11-15. La ficha del DE 352/2001 no refleja la derogación de 2026. La competencia de la DINACAVV viene de la Ley 430/2024.
- **Norma nacional de aves** (ACT-2026-002): es el DE 147 de 29-12-2022 (MINSA, G.O. 29691-C), vigente, que derogó el DE 368/1995 y el DE 64/1996 (art. 135). En ACT-2026-001 se declaró DATO_FALTANTE por no haber revisado las referencias posteriores del DE 368.
- **Defectos de calidad en aves** (ACT-2026-003): la norma de calidad del producto es el DGNTI-COPANIT 33-2007 (Res. 650/2007, MICI), apartados 5.1 y 5.2. La DINACAVV es competente también en calidad (Ley 430/2024, art. 17). La APA (Ley 206/2021) solo tramita comercio exterior y sustituyó a la AUPSA (art. 41). La Gaceta 25936 está escaneada (52 págs.); el COPANIT ocupa aproximadamente las págs. 3 a 12.
