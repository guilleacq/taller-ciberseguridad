# SQL Injection - 4
*Portswigger*: Lab: SQL injection UNION attack, determining the number of columns returned by the query

https://portswigger.net/web-security/sql-injection/union-attacks/lab-determine-number-of-columns

Guillermo Acquistapace, 08/12/2026

## Objetivo

Hay una vulnerabilidad de SQL Injection en el filtro de productos. Como los resultados de la consulta se devuelven en la respuesta, hay que aprovechar eso para determinar, mediante un ataque UNION, cuántas columnas devuelve la consulta original. Es el primer paso para después poder extraer datos de otras tablas.

## Paso a paso

