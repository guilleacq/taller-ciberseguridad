# SSRF - 3
*Portswigger*: Lab: SSRF with blacklist-based input filter

https://portswigger.net/web-security/ssrf/lab-ssrf-with-blacklist-filter

Guillermo Acquistapace, 11/12/2026

## Objetivo

Hay una vulnerabilidad de SSRF en la funcionalidad de chequeo de stock, pero ahora el input pasa por un filtro de blacklist que bloquea las formas más obvias de llegar al servidor local y a la ruta de administración. El objetivo es saltar ese filtro, acceder igual a la interfaz de administración y borrar el usuario carlos.

## Paso a paso

Entramos a un producto y revisamos el stock.

![Imagen 1](1.png)

Buscamos la request en el historial de Burp.

![Imagen 2](2.png)

La mandamos al Repeater para trabajar más cómodos con ella.

Ahí intentamos hacer una request a http://localhost/admin, que en el primer laboratorio nos había funcionado. Ahora el servidor devuelve 400 Bad Request con el mensaje External stock check blocked for security reasons.

![Imagen 3](3.png)

La diferencia con el laboratorio anterior está en ese mensaje. Antes el servidor hacía la petición interna y nos devolvía el contenido del panel. Ahora ni siquiera llega a hacerla. El filtro lee el valor de stockApi y lo corta antes de que salga, así que el problema no está en la red sino en el texto que le estamos mandando.

Todavía no sabemos cuál de las dos partes de la URL disparó el bloqueo, si el nombre del host o la ruta. El siguiente paso es probarlas por separado para saber cuál es el problema realmente.

Primero probamos el host. Mandamos la petición a http://localhost/, sin ruta.

![Imagen 4](4.png)

Devuelve el mismo error. Para descartar que el problema sea la ruta y no el host, repetimos con una ruta que no existe.

![Imagen 5](5.png)

También devuelve el error, así que el host es uno de los filtros. Como sabemos que es una blacklist, se puede pasar por encima si encontramos otra forma de nombrar el recurso local sin usar la palabra localhost. Hay varias.

Aprovechamos y revisamos si la ruta también está bloqueada. Para eso ponemos un host cualquiera y la ruta admin.

![Imagen 6](6.png)

Vemos que la ruta /admin también está bloqueada. El filtro tiene al menos dos reglas, una por el host y otra por la ruta.

Primero tratamos de acceder al mismo lugar sin usar la palabra filtrada. Probé con 127.0.0.1, que es la dirección reservada para localhost. Tampoco funciona.

![Imagen 7](7.png)

Así que la regla del host no es la palabra localhost sola, incluye también la dirección en su forma normal. Queda probar las otras formas de escribir esa misma dirección, que el sistema resuelve igual aunque el filtro no las reconozca.

Probamos 127.1, que es lo mismo que 127.0.0.1 y también lo mismo que localhost, pero escrito con la forma corta.

![Imagen 8](8.png)

Ya no aparece el error de la blacklist, así que el filtro del host quedó atrás. Ahora el servidor interno responde 404, porque la ruta /pedrito no existe. Eso confirma dos cosas, que pasamos el filtro y que el chequeo de stock nos devuelve la respuesta del servidor interno tal cual, incluso cuando es un error.

Ahora queda la segunda parte, que es la ruta /admin.

Para la ruta aplicamos una técnica distinta. El valor se decodifica una vez antes de llegar al filtro, así que con una sola codificación el filtro la lee igual. La idea es codificarla dos veces, para que el filtro vea una ruta que no coincide con ninguna de sus reglas y deje pasar la petición.

![Imagen 9](9.png)

Acá codificamos la a de admin una sola vez y el filtro la detectó igual.

Después probamos codificar también el % de %61dmin. Pero seleccioné la URL entera y la codifiqué de una sola vez, así que se codificaron también los dos puntos y las barras del esquema.

![Imagen 10](10.png)

El resultado no fue el esperado. En lugar del 400 del filtro apareció un 400 con el mensaje "Missing parameter".

Ese mensaje no viene del filtro. La aplicación lo devuelve cuando no puede interpretar el valor de stockApi como una dirección. Al codificar el esquema quedó http%3a%2f%2f, que para el parser no es una URL, y la petición nunca llegó a salir.

Esto fue algo que me costó bastante darme cuenta de que era la raíz del error. El esquema tiene que llegar decodificado a la aplicación, sea escrito literal o codificado una sola vez como en la imagen 8, y la capa de más va solo en las letras de la ruta.

Entonces probamos codificando únicamente la a y dos veces.

![Imagen 11](11.png)

Ahora sí logramos tener acceso. En la respuesta aparece el panel de administración con los dos usuarios, wiener y carlos.

Enviamos la request a la dirección que elimina al usuario carlos, con la misma codificación en la parte de admin de la ruta.

![Imagen 12](12.png)

Devuelve un 302 con Location en /admin, así que el borrado salió.

Y con eso queda el lab completado.

![Imagen 13](13.png)

