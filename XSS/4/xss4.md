# XSS - 4
*Portswigger*: Lab: DOM XSS in innerHTML sink using source location.search

https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-innerhtml-sink

Guillermo Acquistapace, 09/12/2026

## Objetivo

Hay una vulnerabilidad de XSS basada en DOM en la funcionalidad de búsqueda. El valor del parámetro se toma desde `location.search` y se asigna al DOM con `innerHTML` de un `span`, así que el objetivo es aprovechar ese sink para ejecutar `alert`.

## Paso a paso

Hacemos una búsqueda y vemos a donde nos lleva.

![Imagen 1](1.png)

Revisamos la respuesta HTML. Vemos que la información que insertamos en el campo de búsquedas, es colocado directamente con innerHTML en el span con el id "searchMessage".

![Imagen 2](2.png)

![Imagen 3](3.png)

En este caso no podemos insertar etiquetas `<script>` porque `innerHTML` no ejecuta los scripts que inserta. El navegador crea la etiqueta pero no corre su código. Tenemos que utilizar algo que pueda dinámicamente ejecutarlo. Para eso conviene usar un elemento con un atributo `onload` por ejemplo o `onerror`, que permiten ejecutar JavaScript reaccionando a un evento.

Para lograrlo armamos una imagen que apunta a un archivo que no existe. El navegador intenta cargarla, falla, y eso dispara el `onerror`, que es donde está el `alert`:

```html
<img src="linkinvalido" onerror=alert("prueba")>
```

![Imagen 4](4.png)

Al hacer la búsqueda, la imagen no se puede cargar y se ejecuta el alert:

![Imagen 5](5.png)

Y a quien ingrese a esa URL, se le ejecutará el código.

