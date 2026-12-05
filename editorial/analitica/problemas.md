# Problemas abiertos · undraftedzone.com

Lo mantiene el agente de Analítica cada día (ver `PROMPT.md` y `CONTEXTO.md`, sección 3). Última actualización: 05/12/2026, con datos hasta el 04/12.

| Problema | Detectado | Último visto | Días abierto | Estado | Nota |
|---|---|---|---|---|---|
| 410 en la portada «/» (también a Googlebot) | 15/11 | 04/12 | 19 | abierto | 04/12 (día de Madrid): 83 respuestas 410 en el día. En la muestra de «/», 83 de 496 (17 %). Googlebot recibe 410 en 83 de 307 peticiones de la muestra (27 %). Sigue siendo prioridad. |
| Caché casi apagada | 14/11 | 04/12 | 20 | abierto | 04/12: 8,6 % en el día de Madrid y 11,1 % en el día UTC, frente al 21,2 % del 03/12. Sin cambio de configuración a la vista. |
| xmlrpc.php accesible | 14/11 | 04/12 | 20 | abierto | 04/12: en la muestra, 19 respuestas 403 y 2 respuestas 200. Hay que bloquearlo del todo. |
| 404 en `/data/wp/posts/<equipo>.json` | 22/11 | 03/12 | 12 | abierto, sin confirmar | El 04/12 no aparecen 404 de JSON de equipos en la muestra; en su lugar, sondeos de ficheros de configuración con 404 y 429. Vigilar un día más antes de cerrarlo. |
| 503 y 504 del origen durante las oleadas de escáneres | 04/12 | 04/12 | 1 | abierto, nuevo | 04/12: 58 respuestas 504 a las 00:00 y 83 a las 02:00, y 503 a las 02:00, 07:00 y 14:00 (Madrid). Coinciden con las oleadas de sondeos. El origen se queda sin respuesta: es un impacto real en la web, no solo en las cifras. |

## Resueltos

| Problema | Detectado | Resuelto | Nota |
|---|---|---|---|
| Falta favicon.ico | 15/11 | 22/11 | Responde 200 en la muestra del 22 al 04/12. |
| 404 imagen Celtics | 17/11 | 23/11 | No aparece en la muestra del 22 ni del 23. Causa probable: la raya «–» del nombre de archivo. Revisar si reaparece. |

## Recurrentes

- 403 en un artículo legítimo sobre el draft.
- 429 en las fuentes y el logo de la propia web.
- 503, 429 y 504 entre `/wp-json` y el Worker de respaldo.
- Los PNG se llevan buena parte del ancho de banda.
- Escáneres que buscan `.env`, `.php` sueltos, `/wp-admin/`, `xmlrpc.php`, configuraciones (`config.sh`, `secrets.yaml`, `.azure/credentials`, `application.properties`), documentación de API (`/redoc`, `/playground`) y copias de seguridad (`.zip`, `.sql`, `.bak`). 30/11: oleadas de 08:00 y 13:00 (Madrid), con origen mayoritario en Bélgica. 01/12: oleadas de 12:00, 17:00 y 22:00 (Madrid), con origen mayoritario en EE. UU. y Bélgica. 03/12: pico de lectura a las 19:00, sobre todo 200. 04/12: 3.397 peticiones, con oleadas de 00:00, 02:00 y 07:00 (Madrid) de sondeo y 403, y una franja de 14:00 con 619 respuestas 200 de un navegador Opera. ChromeHeadless queda en 0,4 % de la muestra. Pendiente de confirmar en los logs del origen antes de decidir un bloqueo.
- Peticiones a ficheros de datos del propio sitio (`/data/wp/categorias.json`, `/data/partidos.json`, `/data/wp/indice.json`): 154, 108 y 78 el 04/12. No está claro si las pide el front de forma normal o un crawler. Revisar antes de cambiar nada.
