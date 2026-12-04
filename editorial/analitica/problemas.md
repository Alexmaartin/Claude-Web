# Problemas abiertos · undraftedzone.com

Lo mantiene el agente de Analítica cada día (ver `PROMPT.md` y `CONTEXTO.md`, sección 3). Última actualización: 04/12/2026, con datos hasta el 03/12.

| Problema | Detectado | Último visto | Días abierto | Estado | Nota |
|---|---|---|---|---|---|
| 410 en la portada «/» (también a Googlebot) | 15/11 | 03/12 | 18 | abierto | 03/12 (día de Madrid): 98 respuestas 410 en el día, frente a 156 el 02/12 y 188 el 01/12. En la muestra de «/», 96 de 439 (22 %). Googlebot recibe 410 en 98 de 449 peticiones de la muestra (22 %). Sigue siendo prioridad. |
| Caché casi apagada | 14/11 | 03/12 | 19 | abierto | 03/12: 21,2 % en el día de Madrid y 17,0 % en el día UTC. Mejor que los días anteriores, pero sin cambio de configuración a la vista. |
| xmlrpc.php accesible | 14/11 | 03/12 | 19 | abierto | 03/12: en la muestra, 12 respuestas 403 y 2 respuestas 200. Hay que bloquearlo del todo. |
| 404 en `/data/wp/posts/<equipo>.json` | 22/11 | 03/12 | 11 | abierto | 03/12: vuelven los 404 de JSON de equipos en la muestra (Miami Heat, Brooklyn Nets, Houston Rockets, Utah Jazz, Washington Wizards, Milwaukee Bucks, Chicago Bulls, New Orleans Pelicans…). Revisar la generación de los archivos. |

## Resueltos

| Problema | Detectado | Resuelto | Nota |
|---|---|---|---|
| Falta favicon.ico | 15/11 | 22/11 | Responde 200 en la muestra del 22 al 03/12. |
| 404 imagen Celtics | 17/11 | 23/11 | No aparece en la muestra del 22 ni del 23. Causa probable: la raya «–» del nombre de archivo. Revisar si reaparece. |

## Recurrentes

- 403 en un artículo legítimo sobre el draft.
- 429 en las fuentes y el logo de la propia web.
- 503, 429 y 504 entre `/wp-json` y el Worker de respaldo.
- Los PNG se llevan buena parte del ancho de banda.
- Escáneres que buscan `.env`, `.php` sueltos, `/wp-admin/`, `xmlrpc.php`, configuraciones (`config.sh`, `.yml`, `application.properties`, `.claude/settings.json`), copias de seguridad (`.zip`, `.sql`, `.bak`) y rutas de depuración. 30/11: oleadas de 08:00 y 13:00 (Madrid), con origen mayoritario en Bélgica. 01/12: oleadas de 12:00, 17:00 y 22:00 (Madrid), con origen mayoritario en EE. UU. y Bélgica. 03/12: 2.437 peticiones y 41 % de 4xx, con una franja de 09:00 a 10:00 con 4xx (sobre todo 403) y un pico de lectura a las 19:00 (488 peticiones, sobre todo 200, sin 4xx relevantes). ChromeHeadless queda en 1,0 % de la muestra. Pendiente de confirmar en los logs del origen antes de decidir un bloqueo.
- Peticiones a ficheros de datos del propio sitio (`/data/wp/categorias.json`, `/data/partidos.json`, `/data/wp/indice.json`): 231, 188 y 128 el 03/12. No está claro si las pide el front de forma normal o un crawler. Revisar antes de cambiar nada.
