# Problemas abiertos · undraftedzone.com

Lo mantiene el agente de Analítica cada día (ver `PROMPT.md` y `CONTEXTO.md`, sección 3). Última actualización: 03/12/2026, con datos hasta el 02/12.

| Problema | Detectado | Último visto | Días abierto | Estado | Nota |
|---|---|---|---|---|---|
| 410 en la portada «/» (también a Googlebot) | 15/11 | 02/12 | 17 | abierto | 02/12 (día de Madrid): 156 respuestas 410 en el día (188 el 01/12, 30 el 30/11). Googlebot recibe 410 en 156 de 707 peticiones de la muestra (22 %). Sigue siendo prioridad: la cifra no ha vuelto al 6 % del 30/11. |
| Caché casi apagada | 14/11 | 02/12 | 18 | abierto | 02/12: 13,2 % en el día UTC y 12,9 % en el de Madrid. Mejor que el 01/12 (9,3 %), pero sin cambio de configuración a la vista. |
| xmlrpc.php accesible | 14/11 | 02/12 | 18 | abierto | 02/12: sin datos de rutas fiables (la muestra por ruta es escasa). Último dato sólido, 01/12: 30 respuestas 403 y 2 respuestas 200. Hay que bloquearlo del todo. |
| 404 en `/data/wp/posts/<equipo>.json` | 22/11 | 02/12 | 10 | abierto, sin confirmar | Sin datos de rutas fiables el 02/12. El 01/12 no aparecieron 404 de JSON de equipos en la muestra. Vigilar un día más antes de cerrarlo. |

## Resueltos

| Problema | Detectado | Resuelto | Nota |
|---|---|---|---|
| Falta favicon.ico | 15/11 | 22/11 | Responde 200 en la muestra del 22 al 01/12. |
| 404 imagen Celtics | 17/11 | 23/11 | No aparece en la muestra del 22 ni del 23. Causa probable: la raya «–» del nombre de archivo. Revisar si reaparece. |

## Recurrentes

- 403 en un artículo legítimo sobre el draft.
- 429 en las fuentes y el logo de la propia web.
- 503, 429 y 504 entre `/wp-json` y el Worker de respaldo.
- Los PNG se llevan buena parte del ancho de banda.
- Escáneres que buscan `.env`, `.php` sueltos, `/wp-admin/`, `xmlrpc.php`, configuraciones (`config.sh`, `.yml`, `.claude/settings.json`), copias de seguridad (`.zip`, `.sql`, `.bak`) y rutas de depuración. 30/11: oleadas de 08:00 (1.089 peticiones, 509 4xx) y 13:00 (666, 482 4xx), con origen mayoritario en Bélgica. 01/12: oleadas de 12:00 (651, 607 4xx), 17:00 (650, 595 4xx) y 22:00 (643, sobre todo 200 con 4xx), con origen mayoritario en EE. UU. y Bélgica. 02/12: 1.695 peticiones, sin oleada de volumen. ChromeHeadless queda en 0,2 % de la muestra. Pendiente de confirmar en los logs del origen antes de decidir un bloqueo.
- Peticiones a ficheros de datos del propio sitio (`/data/wp/categorias.json`, `/data/partidos.json`, `/data/wp/indice.json`): 306, 183 y 127 el 01/12. No está claro si las pide el front de forma normal o un crawler. Revisar antes de cambiar nada.
