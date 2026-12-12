# SSRF - 4
*Portswigger*: Lab: SSRF with filter bypass via open redirection vulnerability

https://portswigger.net/web-security/ssrf/lab-ssrf-filter-bypass-via-open-redirection

Guillermo Acquistapace, 12/12/2026

## Objetivo

Hay una vulnerabilidad de SSRF en la funcionalidad de chequeo de stock, pero ahora el servidor solo acepta direcciones que apunten a la propia aplicación. El objetivo es encontrar una redirección abierta en la tienda, usarla como puente para saltar esa restricción y llegar a la interfaz de administración en 192.168.0.12:8080/admin, donde hay que borrar el usuario carlos.

## Paso a paso

Entramos a la tienda.

![Imagen 1](1.png)

La diferencia con el laboratorio anterior está en el enunciado. Ahí el filtro bloqueaba palabras. Acá el chequeo de stock solo acepta direcciones que apunten a la propia aplicación, y todo lo que vaya a otro lado se rechaza.

Entramos a un producto y probamos el chequeo de stock.

![Imagen 2](2.png)

Buscamos el endpoint en Burp.

![Imagen 3](3.png)

Lo mandamos al Repeater. En el body vemos que stockApi apunta a una ruta de la propia aplicación, /product/stock, con el id del producto y el id de la tienda.

![Imagen 4](4.png)

Antes de buscar la vuelta, confirmamos la restricción. Apuntamos stockApi directo a la dirección interna, http://192.168.0.12:8080/admin.

![Imagen 5](5.png)

Devuelve 400 con el mensaje Invalid external stock check url 'Invalid URL' y la petición ni sale. El filtro está mirando a dónde apunta la dirección, y cualquier destino que no sea la aplicación queda afuera. Por eso las formas alternativas de escribir la dirección que usamos en el laboratorio anterior no sirven acá.

La única salida es que el destino de la petición sea la propia aplicación, y que la aplicación por su cuenta nos redirija a la dirección interna. Eso es lo que tenemos que buscar.

El link de Next product que aparece en la página del producto nos lleva a un endpoint de la propia tienda, con la ruta de destino como parámetro.

![Imagen 6](6.png)

Ese endpoint responde 302 y en el header Location devuelve la ruta que le pasamos, así que el destino lo termina decidiendo el usuario. Investigando, aprendí que eso es lo que se conoce como open redirect.

Lo probamos en el Repeater apuntando a una dirección interna.

![Imagen 7](7.png)

Devuelve 302 con Location http://192.168.0.12:8080/admin, así que la aplicación acepta cualquier destino y lo usa como valor para redireccionar. El open redirect queda confirmado sale internamente desde la aplicación.

Llegar a esa respuesta me llevó dos intentos. Primero puse la dirección sin el esquema y el Location volvió sin http://, así que seguía siendo una ruta relativa. Después la puse con http:// pero sin el puerto, y me redirigió al 80, donde no hay nada.

Con eso ya tenemos el puente. Lo que falta es hacer que el chequeo de stock lo use sin que el filtro vea la dirección interna.

La cadena es apuntar el chequeo de stock a la propia aplicación, a la ruta del nextProduct, y pasarle la dirección interna como destino del redirect. Todo el valor va codificado, porque adentro lleva ? y &.

![Imagen 8](8.png)

La respuesta ya es el HTML de la aplicación, así que la cadena funcionó. El chequeo pidió el nextProduct, el nextProduct respondió con el redirect y el chequeo lo siguió hasta el servidor interno.

Ahora cambiamos el destino por el del borrado, /admin/delete?username=carlos, codificado también dentro del path.

![Imagen 9](9.png)

Devuelve 200 con el mensaje User deleted successfully! y en la lista de usuarios ya no aparece carlos.

Ahora si nos queda el laboratorio completado.

![Imagen 10](10.png)



