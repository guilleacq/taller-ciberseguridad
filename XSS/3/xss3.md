# XSS - 3
*Portswigger*: Lab: DOM XSS in document.write sink using source location.search

https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-document-write-sink

Guillermo Acquistapace, 09/12/2026

## Objetivo

Hay una vulnerabilidad de XSS basada en DOM en la funcionalidad de búsqueda. El valor del parámetro se toma desde `location.search` y se escribe en la página con `document.write`, sin pasar por el servidor, así que el objetivo es aprovechar ese sink para ejecutar `alert`.

## Paso a paso

Al ingresar al laboratorio, vemos que estamos en el blog. 

Podemos hacer una búsqueda. Podemos buscar "Prueba".

![Imagen 1](1.png)

Si probamos hacer una inyección en el buscador, por ejemplo:

```html
<script>alert("Hola")</script>
```

![Imagen 2](2.png)

Vemos que no funciona. Aunque sí vemos que queda un `">` por fuera del texto, lo que nos da a entender que sí es vulnerable a XSS, pero tenemos que encontrar dónde está siendo colocado exactamente el texto.

En base a la letra del laboratorio, sabemos que en la barra de búsqueda existe un parámetro (fuente) que se está colocando en la página sin escapar ni filtrar, en este caso es document.write (el sink). Vamos a aprovechar esto para revisar el código fuente de la página mediante Burp y filtrar el texto que buscamos, con el objetivo de hallar dicho lugar.

Encontramos la petición original en Burp.

![Imagen 3](3.png)

Buscamos en el código de la respuesta qué se está haciendo con el texto que ingresamos en la URL.

![Imagen 4](4.png)

El código revisa si colocamos algo en la url, y si lo hicimos, lo usa para crear una imagen directamente allí, usando nuestro texto sin escapar.

Podemos aprovechar esta vulnerabilidad para cerrar esa imagen e insertar lo que nosotros querramos. Y posteriormente enviar esa URL a una persona.

![Imagen 5](5.png)

Como nuestro texto queda adentro del `src`, primero tenemos que cerrar el atributo con `"` y después cerrar la etiqueta con `>`. Recién ahí el navegador deja de leerlo como parte de la imagen y lo interpreta como HTML nuevo:

```html
"><script>alert('hola')</script>
```

Y a quien ingrese a esa URL, se le ejecutará el script.

![Imagen 6](6.png)

