# SSRF - 3
*Portswigger*: Lab: SSRF with blacklist-based input filter

https://portswigger.net/web-security/ssrf/lab-ssrf-with-blacklist-filter

Guillermo Acquistapace, 10/12/2026

## Objetivo

Hay una vulnerabilidad de SSRF en la funcionalidad de chequeo de stock, pero ahora el input pasa por un filtro de blacklist que bloquea las formas más obvias de llegar al servidor local y a la ruta de administración. El objetivo es saltar ese filtro, acceder igual a la interfaz de administración y borrar el usuario `carlos`.

## Paso a paso
