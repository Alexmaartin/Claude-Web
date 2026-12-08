# Problemas abiertos · undraftedzone.com

Lo mantiene el agente de Analítica cada día (ver `PROMPT.md` y `CONTEXTO.md`, sección 3). Última actualización: 08/12/2026, con datos hasta el 07/12.

| Problema | Detectado | Último visto | Días abierto | Estado | Nota |
|---|---|---|---|---|---|
| 410 en la portada «/» (también a Googlebot) | 15/11 | 07/12 | 23 | abierto | 07/12 (día de Madrid, 1h): 54 respuestas 410 en el día (60 el 06/12). Sigue siendo prioridad. Pendiente de medir la proporción en la muestra de Googlebot del 07/12. |
| Caché casi apagada | 14/11 | 07/12 | 24 | abierto, sube | 07/12: 17,2 % en el día de Madrid (978 de 5.694) y 23,0 % en el día UTC, frente al 5,8 % del 06/12. El 81 % de las peticiones en caché del día (792 de 978) están en el pico de las 23:00 (Madrid), con un 53 % de caché en esa hora. El resto del día la caché está casi a cero. No hay cambio de configuración a la vista. |
| xmlrpc.php accesible | 14/11 | 06/12 | 24 | abierto, sin dato del 07/12 | El 07/12 no lo he revisado en la muestra. Hay que bloquearlo del todo. |
| 404 en `/data/wp/posts/<equipo>.json` | 22/11 | 06/12 | 16 | abierto, sin confirmar | No aparecen en la muestra del 04, 05 y 06/12. El 07/12 no lo he revisado. Vigilar un día más antes de cerrarlo. |
| 503 del origen | 04/12 | 07/12 | 5 | confirmado en 1h | Totales de 1h: 56 respuestas 503 el 04/12, 22 el 06/12 y 2 el 07/12. El 07/12 hubo además 1 500, 1 525 y 2 530. La causa sigue sin confirmar: hay que revisar los logs del origen. |
| 504 del origen | 04/12 | 07/12 | 5 | no confirmado | El 07/12 los totales de 1h no registran ningún 504. La consulta muestreada sí recoge alguno (2 en una ruta de imagen). No lo doy por confirmado. |
| Oleada de navegador Opera (14:00 UTC, 15:00 Madrid) | 04/12 | 07/12 | 4 | abierto, patrón distinto | 07/12: la franja de las 14:00 UTC tiene 776 peticiones de `/wp-admin/admin-ajax.php` en la muestra. El navegador dominante del día no es Opera (3 visitas de muestra). No he verificado el navegador de esa ráfaga. Sin confirmar en logs. |
| Pico de 23:00 (Madrid) del 07/12 | 07/12 | 07/12 | 1 | no confirmado | 1.490 peticiones, 334 páginas vistas y 274 visitantes únicos en una hora (la mayor de la semana). Mezcla páginas con JSON del sitio (`/data/wp/categorias.json`, `/data/partidos.json`, `/data/wp/indice.json`), fuentes y `sw.js`. Navegadores: Chrome, Unknown, ChromeHeadless y curl. En la muestra del día, 617 de 1.165 visitas son de España. Puede ser automatización o uso legítimo; no lo sé. |

## Resueltos

| Problema | Detectado | Resuelto | Nota |
|---|---|---|---|
| Falta favicon.ico | 15/11 | 22/11 | Responde 200 en la muestra del 22 al 06/12. |
| 404 imagen Celtics | 17/11 | 23/11 | No aparece en la muestra del 22 ni del 23. Causa probable: la raya «–» del nombre de archivo. Revisar si reaparece. |

## Recurrentes

- 403 en un artículo legítimo sobre el draft.
- 429 en las fuentes y el logo de la propia web. El 07/12 hubo 215 respuestas 429 en 1h: 107 a las 00:00 (Madrid), 58 a las 23:00 y 41 a las 13:00. La causa no está confirmada.
- 503, 429 y 504 entre `/wp-json` y el Worker de respaldo.
- Los PNG se llevan buena parte del ancho de banda. El 07/12 se sirvieron 135,9 MB en el día de Madrid, frente a 67,1 MB el 06/12.
- Escáneres que buscan `.env`, `.php` sueltos, `/wp-admin/`, `xmlrpc.php`, configuraciones (`secrets.yaml`, `.azure/credentials`, `.codex/config.toml`, `config.php.txt`, `bitbucket-pipelines.yml`, `.config/gcloud/access_tokens.db`), copias de seguridad (`data.sql`, `dump.zip`, `backup-august.zip`, `backup.7z`) y documentación de API (`/redoc`, `/playground`). 07/12: oleada de 06:00 (Madrid) con 651 peticiones, 628 de ellas 4xx, y otra de 10:00 con 1.081 peticiones y 858 4xx. Los 403 suman 1.729 en el día (30 % de las peticiones). Pendiente de confirmar en los logs del origen antes de decidir un bloqueo.
- Peticiones a ficheros de datos del propio sitio (`/data/partidos.json`, `/data/wp/categorias.json`, `/data/wp/indice.json`): unas 336 peticiones de muestra en el pico de las 23:00 (Madrid) del 07/12. No está claro si las pide el front de forma normal o un crawler. Revisar antes de cambiar nada.
- Sondeos sin TLS: el 07/12 hay 1.402 peticiones de muestra por HTTP/1.1 sin TLS (10,9 % de la muestra), con 0 visitas. Probablemente escáneres (no verificado). El 05/12 el porcentaje fue del 29,5 %, valor atípico de un día.
- Ruta `/wp-admin/install.php` con 330 visitas de muestra en el mes (07/11–07/12). Probablemente es un escáner clasificado como lectura. Revisar la regla de clasificación de la consulta.
