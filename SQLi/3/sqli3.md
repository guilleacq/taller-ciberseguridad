# SQL Injection - 3 
*Portswigger*: Lab: SQL injection attack, listing the database contents on Oracle
 
https://portswigger.net/web-security/sql-injection/examining-the-database/lab-listing-database-contents-oracle
 
Guillermo Acquistapace, 08/12/2026
 
## Objetivo
 
Hay una vulnerabilidad de SQL Injection en filtro de productos. Como esta funcionalidad devuelve elementos, hay que explotarla para que nos devuelva una lista de todos los usuarios y contraseñas. Luego, hay que iniciar sesión como `administrator`.
 
## Paso a paso

Lo primero es acceder al sistema.

![Imagen 1](1.png)

Seleccionamos una categoría, por ejemplo "Accesories" y vemos como cambia la URL. Ya habíamos utilizado esta URL para explotar una vulnerabilidad. Ahora vamos a aprovechar que está devolviendo texto para mostrar ahi usuarios y contraseñas.

![Imagen 2](2.png)

Ahora vamos a Burp Suite y elegimos la request para esa URL. La mandamos al repeater y dentro del repeater volvemos a replicar la inyección SQL básica (' OR 1=1 --) para ver si funciona. Obtenemos todos los productos por lo que sabemos que sigue funcionando.

![Imagen 3](3.png)

Ahora vamos a aprovechar esta vulnerabilidad para hacer una UNION con la tabla de usuarios, para poder mostrar esas columnas.

Antes de poder hacer UNION debemos identificar cuantas columnas está devolviendo el sistema. Mi intuición me dice que es 2: el título y la descripción. Probamos en burp y como devuelve 200 OK significa que tiene esa cantidad de columnas. Al probar 3 o más me devolvió 500 Internal Server Error.

![Imagen 4](4.png)

En este momento sabemos que vamos a necesitar obtener 2 valores para mostrar luego, nos viene perfecto: email y contraseña.

Mientras tanto obtengamos todas las tablas.

![Imagen 5](5.png)

Encontramos como se llama la tabla de Usuarios: USERS_BQMBMW

Ahora tenemos que ver como se llaman las columnas de esa tabla (Exclusivo para OracleSQL).

Buscando en foros encontré esta nomenclatura: 

SELECT table_name, column_name, data_type, data_length
FROM all_tab_columns
WHERE table_name = 'MYTABLE'

Cambiando MYTABLE por USERS_BQMBMW obtenemos:

![Imagen 6](6.png)

Con esto ya podemos obtener todos los usuarios y contraseñas:

![Imagen 7](7.png)

Ahora con la cuenta correcta, ingresamos como administrador.

![Imagen 8](8.png)
 