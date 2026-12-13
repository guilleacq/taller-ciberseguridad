# Command Injection - 3
*Portswigger*: Lab: Blind OS command injection with output redirection

https://portswigger.net/web-security/os-command-injection/lab-blind-output-redirection

Guillermo Acquistapace, 13/12/2026

## Objetivo

Hay una vulnerabilidad de inyección de comandos ciega en la función de feedback. La aplicación mete los datos del formulario dentro de un comando del sistema, pero la salida no vuelve en la respuesta, así que no hay nada que leer a simple vista. Pero parece que hay una carpeta escribible en /var/www/images, que es la misma de donde se sirven las imágenes del catálogo. El objetivo es ejecutar whoami, mandar la salida a un archivo en esa carpeta y después pedir ese archivo desde la URL de una imagen.

## Paso a paso

La diferencia con el laboratorio anterior es que acá el enunciado nos dice dónde escribir. Hay una carpeta escribible en /var/www/images, que es la misma de donde la tienda sirve las imágenes de los productos. O sea que si escribimos un archivo ahí, después lo podemos pedir desde el navegador como si fuera una imagen.

Entramos a la lista de productos.

![Imagen 1](1.png)

Abrimos un producto cualquiera.

![Imagen 2](2.png)

Usamos el formulario de Submit feedback con datos de prueba.

![Imagen 3](3.png)

Mandamos esa request al Repeater.

![Imagen 4](4.png)

La respuesta es un 200 sin contenido, así que tampoco hay nada que leer por acá. Lo que cambia es el destino de la salida. En lugar de esperar a verla, la redirigimos a un archivo dentro de la carpeta de imágenes con el signo de mayor (>).

```
prueba@example.com || whoami > /var/www/images/text.txt ||
```

Cerramos con `||` a los dos lados, igual que en el laboratorio anterior. El de la izquierda hace que el comando corra aunque el mail falle, y el de la derecha evita que el destinatario del mail se ejecute.

![Imagen 5](5.png)

La respuesta vuelve enseguida, en 274 milisegundos, porque whoami no tarda nada. No hay demora que medir, pero la salida ya está escrita en el servidor.

Para leerla había que saber cómo se piden las imágenes de la tienda. Lo hicimos con inspeccionar elemento sobre una de las fotos del producto, y ahí se ve que la imagen se pide a /image con el nombre del archivo como parámetro.

![Imagen 6](6.png)

Ese es el endpoint que sirve la carpeta, así que le pasamos el nombre de nuestro archivo.

![Imagen 7](7.png)

La respuesta trae el usuario peter-63lEHN. Sabemos que el comando se ejecutó bien y, sobre todo, que la salida quedó publicada en la web, accesible para cualquiera que sepa el nombre del archivo.

Con eso queda el laboratorio completado.

![Imagen 8](8.png)
