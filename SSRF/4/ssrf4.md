# SSRF - 4
*Portswigger*: Lab: SSRF with filter bypass via open redirection vulnerability

https://portswigger.net/web-security/ssrf/lab-ssrf-filter-bypass-via-open-redirection

Guillermo Acquistapace, 10/12/2026

## Objetivo

Hay una vulnerabilidad de SSRF en la funcionalidad de chequeo de stock, pero el chequeo está restringido a la aplicación local, así que ya no se puede apuntar directo a una dirección interna. El objetivo es encontrar primero una redirección abierta en la aplicación, usarla para saltar esa restricción y llegar a la interfaz de administración en `192.168.0.12:8080/admin` para borrar el usuario `carlos`.

## Paso a paso
