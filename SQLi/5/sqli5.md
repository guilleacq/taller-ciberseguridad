# SQL Injection - 5
*Portswigger*: Lab: SQL injection UNION attack, finding a column containing text

https://portswigger.net/web-security/sql-injection/union-attacks/lab-find-column-containing-text

Guillermo Acquistapace, 09/12/2026

## Objetivo

Hay una vulnerabilidad de SQL Injection en el filtro de productos. El laboratorio nos da un valor aleatorio que tiene que aparecer en la respuesta, así que el objetivo es identificar cuál de las columnas que devuelve la consulta acepta texto, para poder usar esa columna en el UNION.

## Paso a paso

Entramos al filtro de una categoría. Nos paramos justo en ese parámetro porque `category` es el valor que termina formando parte de la consulta SQL y, por lo tanto, el que se puede modificar. En el banner del laboratorio ya aparece el string que tenemos que lograr que devuelva la base de datos.

![Imagen 1](1.png)

Voy a Burp, busco la petición y la mando al Repeater. Desde ahí puedo cambiar el parámetro y reenviar las veces que haga falta, sin tener que volver a cargar la página en el navegador.

![Imagen 2](2.png)

Uso `ORDER BY` para revisar cuántas columnas devuelve la consulta, igual que en el laboratorio anterior. Necesito ese número porque un `UNION` tiene que devolver la misma cantidad de columnas que la consulta original: si no coincide, el motor tira error. Voy subiendo el número de a uno hasta que falle, y la última que funcionó es el total. En este caso también son 3.

![Imagen 3](3.png)

El laboratorio nos entregó un string (`5pS04c`) y lo tenemos que hacer aparecer en la respuesta. En el laboratorio anterior los `NULL` alcanzaban porque no tienen tipo y entran en cualquier columna, pero no devuelven nada visible. Ahora necesitamos saber cuál de las 3 columnas es de texto, porque un string solo se puede usar en una columna de texto y si la columna es numérica, el motor tira error.

Lo probamos en la primera posición.

```sql
' UNION SELECT '5pS04c', NULL, NULL--
```

![Imagen 4](4.png)

Devuelve un 500 Internal Server Error, así que la primera columna no es de texto.

Probamos la segunda, dejando `NULL` en la primera y en la tercera:

```sql
' UNION SELECT NULL, '5pS04c', NULL--
```

![Imagen 5](5.png)

Esta vez responde 200 OK y sin error, así que esa es la columna que acepta texto.

Volvemos a la página del laboratorio y estaba resuelto:

![Imagen 6](6.png)

Lo importante de esto creo que es entender que en un `UNION` cada posición tiene un tipo y que el texto solo entra donde la columna lo permite.
