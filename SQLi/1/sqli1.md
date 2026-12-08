
# SQL Injection - 1 
*Portswigger*: Lab: SQL injection vulnerability in WHERE clause allowing retrieval of hidden data
 
https://portswigger.net/web-security/sql-injection/lab-retrieve-hidden-data
 
Guillermo Acquistapace, 07/12/2026
 
## Objetivo
El filtro de categoría de esta pagina web es vulnerable a SQL Injection. El objetivo es hacer una inyección SQL que pueda mostrar uno o más productos que no hayan sido lanzados todavía.
 
 
## Paso a paso
 
Lo primero que hacemos es ingresar al laboratorio:
 
![Imagen 1](1.png)
 
Posteriormente, abrimos una categoría cualquiera, por ejemplo, "Gifts"
 
![Imagen 2](2.png)
 
Vemos que la url cambió a 
 
`"https://0a83008b038e6aa281a8029300c10049.web-security-academy.net/filter?category=Gifts"`
 
Lo que nos da a entender que una petición HTTP está devolviendo estos nuevos valores. Podemos buscar esa petición en una herramienta de análisis de código dinámico como Burp.
 
![Imagen 3](3.png)
 
Nos enviamos esta petición al repetidor, lo que nos va a permitir probar variaciones sobre esta y enviarlas directamente.
 
En el inspector tenemos la posibilidad de cambiar los parametros de la consulta (query params) y que se muestren ya con el encoding que va en la URL.
 
![Imagen 4](4.png)
 
Para eso vamos a alterar el campo "Decoded from" y probaremos una inyección SQL que nos muestra TODOS los productos. ('OR 1=1--)
 
![Imagen 5](5.png)
 
Eso convertiría la sentencia SQL de esto:
 
`SELECT * FROM products WHERE category = 'Gifts' AND released = 1`
 
a esto:
 
`SELECT * FROM products WHERE category = 'Gifts' OR 1=1-- AND released = 1`
 
Ese comentario (--) hace que todo lo que vaya después no sea parte de la consulta. Conviertiendo la consulta en esto, en práctica:
 
`SELECT * FROM products WHERE category = 'Gifts' OR 1=1`
 
Lo cual va a mostrar los productos de todas las categorías, sin importar su estado.
 
![Imagen 6](6.png)