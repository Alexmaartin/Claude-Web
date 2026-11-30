# Problemas abiertos · undraftedzone.com

Lo mantiene el agente de Analítica cada día (ver `PROMPT.md` y `CONTEXTO.md`, sección 3). Última actualización: 30/11/2026, con datos hasta el 29/11.

| Problema | Detectado | Último visto | Días abierto | Estado | Nota |
|---|---|---|---|---|---|
| 410 en la portada «/» (también a Googlebot) | 15/11 | 29/11 | 14 | abierto, baja en volumen | 29/11 (día de Madrid): 17 respuestas 410 en el día (310 el 28/11). En la muestra de «/», 15 de 292 (5 %). Googlebot recibe 410 en 17 de 248 peticiones de la muestra (7 %). Sigue sin resolverse; hay que confirmar si la caída es de fondo o solo de tráfico. |
| Caché casi apagada | 14/11 | 29/11 | 15 | abierto | 29/11: 10,3 % en el día de Madrid y 12,5 % en el día UTC. Sin la oleada de ChromeHeadless, la caché sigue en niveles bajos. Sin cambio de fondo. |
| xmlrpc.php accesible | 14/11 | 29/11 | 15 | abierto | 29/11: en la muestra, 39 respuestas 403 y 2 respuestas 200. El sondeo de xmlrpc sube. Hay que bloquearlo del todo. |
| 404 en `/data/wp/posts/<equipo>.json` | 22/11 | 29/11 | 7 | abierto, mezclado con sondeos | 29/11: 404 en varios JSON de equipos (Spurs, Raptors, Pacers, Hawks, Hornets, Lakers, Jazz, Kings, Rockets, Cavaliers, Trail Blazers y Wizards), pero también en nombres de sondeo (`test.json`, `env.json`, `backend.json`…). Hay que separar los equipos reales de los sondeos antes de tocar nada. |

## Resueltos

| Problema | Detectado | Resuelto | Nota |
|---|---|---|---|
| Falta favicon.ico | 15/11 | 22/11 | Responde 200 en la muestra del 22 al 29. |
| 404 imagen Celtics | 17/11 | 23/11 | No aparece en la muestra del 22 ni del 23. Causa probable: la raya «–» del nombre de archivo. Revisar si reaparece. |

## Recurrentes

- 403 en un artículo legítimo sobre el draft.
- 429 en las fuentes y el logo de la propia web.
- 503, 429 y 504 entre `/wp-json` y el Worker de respaldo.
- Los PNG se llevan buena parte del ancho de banda.
- Escáneres que buscan `.env`, `.php` sueltos, `/wp-admin/`, `xmlrpc.php` y copias de seguridad (`.zip`, `.sql`, `.bak`). 23/11: 1.236 de las 1.320 respuestas de las 17:00 (Madrid) fueron 4xx. 24/11: oleadas a las 09:00 y las 11:00 (Madrid). 25/11: oleadas a las 02:00 y las 11:00 (Madrid). 26/11: pico de 2.681 peticiones a las 23:00 (Madrid). 27/11: 15.071 peticiones, pico de 5.422 a las 21:00 con ChromeHeadless dominante. 28/11: 9.422 peticiones, con la oleada de ChromeHeadless desplazada a la madrugada (00:00 a 03:00, Madrid). 29/11: 1.377 peticiones, con pico de 577 a las 14:00, casi todas 4xx. ChromeHeadless queda en 0,2 % de la muestra. Pendiente de confirmar en los logs del origen antes de decidir un bloqueo.
