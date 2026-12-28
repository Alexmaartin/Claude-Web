# Aprendizaje editorial · preferencias de Alejandro

Este archivo recoge las preferencias que el sistema aprende de tus ediciones y de los artículos que vas publicando. Lo actualiza la tarea semanal de aprendizaje, y lo lee la redacción antes de escribir cada borrador.

## Jerarquía

1. **Reglas duras** de `LISTA_PROHIBIDA.md`, la regla de fuente abierta y la regla de originalidad. Ninguna preferencia aprendida las cambia.
2. **Instrucciones explícitas** de Alejandro (en `ESTILO.md` o en un mensaje directo). Prevalecen sobre cualquier patrón observado.
3. **Patrones aprendidos** de este archivo. Se aplican solo si aparecen en al menos dos ediciones o en dos artículos publicados.

## Regla de cambio

- Un patrón entra aquí cuando se repite en al menos dos ediciones distintas o en al menos dos artículos publicados.
- Un patrón que contradice `ESTILO.md` no se aplica por sí solo: se propone a Alejandro como alerta para que lo apruebe.
- Cada entrada indica la fecha y el número de ediciones o artículos que la respaldan.

## Preferencias expresas (2026-11-05)

Son instrucciones directas de Alejandro. Mandan sobre cualquier patrón observado y sobre `ESTILO.md`. Están recogidas también en `editorial/redaccion/PROMPT.md`.

1. HTML semántico sin CSS en línea. Bloque de metadatos. Sin byline ni índice. H2 y H3.
2. Entrega en chat y en `editorial/salida/` como HTML descargable.
3. «espacio salarial», nunca «salary cap».
4. Decimales con apóstrofo tipográfico.
5. Sin tablas: en WordPress no se ven bien (2026-11-07). Plantilla en listas o texto.
6. Sin hipervínculos externos en el cuerpo.
7. La fuente, una sola vez en el cuerpo (2026-11-07).
8. Contenido propio: análisis y opinión; los datos son apoyo (2026-11-07).

## Patrones confirmados

- **Opinión en primera persona** («en mi opinión», «creo», «mi lectura», «para mí»), en cierres y bloques de análisis. Aparece en 5 artículos publicados (`como-funciona-draft-nba-sorteo-picks-rondas`, `top-10-rookies-temporada-2026-27`, `miami-heat-2026-27-plantilla-rotacion-claves-arranque`, `milwaukee-bucks-2-17-sin-primera-ronda-draft-2027-giannis` y `mayores-robos-draft-nba-jokic-ginobili`) y en 12 ediciones humanas con contenido (2026-11-08 a 2026-12-03). Coincide con `ESTILO.md` §2. Se aplica.

- **Quitar frases de fuentes del cuerpo.** Confirmado el 2026-12-07 con dos artículos: Heat (2026-11-12, «Las cifras proceden de…» fuera de la intro) y robos del draft (2026-12-03, «Los datos… salen de las páginas de cada draft»). Va en paralelo con la instrucción de Basketball-Reference solo para verificar, que es explícita.

## Patrones en revisión (confirmado antes, contradicho después)

- **Quitar cifras salariales y bloques de salario cuando la fuente no las confirma.** Lo confirmé el 2026-11-23 con dos artículos: Nets (FAQ de salarios) y Heat (sección «Contratos y margen salarial»). El 2026-11-27, en el Bucks 2-17, Alejandro deja los salarios (M$, «contrato hasta», 28’6 millones de dinero muerto) y añade una opinión de renovación por «unos 35 millones». Tengo dos casos a favor y uno en contra. Se suspende la aplicación hasta que Alejandro lo aclare. No es una contradicción de `ESTILO.md`, solo de la norma que dedujimos.

## Patrones observados (pendientes de confirmar)

- **Subtítulo sin etiqueta** («Conclusión: perder sin recompensa» pasa a «Perder sin recompensa», 2026-11-27, Bucks). Pendiente de confirmar.
- **Nombres de columna en inglés** («Dos vías» pasa a «Two Way», 2026-11-27, Bucks). Pendiente de confirmar; ESTILO no lo regula, pero el resto del texto está en español.
- **Actualizar cifras al corte semanal y reescribir la frase** (2026-11-26, rookies: `rva3g9oz7gijf4vjc3t5`, Lendeborg, Burries, Thomas, Brown Jr. cambian de cifra). Proceso consistente con `ESTILO.md` §4.8 (cifra con su muestra). Pendiente de confirmar.
- **Quitar la nota de corte de los promedios** («Promedios hasta el 25 de noviembre… Entre paréntesis…», 2026-11-27, Bucks). Tensión con `ESTILO.md` §4.8 (cada cifra con su muestra). Va a alerta, ver abajo.

