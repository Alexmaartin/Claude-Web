# Problemas abiertos · undraftedzone.com

Lo mantiene el agente de Analítica cada día (ver `PROMPT.md` y `CONTEXTO.md`, sección 3). Última actualización: 07/12/2026, con datos hasta el 06/12.

| Problema | Detectado | Último visto | Días abierto | Estado | Nota |
|---|---|---|---|---|---|
| 410 en la portada «/» (también a Googlebot) | 15/11 | 06/12 | 21 | abierto | 06/12 (día de Madrid, 1h): 60 respuestas 410 en el día. En la muestra de «/», 60 de 486 (12 %). Googlebot recibe 410 en 21 de 191 peticiones de la muestra (11 %). Sigue siendo prioridad. |
| Caché casi apagada | 14/11 | 06/12 | 22 | abierto | 06/12: 5,8 % en el día de Madrid y 5,9 % en el día UTC. Por debajo del 14,1 % del 05/12. Sin cambio de configuración a la vista. |
| xmlrpc.php accesible | 14/11 | 06/12 | 22 | abierto | 06/12: en la muestra, 18 respuestas 403 y 2 respuestas 200. Hay que bloquearlo del todo. |
| 404 en `/data/wp/posts/<equipo>.json` | 22/11 | 06/12 | 14 | abierto, sin confirmar | No aparecen 404 de JSON de equipos en la muestra del 04, 05 y 06/12. Aparecen sondeos de ficheros con `_netrc.json` (27 peticiones, 06/12, 20:00). Vigilar un día más antes de cerrarlo. |
| 503 del origen | 04/12 | 06/12 | 3 | confirmado en 1h | Totales de 1h: 56 respuestas 503 el 04/12 y 22 el 06/12 (21 de ellas a las 15:00, Madrid). El 05/12 hubo 1 respuesta 5xx. Coincide con una franja de navegador Opera a las 14:00 y 15:00 (06/12), pero no está confirmado que una cosa cause la otra: hay que revisar los logs del origen. |
| 504 del origen | 04/12 | 06/12 | 3 | no confirmado | Solo aparecen en la consulta muestreada (p. ej. 105 a las 23:00 del 06/12, 58 a las 00:00 y 83 a las 02:00 del 04/12). Los totales de 1h no registran ningún 504 en esas fechas. No lo doy por confirmado. |
| Oleada de navegador Opera (14:00–15:00) | 04/12 | 06/12 | 4 | abierto, nuevo patrón | 04/12 y 06/12: ráfagas de 200 con navegador Opera a las 14:00 y 15:00 (Madrid) sobre `/wp-admin/admin-ajax.php`, `/wp-json/wp/v2/posts` y autosaves. En la muestra del 06/12, Opera es el 31 % del tráfico. Parece un raspado; sin confirmar en logs. |

## Resueltos

| Problema | Detectado | Resuelto | Nota |
|---|---|---|---|
| Falta favicon.ico | 15/11 | 22/11 | Responde 200 en la muestra del 22 al 06/12. |
| 404 imagen Celtics | 17/11 | 23/11 | No aparece en la muestra del 22 ni del 23. Causa probable: la raya «–» del nombre de archivo. Revisar si reaparece. |

## Recurrentes

- 403 en un artículo legítimo sobre el draft.
- 429 en las fuentes y el logo de la propia web.
- 503, 429 y 504 entre `/wp-json` y el Worker de respaldo.
- Los PNG se llevan buena parte del ancho de banda.
- Escáneres que buscan `.env`, `.php` sueltos, `/wp-admin/`, `xmlrpc.php`, configuraciones (`secrets.yaml`, `.azure/credentials`, `.codex/config.toml`, `config.php.txt`), copias de seguridad (`data.sql`, `dump.zip`), documentación de API (`/redoc`, `/playground`). 06/12: oleada de 20:00 (Madrid) con 1.055 peticiones, 842 de ellas 4xx (sobre todo 403 en la muestra). 04/12 y 05/12: oleadas de madrugada y pico de 1.367 peticiones a las 22:00 (05/12). Pendiente de confirmar en los logs del origen antes de decidir un bloqueo.
- Peticiones a ficheros de datos del propio sitio (`/data/partidos.json`, `/data/wp/categorias.json`, `/data/wp/indice.json`): 138, 234 y sin dato fiable el 06/12. No está claro si las pide el front de forma normal o un crawler. Revisar antes de cambiar nada.
