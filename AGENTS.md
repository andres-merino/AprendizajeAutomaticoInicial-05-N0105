# Instrucciones del proyecto

## Contexto y objetivo

- Este repositorio contiene los materiales de Aprendizaje Automático Inicial (05-N0105), período 2026-2.
- El curso comienza el 26 de octubre de 2026.
- El objetivo es mejorar progresivamente los apartados existentes; no agregar temas ni ampliar el temario.
- Cada semana se revisarán las clases correspondientes a esa semana y sus materiales relacionados. No asumir qué clases corresponden a una semana sin consultar el cronograma y las indicaciones del docente.
- La fuente de referencia para sesiones, contenidos, feriados y evaluaciones es `0-Cronograma/Cronograma.tex`. Consultarla en cada revisión; la numeración de archivos no equivale necesariamente a la secuencia de sesiones.
- Cada sesión dura 2 horas. El cronograma contempla sesiones de lunes a jueves durante ocho semanas, con las excepciones que allí se indican.

## Organización de guiones y sesiones

- Los guiones se guardan en `2-Clases/` y se nombran `Clase01.tex`, `Clase02.tex`, etc.; conservar los sufijos existentes. `Clase00.tex` es la plantilla.
- Un mismo guion puede abordarse en una o más sesiones. No dividir ni renumerar guiones solo para hacerlos coincidir con los días de clase.
- Consultar el cronograma para distribuir las actividades entre sesiones de 2 horas.

## Perfil y entorno

- Los estudiantes cursan quinto nivel de Ciencia de Datos y conocen Python, estadística, álgebra lineal, PCA y optimización.
- Aprovechar esos conocimientos previos y concentrar las explicaciones en su aplicación al aprendizaje automático, sin ampliar el temario.
- El entorno principal de los estudiantes es Google Colab. Revisar estáticamente que rutas, acceso a datos, dependencias e instrucciones sean adecuados para ese entorno.
- En los ejercicios de aplicación, los estudiantes deben usar el conjunto de datos que seleccionaron en las primeras semanas. El conjunto Pokémon puede emplearse como ejemplo en clase, pero no como alternativa para esos ejercicios.
- La revisión abarca todos los componentes: explicaciones, actividades de clase, notebooks, ejercicios y evaluaciones.

## Restricciones de ejecución

- Nunca compilar archivos `.tex`, ni generar o regenerar sus PDF u otros derivados. La compilación corresponde exclusivamente al docente.
- Nunca ejecutar notebooks `.ipynb`, ni completos ni por celdas; tampoco ejecutar su código extraído, entrenar modelos o usar herramientas que ejecuten notebooks para validarlos o exportarlos. Esa ejecución corresponde exclusivamente al docente.
- No lanzar workflows o comandos que compilen LaTeX o ejecuten notebooks.
- Se permite leer y editar los archivos fuente y hacer comprobaciones estáticas: estructura JSON, sintaxis, rutas, enlaces locales y coherencia del contenido, sin ejecutar el código de los notebooks.
- Conservar las salidas y los contadores de ejecución existentes de los notebooks, salvo indicación expresa del docente.
- Al informar resultados, distinguir la revisión estática de la validación por ejecución. Nunca afirmar que un documento compila o un notebook funciona si no se ha verificado; indicar que esa comprobación queda a cargo del docente.

## Revisión semanal

1. Identificar las clases y los materiales de la semana con el cronograma y la solicitud del docente.
2. Revisar conjuntamente guiones de clase, notebooks, ejercicios, resúmenes y actividades de evaluación relacionados, cuando existan.
3. Priorizar corrección conceptual y metodológica, claridad de las instrucciones, secuencia didáctica y coherencia entre materiales.
4. Cuidar la separación entre entrenamiento y prueba, la prevención de fuga de información, la selección de métricas y la reproducibilidad mediante revisión estática.
5. Mantener el alcance y el nivel introductorio del curso. Mejorar ejemplos y explicaciones dentro de los temas existentes.
6. Presentar primero las observaciones y propuestas, antes de editar materiales docentes. Señalar el archivo o apartado afectado, el problema y la mejora propuesta; priorizar por importancia y considerar las 2 horas disponibles por sesión. Esperar la selección o autorización del docente antes de aplicar esas propuestas. Una solicitud explícita de cambios concretos autoriza su implementación.
7. Resumir qué se cambió, qué se comprobó estáticamente y qué debe compilar o ejecutar el docente.

## Preparación de evaluaciones