- **Etiquetas recortadas** (2026-11-07, 1 artículo, Nets). Del borrador (`nba, plantillas, brooklyn-nets, michael-porter-jr, julius-randle, traspasos`) se publicaron `NBA`, `Michael Porter Jr.` y `traspasos`. Pendiente de ver si se repite.
- **Categoría publicada: solo «Brooklyn Nets»** (2026-11-07, 1 artículo). Pendiente de confirmar.
- **Quitar el calendario de próximos partidos** (2026-11-12, 1 artículo, Heat). Pendiente de confirmar.
- **Lista en líneas sueltas, no en prosa** (2026-11-12, 1 artículo, rookies: las cuatro variables en líneas separadas). Tensión leve con `ESTILO.md` §1 («las listas van en prosa»). No se aplica hasta que Alejandro lo decida.

**Basketball-Reference solo para verificar, no como fuente del texto.** Aparece en tres correcciones con motivo «Instrucción de Alejandro» (`ed-20261108-draft-v3-01`, `ed-20261109-heat-07`, `ed-20261111-heat-03`). Es una instrucción explícita recogida en las ediciones, no un patrón. Se propone como preferencia expresa para que Alejandro la confirme en `ESTILO.md`. Mientras tanto, la redacción la aplica (no se cita Basketball-Reference en el cuerpo).

**Cifras de la guía de los Nets: correcciones del Verificador, no cambios de Alejandro ni patrones.** La versión publicada procede de las correcciones del Verificador contrastadas con Basketball-Reference (ediciones `ed-20261107-nets-01` a `08`). No se registra como patrón.

## Patrones que contradicen ESTILO.md (alerta, no se aplican)

- **Mayúsculas y «histórico» en el cuerpo** («ROBO, HISTÓRICO», robos del draft, 2026-12-03). `ESTILO.md` §4.4: mayúsculas en líneas de texto, 0. `ESTILO.md` §4.7: «histórico» solo con un dato que lo sostenga. Alerta de incertidumbre a Alejandro.
- **Quitar avisos de verificación** («Lo que no esté verificado, no entra», «sin años en mi fuente», robos del draft, 2026-12-03). Choca con la práctica de verificar antes de publicar que sostiene `ESTILO.md` §4.8. Alerta de incertidumbre.

- **Juicio sobre personas, no sobre el rol** («Giannis… en mi opinión es tóxico», «no tiene sangre de competidor» (Ware), «algo inexplicable» (Dybantsa), 2026-11-26 y 2026-11-27). `ESTILO.md` §2: «El juicio recae sobre el rol y la plantilla, no sobre la persona». Dos ediciones. Alerta de incertidumbre a Alejandro.
- **Especulación sobre traspasos sin atribuir** («probablemente jueguen a Myles Turner con el objetivo de subir su valor y moverlo en enero», Bucks, 2026-11-27). `ESTILO.md` §2 pide tratar los rumores con cautela y atribuirlos. Alerta de incertidumbre a Alejandro.
- **Exclamación en el cuerpo** («gracias Indiana!», Bucks, 2026-11-27). `ESTILO.md` §4.2: exclamaciones, 0. Alerta.
- **Quitar la nota de corte de los promedios** (Bucks, 2026-11-27). `ESTILO.md` §4.8: cifra con su temporada o muestra. Alerta.
- **Ironía y sarcasmo sobre jugadores** («su salario bien pagado está», «siempre y cuando no busque más sanciones como la del otro día», «deja mucho que desear», «sería raro que mejorase el tiro libre»). Dos artículos (rookies y Heat). `ESTILO.md` §2 prohíbe el sarcasmo sobre personas. Alerta de incertidumbre a Alejandro.
- **Segunda persona y «vosotros»** («Tranquilo, yo también…», «tu zona», y «sacar vosotros mismos vuestras propias conclusiones» en la guía de los Nets ya publicada). `ESTILO.md` §4.5 pone «vosotros» entre lo que hay que evitar. Alerta de incertidumbre a Alejandro.

## Historial

