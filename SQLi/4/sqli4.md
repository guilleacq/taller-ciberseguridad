# SQL Injection - 4
*Portswigger*: Lab: SQL injection UNION attack, determining the number of columns returned by the query

https://portswigger.net/web-security/sql-injection/union-attacks/lab-determine-number-of-columns

Guillermo Acquistapace, 09/12/2026

## Objetivo

Hay una vulnerabilidad de SQL Injection en el filtro de productos. Como los resultados de la consulta se devuelven en la respuesta, hay que aprovechar eso para determinar, mediante un ataque UNION, cuántas columnas devuelve la consulta original. Es el primer paso para después poder extraer datos de otras tablas.

## Paso a paso

Entramos y elegimos un filtro de categoría.

![Imagen 1](1.png)

Voy a Burp y busco la petición.

![Imagen 2](2.png)

La envío al Repeater.

Selecciono el valor del parámetro `category` y lo modifico. Ahí vamos a hacer nuestra SQL injection.

![Imagen 3](3.png)

Hicimos una prueba con:

```sql
' OR 1=1 --
```

Sabemos que funciona porque devuelve todos los productos en lugar de solo esos 4.

Para saber cuántas columnas devuelve la consulta del backend tenemos varias opciones. Podemos probar con un `UNION` de varios tamaños hasta que una funcione, o usar `ORDER BY` con la cantidad de columnas, que resulta más rápido.

Probamos hasta llegar al número de columnas válido. En este caso son 3.

![Imagen 4](4.png)

Ahora podemos probar una inyección de `UNION` con ese número de columnas:

```sql
' UNION SELECT NULL, NULL, NULL--
```

![Imagen 5](5.png)

Con eso queda resuelto el laboratorio. A partir de acá ya podemos obtener información de otras tablas (siempre que tengamos permisos para eso).

![Imagen 6](6.png)