- En cada revisión semanal, consultar tanto las evaluaciones de esa semana como las próximas que requieren preparación o envío anticipado. Incluir consignas, rúbricas, datos, materiales de apoyo e hitos de seguimiento cuando correspondan.
- Informar qué evaluaciones hay que alistar, para qué fecha y qué falta revisar. No esperar a la fecha de entrega para revisar una actividad que debe enviarse antes.
- Para la primera semana (26 al 29 de octubre de 2026), revisar las clases 01–04: introducción, conceptos básicos, partición y preparación básica de datos, y primer modelo supervisado. El taller Mi segundo modelo se inicia al cierre de esa semana y se completa en el taller de implementación de la segunda semana. El Reto 1 debe estar listo para su envío el 27 de octubre.
- Referencia inicial de hitos del cronograma, todos de 2026; comprobar siempre el archivo fuente por si cambia:
  - Reto 1: envío el 27 de octubre y entrega final el 23 de noviembre. Consultar los hitos de seguimiento en el cronograma y el aula virtual.
  - Cuestionario 1: 11 de noviembre.
  - Videoexplicación 1: envío el 12 de noviembre y entrega el 19 de noviembre.
  - Cuestionario 2: 18 de noviembre; Examen 1: 19 de noviembre.
  - Videoexplicación 2: envío el 24 de noviembre y entrega el 9 de diciembre.
  - Reto 2: envío el 25 de noviembre y entrega el 16 de diciembre. Los hitos de avance son orientativos y se describen únicamente en la consigna del reto.
  - Cuestionario 3: 10 de diciembre; Examen 2: 15 de diciembre.
  - Exposición sobre artículos de aplicación de aprendizaje automático, 16 y 17 de diciembre. Aporta únicamente al criterio 3.1 y se centra en el componente no supervisado del artículo.
  - Evaluación del Reto 2, 17 de diciembre. Es una prueba de opción múltiple sobre los resultados del reto y aporta al criterio 3.2.
- Si falta una fecha o existen discrepancias entre cronograma y consignas, presentarlas como observación al docente sin resolverlas mediante cambios unilaterales.

## Criterios de edición

- Trabajar y comunicarse en español, con redacción clara y directa.
- No insertar fechas de sesiones o entregas en guiones y consignas; mantener la programación en el cronograma y el aula virtual. Conservar el período académico y el año de referencia de los datos para identificar las versiones.
- Respetar las plantillas LaTeX, los estilos, las convenciones y la estructura existentes.
- Conservar las ideas, definiciones y organización del docente; realizar correcciones puntuales cuando haya errores, sin sustituir bloques por enfoques nuevos.
- No añadir párrafos de distribución del tiempo ni secciones de fuentes o referencias a los materiales, salvo petición expresa del docente.
- Evitar modificaciones masivas, renombrados y cambios en materiales de otras semanas que no sean necesarios para la tarea.
- No modificar resultados de aprendizaje, ponderaciones, rúbricas, fechas o políticas del curso por iniciativa propia; consultar cuando una mejora requiera esos cambios.
- En las preguntas de opción múltiple, redactar distractores plausibles con longitud, complejidad y estructura comparables a la respuesta correcta, evitando pistas formales y conservando una única respuesta inequívocamente correcta.
- No crear PDF, salidas de ejecución ni otros artefactos generados como parte de una revisión.
- Incorporar a este archivo los acuerdos de trabajo que el docente establezca posteriormente.
- Para la Videoexplicación 2, mantener la duración de referencia de 6:00 con tolerancia de ±90 segundos, coherente con su rúbrica.
- La Videoexplicación 2 aborda un modelo supervisado distinto de los estudiados en clase o una variante nueva de uno de ellos. La variante debe introducir un cambio en la formulación, el entrenamiento o la forma de predecir.
- Los retos 1 y 2 utilizan la misma base de gestión de residuos municipales del INEC, edición 2024; el Reto 2 continúa el contexto y la organización del Reto 1 mediante aprendizaje supervisado. Este acuerdo sustituye la selección de datos por equipo para el Reto 2; los ejercicios de aplicación mantienen su acuerdo propio.

- En los notebooks, utilizar únicamente las particiones de entrenamiento (train) y prueba (test), sin un tercer conjunto fijo de validación. Calcular y presentar las métricas primero en entrenamiento y luego en prueba. Cuando corresponda al tema, la validación cruzada se realiza solo dentro de entrenamiento, sin usar prueba para seleccionar hiperparámetros.

## Uso de Graphify

- Consultar los resultados existentes en `graphify-out/` como apoyo para localizar relaciones entre clases, conceptos, notebooks y evaluaciones antes de una revisión transversal.
- Empezar por `graphify-out/GRAPH_REPORT.md`; consultar `graph.json` para relaciones específicas y `memory/` y `reflections/LESSONS.md` para antecedentes de análisis. `graph.html` ofrece una representación visual del grafo.
- El grafo es un índice auxiliar, no la fuente de verdad. Comprobar cada hallazgo en los archivos fuente actuales y usar `0-Cronograma/Cronograma.tex` para la planificación vigente.
- Comprobar la fecha de los resultados: el informe existente fue generado el 18 de agosto de 2026 y puede no reflejar cambios posteriores. Distinguir relaciones extraídas de relaciones inferidas o ambiguas.
- Las recomendaciones históricas de Graphify no autorizan cambios ni sustituyen los acuerdos actuales: no ampliar el temario, presentar primero observaciones y nunca compilar LaTeX ni ejecutar notebooks.
- No regenerar el grafo como parte rutinaria de cada revisión. Si se solicita actualizarlo, comprobar primero que el procedimiento solo analiza los fuentes y no compila documentos ni ejecuta código de notebooks.
- Mantener `graphify-out/` como artefacto local excluido de Git, conforme a `.gitignore`; no forzar su incorporación al repositorio.

## Acuerdos por definir

- La política de uso de IA y el manejo de soluciones y materiales exclusivos del docente están pendientes de definición. No inventar ni incorporar reglas al respecto; presentar alternativas cuando sea pertinente y acordarlas con el docente antes de modificar los materiales.