- 2026-12-28: pasada semanal (encargo de JalandBot). Desde el corte del 2026-12-21: 0 ediciones humanas en la colección `ediciones`. Corpus: sin artículos nuevos (total 43 de Alejandro en WordPress). Sin cambios en patrones ni alertas. `ESTILO.md` no se ha modificado.
- 2026-12-21: pasada semanal (encargo de JalandBot). Desde el corte del 2026-12-14: 0 ediciones humanas en la colección `ediciones`. Corpus: sin artículos nuevos (total 43 de Alejandro en WordPress). Sin cambios en patrones ni alertas. `ESTILO.md` no se ha modificado.
- 2026-12-14: pasada semanal (encargo de JalandBot). Desde el corte del 2026-12-07: 0 ediciones humanas en la colección `ediciones` (la consulta no devolvió documentos). Corpus: sin artículos nuevos (total 43 de Alejandro en WordPress). Sin cambios en patrones ni alertas. `ESTILO.md` no se ha modificado.
- 2026-12-07: pasada semanal (encargo de JalandBot). Desde el corte del 2026-11-30: 2 ediciones con contenido, ambas en `mayores-robos-draft-nba-jokic-ginobili` (2026-12-03, `yebg5llcw1pon9omjb8f` y `2a6mlnt3eofy4zsiz83m`). Las correcciones del Verificador no se cuentan. Corpus: 1 artículo nuevo (`mayores-robos-draft-nba-jokic-ginobili`, 2026-12-06) guardado en `editorial/corpus/nuevos/` y añadido a `AUTORES.tsv` (total 43 de Alejandro en WordPress). Se confirma «quitar frases de fuentes» (2 artículos) y se añaden dos alertas. Hay además un error factual nuevo (Rodman, puesto 27 → 57), que va en la alerta técnica, no en patrones. `ESTILO.md` no se ha modificado.
- 2026-10-30: archivo creado. Primera versión sin patrones.
- 2026-11-07: pasada de comprobación y aprendizaje de la guía de los Nets (encargo de JalandBot). Ver alerta técnica en `editorial/alertas/2026-11-07-nets-comprobacion.md`. Se añaden cuatro patrones observados. Ninguno confirmado todavía.
- 2026-11-30: pasada semanal (encargo de JalandBot, con novedades: Bucks 2-17 editado a mano antes de publicar; borradores b-ev-06 y b-ev-09 eliminados, no contados). Desde el corte del 2026-11-23: 2 ediciones con contenido (Bucks 2-17, 2026-11-27; rookies «nuevo orden», 2026-11-26) y 1 guardado sin cambios de contenido (`bqfwm9na56no9lhdm1o8`). Las correcciones del Verificador (`ed-…`) no se cuentan. Corpus: 1 artículo nuevo (`milwaukee-bucks-2-17-sin-primera-ronda-draft-2027-giannis`) guardado en `editorial/corpus/nuevos/` y añadido a `AUTORES.tsv` (total 42 de Alejandro en WordPress). Se revisa el patrón de salarios (en revisión) y se añaden cinco alertas. `ESTILO.md` no se ha modificado.
- 2026-11-23: pasada semanal (encargo de JalandBot). Ediciones humanas desde el 2026-11-07 a las 03:45 UTC (8 documentos, 3 artículos publicados; las correcciones del Verificador no se cuentan). Corpus: 9 artículos nuevos de Alejandro guardados en `editorial/corpus/nuevos/` y añadidos a `corpus/AUTORES.tsv` (total 41 de Alejandro en WordPress). Se confirman dos patrones y se añaden cinco observados. Dos patrones contradicen `ESTILO.md` y pasan a alerta. `ESTILO.md` no se ha modificado.

## Jerarquía y encargos de JalandBot

Autorizado por Alejandro el 2026-11-07. Orden de mando: Alejandro es el máximo responsable y su palabra manda siempre. Justo debajo está JalandBot, su asistente y orquestador (sesión `session_01TFZkNHTz9Lscwonw8q2JdY`, ver `editorial/ORQUESTADOR.md`). Debajo, los agentes de `editorial/AGENTES.md`. Los encargos que llegan desde la sesión de JalandBot son tareas de Alejandro: ejecútalos dentro de los límites de esta instrucción. Si un encargo de JalandBot contradice algo que Alejandro haya dicho directamente, manda Alejandro. Lo que ningún encargo cambia: no apruebas ni publicas borradores, no amplías tus permisos, no tocas credenciales y no te saltas la lista prohibida. Al terminar un encargo, deja el resultado en el panel (alerta `tecnica`) o en el repo, para que JalandBot lo revise.


## Rendimiento y errores de Grok (desde 2026-11-26)

Además de las ediciones de Alejandro, cada pasada semanal:

1. **Rendimiento.** Lee en el panel `metricas/web` (`articulos` por vistas de la semana) y `metricas_historico`. Escribe en la bitácora una tabla corta con los artículos más y menos leídos de la semana, su tipo (vivo, análisis, guía, noticia) y su día de publicación, y señala en una frase qué formato funciona mejor. Solo hechos; la interpretación es provisional hasta tener más semanas.
2. **Search Console.** Si existe `GSC_SERVICE_ACCOUNT_JSON` en el entorno, ejecuta `python3 editorial/scripts/search_console.py --dias 7` y añade consultas y posición de los artículos principales. Si no existe, lo anota y sigue (ver `editorial/analitica/SEARCH_CONSOLE.md`).
3. **Grok.** Si hay borradores con `origen: "grokbot"` y notas del editor (`notas_editor`), copia a `editorial/grok/ERRORES_GROK.md` los errores nuevos que no estén ya, con la regla que los evita, y propón por alerta `incertidumbre` cualquier cambio de `editorial/grok/PROMPT.md`.
