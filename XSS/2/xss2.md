# XSS - 2
*Portswigger*: Lab: Stored XSS into HTML context with nothing encoded

https://portswigger.net/web-security/cross-site-scripting/stored/lab-html-context-nothing-encoded

Guillermo Acquistapace, 08/12/2026

## Objetivo

Hay una vulnerabilidad de XSS almacenado en la sección de comentarios del blog. El comentario se guarda en el servidor y se muestra sin codificar a cualquiera que entre al post, así que el objetivo es inyectar código que se ejecute cuando la víctima vea el comentario.

## Paso a paso

En este laboratorio tenemos entradas de blog con comentarios.

Si ingresamos a un post y bajamos a la sección de comentarios, podremos escribir allí uno. Ingresamos uno de prueba.

![Imagen 1](1.png)

Podemos ver que cualquier persona que entre a la publicación va a poder visualizar el comentario.

Si logramos inyectar javascript acá, cada persona que vaya a ver la publicación va a ser atacado (Stored XSS).

![Imagen 2](2.png)

En el campo de comentario, probamos la inyección.

![Imagen 3](3.png)

Ahora cada persona que entre al post, verá el siguiente alert.

![Imagen 4](4.png)


