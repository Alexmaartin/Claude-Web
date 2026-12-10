# Problemas abiertos · undraftedzone.com

Lo mantiene el agente de Analítica cada día (ver `PROMPT.md` y `CONTEXTO.md`, sección 3). Última actualización: 10/12/2026, con datos hasta el 09/12.

| Problema | Detectado | Último visto | Días abierto | Estado | Nota |
|---|---|---|---|---|---|
| 410 en la portada «/» (también a Googlebot) | 15/11 | 09/12 | 25 | abierto | 09/12 (día de Madrid, 1h): 63 respuestas 410 en el día (53 el 08/12, 54 el 07/12, 60 el 06/12). Sigue siendo prioridad. Pendiente de medir la proporción en la muestra de Googlebot. |
| Caché casi apagada | 14/11 | 09/12 | 26 | abierto | 09/12: 28,8 % en el día de Madrid (1.584 de 5.491), frente al 51,0 % del 08/12 y el 17,2 % del 07/12. El 45 % de la caché del día (720 peticiones) está en el pico de las 09:00 (Madrid). El 08/12 el 70 % estaba en el pico de las 22:00. Fuera de los picos, la caché sigue casi a cero. No hay cambio de configuración a la vista. |
| xmlrpc.php accesible | 14/11 | 06/12 | 25 | abierto, sin dato del 07/12 ni del 08/12 | No lo he revisado en la muestra de esos días. Hay que bloquearlo del todo. |
| 404 en `/data/wp/posts/<equipo>.json` | 22/11 | 06/12 | 17 | abierto, sin confirmar | No aparecen en la muestra del 04, 05 y 06/12. No lo he revisado el 07 ni el 08/12. Vigilar un día más antes de cerrarlo. |
| 503 del origen | 04/12 | 09/12 | 6 | confirmado en 1h | Totales de 1h: 56 respuestas 503 el 04/12, 22 el 06/12, 2 el 07/12, 1 el 08/12 y 22 el 09/12 (19 de ellas a las 17:00 de Madrid, con 306 respuestas 4xx en esa misma hora). La causa sigue sin confirmar: hay que revisar los logs del origen. |
| 504 del origen | 04/12 | 09/12 | 6 | no confirmado | El 09/12 los totales de 1h no registran ningún 504. La muestra sí recoge 49 en la hora de las 22:00 del 08/12 (Madrid). No lo doy por confirmado. |
| Oleada de navegador (admin-ajax) a las 14:00–15:00 y 21:00 (Madrid) | 04/12 | 08/12 | 5 | abierto, patrón cambiante | 04/12 y 06/12: ráfagas de Opera a las 14:00–15:00 (Madrid) sobre `/wp-admin/admin-ajax.php`. 07/12: 776 peticiones de admin-ajax en la franja de las 15:00 (Madrid), navegador dominante no Opera. 08/12: 280 peticiones de admin-ajax en la muestra de las 21:00 (Madrid), con Chrome como navegador principal. No he verificado el navegador de cada ráfaga. Sin confirmar en logs. |
| Picos de peticiones de JSON del sitio (22:00 del 08/12 y 09:00 del 09/12, Madrid) | 08/12 | 09/12 | 2 | no confirmado | 08/12 22:00: 3.390 peticiones, 2.214 en caché, 180 páginas vistas y 13 visitantes únicos en una hora. 09/12 09:00: 1.153 peticiones, 720 en caché, 176 páginas vistas y 148 visitantes únicos. Los dos picos piden JSON del sitio (`/data/wp/categorias.json`, `/data/wp/indice.json`, `/data/partidos.json`), fuentes, `/js/api.js` y `sw.js`. Puede ser automatización o uso legítimo. No lo sé. |
| Sondeos de secretos y credenciales (`/s3-credentials.json`, `/key.pem`, `/.composer-auth.json`, `/docker-compose.prod.yml`) | 09/12 | 09/12 | 1 | abierto | 09/12 a las 19:00 (Madrid): 590 respuestas 4xx en esa hora, la mayoría 403. Sin confirmar el origen. Un 403 es la respuesta esperada, pero conviene vigilar si se repite. |
| Ráfagas de 429 | 07/12 | 09/12 | 3 | sin confirmar | 742 respuestas 429 el 09/12 (201 a las 08:00 y 133 a las 09:00 de Madrid), frente a 174 el 08/12 y 215 el 07/12. Causa no confirmada: puede ser límite de tasa en las horas de picos de JSON. |

## Resueltos

| Problema | Detectado | Resuelto | Nota |
|---|---|---|---|
| Falta favicon.ico | 15/11 | 22/11 | Responde 200 en la muestra del 22 al 06/12. |
| 404 imagen Celtics | 17/11 | 23/11 | No aparece en la muestra del 22 ni del 23. Causa probable: la raya «–» del nombre de archivo. Revisar si reaparece. |

## Recurrentes

- 403 en un artículo legítimo sobre el draft.
- 429 en las fuentes y el logo de la propia web. El 09/12 hubo 742 respuestas 429 en 1h, sobre todo a las 08:00 y 09:00 (Madrid). El 08/12 hubo 174 y el 07/12 215. La causa no está confirmada.
- 503, 429 y 504 entre `/wp-json` y el Worker de respaldo.
- Los PNG se llevan buena parte del ancho de banda. El 09/12 se sirvieron 72,3 MB en el día de Madrid, frente a 169,9 MB el 08/12 y 135,9 MB el 07/12.
- Escáneres que buscan `.env`, `.php` sueltos, `/wp-admin/`, `xmlrpc.php`, configuraciones (`secrets.yaml`, `.azure/credentials`, `.codex/config.toml`, `config.php.txt`, `bitbucket-pipelines.yml`, `.config/gcloud/access_tokens.db`), copias de seguridad (`data.sql`, `dump.zip`, `backup-august.zip`, `backup.7z`) y documentación de API (`/redoc`, `/playground`). 07/12: oleada de 06:00 (Madrid) con 651 peticiones, 628 de ellas 4xx, y otra de 10:00 con 1.081 peticiones y 858 4xx. 08/12: escáneres mucho menores (367 4xx en todo el día, frente a 2.144 el 07/12). Pendiente de confirmar en los logs del origen antes de decidir un bloqueo.
- Peticiones a ficheros de datos del propio sitio (`/data/partidos.json`, `/data/wp/categorias.json`, `/data/wp/indice.json`, `/data/en-directo.json`): en el pico de las 22:00 (Madrid) del 08/12 hay cientos de peticiones de muestra a estos ficheros. No está claro si las pide el front de forma normal o un crawler. Revisar antes de cambiar nada.
- Sondeos sin TLS: el 09/12 hay 308 peticiones de muestra por HTTP/1.1 sin TLS (2,2 % de la muestra). Probablemente escáneres (no verificado). El 08/12 fueron 131 (0,9 %), el 07/12 1.402 y el 05/12 el porcentaje fue del 29,5 %, valor atípico de un día.
- Ruta `/wp-admin/install.php` con 330 visitas de muestra en el mes (07/11–07/12). Probablemente es un escáner clasificado como lectura. Revisar la regla de clasificación de la consulta.
