# XSS - 1
*Portswigger*: Lab: Reflected XSS into HTML context with nothing encoded

https://portswigger.net/web-security/cross-site-scripting/reflected/lab-html-context-nothing-encoded

Guillermo Acquistapace, 08/12/2026

## Objetivo

Hay una vulnerabilidad de XSS reflejado en la funcionalidad de búsqueda. El valor que se busca se muestra en la página sin ningún tipo de codificación, así que el objetivo es aprovechar eso para ejecutar una función `alert` en el navegador.

## Paso a paso

Ingresamos al laboratorio. Y lo primero que hacemos es una búsqueda sencilla de una palabra cualquiera.

![Imagen 1](1.png)

![Imagen 2](2.png)

En Burp, buscamos la request.

![Imagen 3](3.png)

Y la enviamos al repeater.

![Imagen 4](4.png)

Vemos que lo que nosotros buscamos es parte del string que muestra la página: "0 search results for '{Nuestro input}"

Si no están escapando nuestro texto. Podemos agregar cualquier código javascript que se ejecutaría directamente, hipotéticamente.

![Imagen 5](5.png)

![Imagen 6](6.png)

De esta manera, queda terminado el laboratorio.