# Problemas abiertos · undraftedzone.com

Lo mantiene el agente de Analítica cada día (ver `PROMPT.md` y `CONTEXTO.md`, sección 3). Última actualización: 01/12/2026, con datos hasta el 30/11.

| Problema | Detectado | Último visto | Días abierto | Estado | Nota |
|---|---|---|---|---|---|
| 410 en la portada «/» (también a Googlebot) | 15/11 | 30/11 | 15 | abierto | 30/11 (día de Madrid): 30 respuestas 410 en el día (17 el 29/11, 310 el 28/11). En la muestra de «/», 26 de 367 (7 %). Googlebot recibe 410 en 28 de 483 peticiones de la muestra (6 %). Sigue sin resolverse; la cifra oscila según el tráfico. |
| Caché casi apagada | 14/11 | 30/11 | 16 | abierto | 30/11: 7,3 % en el día de Madrid y 6,1 % en el día UTC. Sin oleadas, la caché sigue en niveles bajos. Sin cambio de fondo. |
| xmlrpc.php accesible | 14/11 | 30/11 | 16 | abierto | 30/11: en la muestra, 39 respuestas 403 y 2 respuestas 200. El sondeo de xmlrpc se mantiene. Hay que bloquearlo del todo. |
| 404 en `/data/wp/posts/<equipo>.json` | 22/11 | 30/11 | 8 | abierto, mezclado con sondeos | 30/11: 404 en JSON de equipos (Celtics, Hawks…) y en nombres de sondeo (`backend.json`, `docs.json`…). Hay que separar los equipos reales de los sondeos antes de tocar nada. |

## Resueltos

| Problema | Detectado | Resuelto | Nota |
|---|---|---|---|
| Falta favicon.ico | 15/11 | 22/11 | Responde 200 en la muestra del 22 al 30. |
| 404 imagen Celtics | 17/11 | 23/11 | No aparece en la muestra del 22 ni del 23. Causa probable: la raya «–» del nombre de archivo. Revisar si reaparece. |

## Recurrentes

- 403 en un artículo legítimo sobre el draft.
- 429 en las fuentes y el logo de la propia web.
- 503, 429 y 504 entre `/wp-json` y el Worker de respaldo.
- Los PNG se llevan buena parte del ancho de banda.
- Escáneres que buscan `.env`, `.php` sueltos, `/wp-admin/`, `xmlrpc.php`, configuraciones (`config.sh`, `.yml`, `.claude/settings.json`) y copias de seguridad (`.zip`, `.sql`, `.bak`). 23/11: 1.236 de las 1.320 respuestas de las 17:00 (Madrid) fueron 4xx. 24/11 a 26/11: oleadas a las 09:00, 11:00, 23:00 (Madrid). 27/11: 15.071 peticiones, pico de 5.422 a las 21:00 con ChromeHeadless dominante. 28/11: oleada de ChromeHeadless a las 00:00–03:00 (Madrid). 29/11: pico de 577 a las 14:00, casi todas 4xx. 30/11: oleadas de 08:00 (1.089 peticiones, 509 4xx) y 13:00 (666, 482 4xx), con origen mayoritario en Bélgica. ChromeHeadless queda en 0,2 % de la muestra. Pendiente de confirmar en los logs del origen antes de decidir un bloqueo.
