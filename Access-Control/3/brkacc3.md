# Access Control - 3
*Portswigger*: Lab: User role controlled by request parameter

https://portswigger.net/web-security/access-control/lab-user-role-controlled-by-request-parameter

Guillermo Acquistapace, 13/12/2026

## Objetivo

El rol del usuario viaja en una cookie y la aplicación confía en ese valor sin volver a validarlo del lado del servidor. El objetivo es modificarlo para entrar al panel de administración y borrar al usuario carlos.

## Paso a paso

Este laboratorio es de escalada vertical. La aplicación guarda el rol del usuario en una cookie y lo usa para decidir si puede entrar al panel de administración.

Entré a la tienda.

![Imagen 1](1.png)

Inicié sesión con wiener.

![Imagen 2](2.png)

Mi cuenta se abrió normal, sin nada de administración.

![Imagen 3](3.png)

Probé la ruta del panel directamente y la aplicación me respondió que solo está disponible para administradores.

![Imagen 4](4.png)

Ahí miré la petición en Burp y encontré el valor que decide el rol. La cookie viaja con `Admin=false`.

![Imagen 5](5.png)

Ese valor lo manda el cliente, así que lo cambié a `Admin=true` en el Repeater.

![Imagen 6](6.png)

Con la cookie modificada, la misma ruta devolvió la lista de usuarios con la opción de borrar cada uno.

![Imagen 7](7.png)

Usando el endpoint que vimos en el panel del admin, y la cookie de Admin=true, borré a carlos y la respuesta redirigió al panel.

![Imagen 8](8.png)

El cartel apareció en el navegador, que seguía con la cookie original, porque la baja la hice desde el Repeater.

![Imagen 9](9.png)

El tema de este ejercicio fue que el control estaba puesto en un dato que el cliente podía editar. La aplicación tendría que guardar el rol del lado del servidor y no confiar en la cookie.
