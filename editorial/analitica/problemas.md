# Problemas abiertos · undraftedzone.com

Lo mantiene el agente de Analítica cada día (ver `PROMPT.md` y `CONTEXTO.md`, sección 3). Última actualización: 22/12/2026, con datos hasta el 21/12.

| Problema | Detectado | Último visto | Días abierto | Estado | Nota |
|---|---|---|---|---|---|
| 410 en la portada «/» (también a Googlebot) | 15/11 | 21/12 | 37 | abierto | 21/12 (día de Madrid, 1h): 27 respuestas 410 en el día (31 el 20/12, 21 el 19/12, 46 el 18/12, 49 el 17/12, 51 el 16/12, 49 el 15/12, 65 el 14/12, 77 el 13/12, 38 el 12/12, 54 el 11/12, 53 el 10/12, 63 el 09/12, 53 el 08/12, 54 el 07/12, 60 el 06/12). Sigue siendo prioridad. Pendiente de medir la proporción en la muestra de Googlebot. |
| Caché casi apagada | 14/11 | 21/12 | 38 | abierto | 21/12: 11,4 % en el día de Madrid (387 de 3.400), frente al 6,7 % del 20/12 y el 9,2 % del 19/12. No hay cambio de configuración a la vista. |
| xmlrpc.php accesible | 14/11 | 06/12 | 25 | abierto, sin dato del 07/12 ni del 08/12 | No lo he revisado en la muestra de esos días. Hay que bloquearlo del todo. |
| 404 en `/data/wp/posts/<equipo>.json` | 22/11 | 06/12 | 17 | abierto, sin confirmar | No aparecen en la muestra del 04, 05 y 06/12. No lo he revisado el 07 ni el 08/12. Vigilar un día más antes de cerrarlo. |
| 503 del origen | 04/12 | 21/12 | 18 | confirmado en 1h | Además, 9 el 21/12 (a las 20:00 Madrid). El 20/12 hubo 19 (17 a las 20:00 y 2 a las 01:00). El 19/12 hubo 0, y el 18/12 hubo 1 (a las 18:00 Madrid) y 2 respuestas 520 a las 02:00. Totales de 1h: 56 respuestas 503 el 04/12, 22 el 06/12, 2 el 07/12, 1 el 08/12, 22 el 09/12 (19 de ellas a las 17:00 de Madrid), 0 el 10/12, 2 el 11/12, 0 el 12/12, 0 el 13/12, 0 el 14/12, 1 el 15/12 (a las 03:00 Madrid), 0 el 16/12 y 1 el 17/12 (a las 08:00 Madrid, junto con 2 respuestas 520). La causa sigue sin confirmar: hay que revisar los logs del origen. |
| 504 del origen | 04/12 | 21/12 | 18 | no confirmado | El 21/12 los totales de 1h no registran ningún 504 (sí hay 2 respuestas 500 a las 21:00 Madrid). La muestra sí recoge 49 en la hora de las 22:00 del 08/12 (Madrid). No lo doy por confirmado. |
| 404 en un artículo (`/washington-wizards-un-proyecto-…/` y su JSON en `/data/wp/posts/`) | 16/12 | 17/12 | 2 | no confirmado | En la muestra del 16/12 aparecen 19 peticiones a la página y 13 al JSON. El 17/12 siguen en la muestra (21 y 9). Al pedir ambas URLs directamente (16/12), responden 404. No he comprobado si el artículo existe o cambió de slug. |
| 404 en imágenes de artículos (`/wp-content/uploads/…`) | 15/12 | 15/12 | 1 | no confirmado | En la muestra del 15/12 aparecen 404 en imágenes de artículos, algunas con una cadena de `srcset` codificada en la ruta (`%20300w,%20https://…`). Al pedir directamente `mayores-robos-draft-nba-jokic-ginobili-768x432.webp` y `file-000000007bbc81f4851cd532d8315e59-1024x576.png.webp` responden 200. El origen de los 404 no está confirmado. |
| Oleada de navegador (admin-ajax) a distintas horas (Madrid) | 04/12 | 14/12 | 11 | abierto, patrón cambiante | 14/12 a las 00:00 (Madrid): la muestra de esa hora es Opera en 776 de 1.015 peticiones, con `/wp-admin/admin-ajax.php` (162) y `/wp-json/wp/v2/tags` (84). 14/12 a las 15:00 (Madrid): 290 peticiones de admin-ajax en la muestra, pero el navegador dominante es Chrome (798 de 995). Las ráfagas de días anteriores se describen en las filas de esta tabla que no he rehecho hoy. Sin confirmar en logs. |
| Picos de peticiones de JSON del sitio (22:00 del 08/12 y 09:00 del 09/12, Madrid) | 08/12 | 09/12 | 2 | no confirmado | 08/12 22:00: 3.390 peticiones, 2.214 en caché, 180 páginas vistas y 13 visitantes únicos en una hora. 09/12 09:00: 1.153 peticiones, 720 en caché, 176 páginas vistas y 148 visitantes únicos. Los dos picos piden JSON del sitio (`/data/wp/categorias.json`, `/data/wp/indice.json`, `/data/partidos.json`), fuentes, `/js/api.js` y `sw.js`. Puede ser automatización o uso legítimo. No lo sé. |
| Sondeos de secretos y credenciales (`/s3-credentials.json`, `/key.pem`, `/db.sqlite`, `/.aws/config`, `/logs/error.log`, `/web.config`, `/terraform.tfstate`, entre otros) | 09/12 | 16/12 | 8 | abierto | 13/12: 2.721 respuestas 403 en el día de Madrid (de 5.053 peticiones). 14/12: 167. 15/12: 1.164. 16/12: 1.960 (de 4.226 peticiones), con picos de sondeos a las 11:00 Madrid (976 respuestas 4xx en esa hora) y a las 19:00 (611), estos últimos de rutas de WordPress. Sin confirmar el origen. Un 403 es la respuesta esperada, pero hay que comprobar qué regla los devuelve. |
| Sin TLS en la muestra (HTTP/1.1 sin cifrar) | 16/12 | 16/12 | 1 | sin confirmar | 1.279 peticiones de 8.028 de la muestra (15,9 %). El 15/12 fueron 82 (1,3 %). Sin verificar el origen de ese tráfico ni si tiene visitas de lectura. |
| Ráfagas de 429 | 07/12 | 11/12 | 5 | sin confirmar | 174 respuestas 429 el 11/12 (90 entre las 00:00 y las 02:00 de Madrid), frente a 696 el 10/12 (180 a las 19:00 y 167 a las 20:00), 742 el 09/12 (201 a las 08:00 y 133 a las 09:00) y 174 el 08/12. Causa no confirmada: puede ser límite de tasa en las horas de picos de JSON. |
| Sondeos de secretos del 10/12 a las 08:00 (Madrid) | 10/12 | 10/12 | 1 | sin confirmar el origen | 1.101 peticiones en esa hora, 862 respuestas 4xx. Rutas: `/config/secrets.yml`, `/terraform.tfstate`, `/.psql_history`, `/env.txt`, `/.nuget/nuget.config`. |

