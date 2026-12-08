# SQL Injection - 5
*Portswigger*: Lab: SQL injection UNION attack, finding a column containing text

https://portswigger.net/web-security/sql-injection/union-attacks/lab-find-column-containing-text

Guillermo Acquistapace, 08/12/2026

## Objetivo

Hay una vulnerabilidad de SQL Injection en el filtro de productos. El laboratorio nos da un valor aleatorio que tiene que aparecer en la respuesta, así que el objetivo es identificar cuál de las columnas que devuelve la consulta acepta texto, para poder usar esa columna en el UNION.

## Paso a paso

