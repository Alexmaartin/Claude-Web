# Problemas abiertos · undraftedzone.com

Lo mantiene el agente de Analítica cada día (ver `PROMPT.md` y `CONTEXTO.md`, sección 3). Última actualización: 06/12/2026, con datos hasta el 05/12.

| Problema | Detectado | Último visto | Días abierto | Estado | Nota |
|---|---|---|---|---|---|
| 410 en la portada «/» (también a Googlebot) | 15/11 | 05/12 | 20 | abierto | 05/12 (día de Madrid): 38 respuestas 410 en el día (1h). En la muestra de «/», 38 de 331 (11 %). Googlebot recibe 410 en 38 de 171 peticiones de la muestra (22 %). Sigue siendo prioridad. |
| Caché casi apagada | 14/11 | 05/12 | 21 | abierto | 05/12: 14,1 % en el día de Madrid y 13,6 % en el día UTC. Mejor que el 04/12 (8,6 %), pero sin cambio de configuración a la vista. |
| xmlrpc.php accesible | 14/11 | 05/12 | 21 | abierto | 05/12: en la muestra, 10 respuestas 403 y 2 respuestas 200. Hay que bloquearlo del todo. |
| 404 en `/data/wp/posts/<equipo>.json` | 22/11 | 03/12 | 13 | abierto, sin confirmar | El 04/12 y el 05/12 no aparecen 404 de JSON de equipos en la muestra. Vigilar un día más antes de cerrarlo. |
| 503 del origen durante oleadas de sondeo | 04/12 | 04/12 | 2 | abierto, confirmado en 1h | Con datos de 1h, el 04/12 hubo 56 respuestas 503 y 2 de 530. El 05/12 solo hay 1 respuesta 5xx en el día. Las oleadas de sondeo de madrugada coinciden con los 503 del 04/12, pero no está confirmado que el origen sea la causa: hay que revisar los logs. |
| 504 del origen | 04/12 | 04/12 | 2 | no confirmado | Las cifras de 504 (58 a las 00:00 y 83 a las 02:00 del 04/12) salen de la consulta muestreada y no aparecen en los totales de 1h, que solo registran 503 y 530. Por eso no lo doy por confirmado. Queda pendiente revisar los logs del origen. |

## Resueltos

| Problema | Detectado | Resuelto | Nota |
|---|---|---|---|
| Falta favicon.ico | 15/11 | 22/11 | Responde 200 en la muestra del 22 al 05/12. |
| 404 imagen Celtics | 17/11 | 23/11 | No aparece en la muestra del 22 ni del 23. Causa probable: la raya «–» del nombre de archivo. Revisar si reaparece. |

## Recurrentes

- 403 en un artículo legítimo sobre el draft.
- 429 en las fuentes y el logo de la propia web.
- 503, 429 y 504 entre `/wp-json` y el Worker de respaldo.
- Los PNG se llevan buena parte del ancho de banda.
- Escáneres que buscan `.env`, `.php` sueltos (incluidos `pwnd/admin-footer.php` y `uploads/anas.php`), `/wp-admin/`, `xmlrpc.php`, configuraciones (`secrets.yaml`, `.azure/credentials`), documentación de API (`/redoc`, `/playground`) y copias de seguridad. 04/12: 3.397 peticiones, con oleadas de madrugada de sondeo y 403. 05/12: 3.862 peticiones, con un pico de 1.367 peticiones a las 22:00 (Madrid), casi todas 200, y una franja de 05:00 a 06:00 con 422 y 262 peticiones y 4xx altos. ChromeHeadless queda en 4,5 % de la muestra, concentrado entre las 20:00 y las 21:00. Pendiente de confirmar en los logs del origen antes de decidir un bloqueo.
- Peticiones a ficheros de datos del propio sitio (`/data/partidos.json`, `/data/wp/categorias.json`, `/data/wp/indice.json`): 506, 468 y 372 el 05/12. No está claro si las pide el front de forma normal o un crawler. Revisar antes de cambiar nada.
