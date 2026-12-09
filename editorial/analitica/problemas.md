# Problemas abiertos · undraftedzone.com

Lo mantiene el agente de Analítica cada día (ver `PROMPT.md` y `CONTEXTO.md`, sección 3). Última actualización: 09/12/2026, con datos hasta el 08/12.

| Problema | Detectado | Último visto | Días abierto | Estado | Nota |
|---|---|---|---|---|---|
| 410 en la portada «/» (también a Googlebot) | 15/11 | 08/12 | 24 | abierto | 08/12 (día de Madrid, 1h): 53 respuestas 410 en el día (54 el 07/12, 60 el 06/12). Sigue siendo prioridad. Pendiente de medir la proporción en la muestra de Googlebot. |
| Caché casi apagada | 14/11 | 08/12 | 25 | abierto, sube | 08/12: 51,0 % en el día de Madrid (3.184 de 6.247), frente al 17,2 % del 07/12 y el 5,8 % del 06/12. El 70 % de la caché del día (2.214 peticiones) está en el pico de las 22:00 (Madrid). Fuera de ese pico, la caché sigue casi a cero. No hay cambio de configuración a la vista. |
| xmlrpc.php accesible | 14/11 | 06/12 | 25 | abierto, sin dato del 07/12 ni del 08/12 | No lo he revisado en la muestra de esos días. Hay que bloquearlo del todo. |
| 404 en `/data/wp/posts/<equipo>.json` | 22/11 | 06/12 | 17 | abierto, sin confirmar | No aparecen en la muestra del 04, 05 y 06/12. No lo he revisado el 07 ni el 08/12. Vigilar un día más antes de cerrarlo. |
| 503 del origen | 04/12 | 08/12 | 5 | confirmado en 1h | Totales de 1h: 56 respuestas 503 el 04/12, 22 el 06/12, 2 el 07/12 y 1 el 08/12. La causa sigue sin confirmar: hay que revisar los logs del origen. |
| 504 del origen | 04/12 | 08/12 | 5 | no confirmado | El 08/12 los totales de 1h no registran ningún 504. La muestra sí recoge 49 en la hora de las 22:00 (Madrid). No lo doy por confirmado. |
| Oleada de navegador (admin-ajax) a las 14:00–15:00 y 21:00 (Madrid) | 04/12 | 08/12 | 5 | abierto, patrón cambiante | 04/12 y 06/12: ráfagas de Opera a las 14:00–15:00 (Madrid) sobre `/wp-admin/admin-ajax.php`. 07/12: 776 peticiones de admin-ajax en la franja de las 15:00 (Madrid), navegador dominante no Opera. 08/12: 280 peticiones de admin-ajax en la muestra de las 21:00 (Madrid), con Chrome como navegador principal. No he verificado el navegador de cada ráfaga. Sin confirmar en logs. |
| Pico de las 22:00 (Madrid) del 08/12 | 08/12 | 08/12 | 1 | no confirmado | 3.390 peticiones, 2.214 en caché, 180 páginas vistas y 13 visitantes únicos en una hora. Es el pico horario más alto de la semana. En la muestra de esa hora, ChromeHeadless y Unknown suman el 59 % y piden JSON del sitio (`/data/wp/categorias.json`, `/data/wp/indice.json`, `/data/en-directo.json`, `/data/partidos.json`), `/__en-directo/v1`, fuentes y `sw.js`. Puede ser automatización o uso legítimo. No lo sé. |

## Resueltos

| Problema | Detectado | Resuelto | Nota |
|---|---|---|---|
| Falta favicon.ico | 15/11 | 22/11 | Responde 200 en la muestra del 22 al 06/12. |
| 404 imagen Celtics | 17/11 | 23/11 | No aparece en la muestra del 22 ni del 23. Causa probable: la raya «–» del nombre de archivo. Revisar si reaparece. |

## Recurrentes

- 403 en un artículo legítimo sobre el draft.
- 429 en las fuentes y el logo de la propia web. El 08/12 hubo 174 respuestas 429 en 1h: 74 a las 00:00 (Madrid), 48 a las 13:00 y 45 a las 23:00. El 07/12 hubo 215. La causa no está confirmada.
- 503, 429 y 504 entre `/wp-json` y el Worker de respaldo.
- Los PNG se llevan buena parte del ancho de banda. El 08/12 se sirvieron 169,9 MB en el día de Madrid, frente a 135,9 MB el 07/12 y 67,1 MB el 06/12.
- Escáneres que buscan `.env`, `.php` sueltos, `/wp-admin/`, `xmlrpc.php`, configuraciones (`secrets.yaml`, `.azure/credentials`, `.codex/config.toml`, `config.php.txt`, `bitbucket-pipelines.yml`, `.config/gcloud/access_tokens.db`), copias de seguridad (`data.sql`, `dump.zip`, `backup-august.zip`, `backup.7z`) y documentación de API (`/redoc`, `/playground`). 07/12: oleada de 06:00 (Madrid) con 651 peticiones, 628 de ellas 4xx, y otra de 10:00 con 1.081 peticiones y 858 4xx. 08/12: escáneres mucho menores (367 4xx en todo el día, frente a 2.144 el 07/12). Pendiente de confirmar en los logs del origen antes de decidir un bloqueo.
- Peticiones a ficheros de datos del propio sitio (`/data/partidos.json`, `/data/wp/categorias.json`, `/data/wp/indice.json`, `/data/en-directo.json`): en el pico de las 22:00 (Madrid) del 08/12 hay cientos de peticiones de muestra a estos ficheros. No está claro si las pide el front de forma normal o un crawler. Revisar antes de cambiar nada.
- Sondeos sin TLS: el 08/12 hay 131 peticiones de muestra por HTTP/1.1 sin TLS (0,9 % de la muestra), con 0 visitas. Probablemente escáneres (no verificado). El 07/12 fueron 1.402 y el 05/12 el porcentaje fue del 29,5 %, valor atípico de un día.
- Ruta `/wp-admin/install.php` con 330 visitas de muestra en el mes (07/11–07/12). Probablemente es un escáner clasificado como lectura. Revisar la regla de clasificación de la consulta.
