# Access Control - 1
*Portswigger*: Lab: Unprotected admin functionality

https://portswigger.net/web-security/access-control/lab-unprotected-admin-functionality

Guillermo Acquistapace, 13/12/2026

## Objetivo

La tienda tiene un panel de administración que no está protegido por ningún control de acceso. El objetivo es encontrar ese panel y usarlo para borrar al usuario carlos.

## Paso a paso

Este es el caso más básico de control de acceso. Existe un panel de administración y no tiene ninguna protección. El problema es que no está enlazado desde la tienda.

Entré a la tienda.

![Imagen 1](1.png)

Para encontrar la ruta miré el robots.txt, que es el archivo que el sitio publica para los buscadores. Ahí figura una ruta que la aplicación no quiere que se indexe.

![Imagen 2](2.png)

Esa es la ruta del panel. La abrí y la aplicación mostró la lista de usuarios con la opción de borrar cada uno, sin pedirme nada.

![Imagen 3](3.png)

Borré a carlos y la respuesta confirmó la baja. El laboratorio se resolvió en ese momento.

![Imagen 4](4.png)

Lo que falla es que cuando llega la petición no hay ningún chequeo del rol. Cualquiera que sepa la dirección entra igual.
