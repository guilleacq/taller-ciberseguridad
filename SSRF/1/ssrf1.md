# SSRF - 1
*Portswigger*: Lab: Basic SSRF against the local server

https://portswigger.net/web-security/ssrf/lab-basic-ssrf-against-localhost

Guillermo Acquistapace, 10/12/2026

## Objetivo

Hay una vulnerabilidad de SSRF en la funcionalidad de chequeo de stock. El servidor recibe una URL y es él mismo el que hace la petición, así que el objetivo es apuntarlo a la interfaz de administración en http://localhost/admin, que no es accesible desde afuera, y borrar el usuario carlos.

## Paso a paso

Al acceder, vemos que se trata de una tienda.

![Imagen 1](1.png)

Sabemos que la vulnerabilidad está en el chequeo de stock, así que entramos a un producto para ver su stock.

![Imagen 2](2.png)

Probamos el stock de Londres.

![Imagen 3](3.png)

Nos devuelve 810 unidades. Hubo una demora de un segundo en el medio, así que puede ser que el backend haya hecho una llamada a un servicio externo. Vamos a investigar si eso lo resuelve el frontend (debería ser el backend).

Antes de hacer eso entré a la URL /admin para verificar si teníamos permisos de ingresar. No los tenemos, pero el mensaje nos deja la puerta abierta. Sabemos que la interfaz está disponible si la petición viene internamente.

![Imagen 4](4.png)

Voy a Burp a buscar esa request de stock.

![Imagen 5](5.png)

Y la mandamos al Repeater.

![Imagen 6](6.png)

Si revisamos el body de la petición, vemos que el parámetro stockApi espera una URL. Ahí le podemos pedir cualquier dirección interna.

Pudimos cambiar la URL a http://localhost/admin y acceder al panel al que se supone que no deberíamos tener acceso.

![Imagen 7](7.png)

Ahí dentro vemos que para eliminar un usuario el panel llama a una ruta interna. Volvemos a cambiar la URL, ahora por esa ruta, para eliminar al usuario carlos. Responde un 302, así que la acción se ejecutó.

![Imagen 8](8.png)

Está resuelto el laboratorio.

![Imagen 9](9.png)
