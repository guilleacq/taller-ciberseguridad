# XSS - 5
*Portswigger*: Lab: Reflected XSS into a JavaScript string with angle brackets HTML encoded

https://portswigger.net/web-security/cross-site-scripting/contexts/lab-javascript-string-angle-brackets-html-encoded

Guillermo Acquistapace, 09/12/2026

## Objetivo

Hay una vulnerabilidad de XSS reflejado en la funcionalidad de búsqueda. El valor se refleja dentro de un string de JavaScript y los signos `<` y `>` están codificados, así que el objetivo es romper el string y ejecutar `alert` desde el contexto de la página.

## Paso a paso

Lo primero es hacer una búsqueda cualquiera para ver cómo se comporta la aplicación. Busco "Prueba" en el buscador.

![Imagen 1](1.png)

Después voy a Burp para ver la petición que se genera.

![Imagen 2](2.png)

Filtro lo que busqué en la respuesta HTML: "Prueba".

Encuentro en el JavaScript de la aplicación una variable `searchTerms`, a la que se le asigna el valor que puse.

![Imagen 3](3.png)

Vemos que nuestro texto queda adentro de un string de JavaScript, entre comillas simples. A diferencia de los laboratorios anteriores, acá no estamos entre etiquetas HTML, así que los signos < y > codificados no cambian nada. Lo que tenemos que romper es el string.

Probamos el payload en el buscador.

```js
'; alert("Prueba"); //
```

En el código de la página queda así:

```js
var searchTerms = ''; alert("Prueba"); //';
```

Cerramos el string con `'`, ejecutamos el `alert` y comentamos con `//` el `';` que la aplicación ya tenía escrito después de nuestro input, para que no rompa la sintaxis.

![Imagen 4](4.png)

Al entrar a la URL, se ejecuta el alert.

![Imagen 5](5.png)
