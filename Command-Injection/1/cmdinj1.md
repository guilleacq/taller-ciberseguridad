# Command Injection - 1
*Portswigger*: Lab: OS command injection, simple case

https://portswigger.net/web-security/os-command-injection/lab-simple

Guillermo Acquistapace, 13/12/2026

## Objetivo

Hay una vulnerabilidad de inyección de comandos en el chequeo de stock. La aplicación arma un comando del sistema con el id del producto y el id de la tienda que manda el usuario, y después devuelve la salida del comando tal cual en la respuesta. El objetivo es ejecutar whoami y ver con qué usuario corre el servidor.

## Paso a paso

Vemos que es el mismo sistema de venta de productos.

![Imagen 1](1.png)

Entramos a un producto y buscamos su stock.

![Imagen 2](2.png)

Entramos a Burp y buscamos la petición.

![Imagen 3](3.png)

La mandamos al Repeater. Ahí se ve que la petición manda el id del producto y el id de la tienda, que se usan directamente para armar un comando, y la respuesta es la salida limpia del comando. Eso se puede aprovechar para cambiar el comando y hacer una command injection. Usamos el `;` para cerrar el comando anterior y después `whoami`, que nos dice qué usuario de Linux está logueado en el sistema.

```
productId=2&storeId=2;whoami
```

![Imagen 4](4.png)

La respuesta trae el stock y abajo el usuario, así que el comando se ejecutó. Con eso el lab queda resuelto.

![Imagen 5](5.png)