## Resueltos

| Problema | Detectado | Resuelto | Nota |
|---|---|---|---|
| Falta favicon.ico | 15/11 | 22/11 | Responde 200 en la muestra del 22 al 06/12. |
| 404 imagen Celtics | 17/11 | 23/11 | No aparece en la muestra del 22 ni del 23. Causa probable: la raya «–» del nombre de archivo. Revisar si reaparece. |

## Recurrentes

- 403 en un artículo legítimo sobre el draft.
- 429 en las fuentes y el logo de la propia web. El 11/12 hubo 174 respuestas 429 en 1h, 90 de ellas entre las 00:00 y las 02:00 (Madrid). El 10/12 hubo 696, el 09/12 742 y el 07/12 215. La causa no está confirmada.
- 503, 429 y 504 entre `/wp-json` y el Worker de respaldo.
- Los PNG se llevan buena parte del ancho de banda. El 10/12 se sirvieron 47,2 MB en el día de Madrid, frente a 72,3 MB el 09/12 y 169,9 MB el 08/12.
- Escáneres que buscan `.env`, `.php` sueltos, `/wp-admin/`, `xmlrpc.php`, configuraciones (`secrets.yaml`, `.azure/credentials`, `.codex/config.toml`, `config.php.txt`, `bitbucket-pipelines.yml`, `.config/gcloud/access_tokens.db`), copias de seguridad (`data.sql`, `dump.zip`, `backup-august.zip`, `backup.7z`) y documentación de API (`/redoc`, `/playground`). 07/12: oleada de 06:00 (Madrid) con 651 peticiones, 628 de ellas 4xx, y otra de 10:00 con 1.081 peticiones y 858 4xx. 08/12: escáneres mucho menores (367 4xx en todo el día, frente a 2.144 el 07/12). Pendiente de confirmar en los logs del origen antes de decidir un bloqueo.
- Peticiones a ficheros de datos del propio sitio (`/data/partidos.json`, `/data/wp/categorias.json`, `/data/wp/indice.json`, `/data/en-directo.json`): en el pico de las 22:00 (Madrid) del 08/12 hay cientos de peticiones de muestra a estos ficheros. No está claro si las pide el front de forma normal o un crawler. Revisar antes de cambiar nada.
- Sondeos sin TLS: el 11/12 hay 56 peticiones de muestra por HTTP/1.1 sin TLS (1,4 % de la muestra). Probablemente escáneres (no verificado). El 10/12 fueron 80 (0,8 %), el 09/12 308 (2,2 %) y el 08/12 131 (0,9 %).
- Ruta `/wp-admin/install.php` con 330 visitas de muestra en el mes (07/11–07/12). Probablemente es un escáner clasificado como lectura. Revisar la regla de clasificación de la consulta.
