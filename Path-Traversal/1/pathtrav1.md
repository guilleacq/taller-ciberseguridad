# Path Traversal - 1
*Portswigger*: Lab: File path traversal, simple case

https://portswigger.net/web-security/file-path-traversal/lab-simple

Guillermo Acquistapace, 13/12/2026

## Objetivo

Hay una vulnerabilidad de path traversal en la forma en que la tienda muestra las imágenes de los productos. El nombre del archivo viaja en la petición y se usa para armar la ruta sin comprobar que el resultado siga adentro de la carpeta de imágenes, así que se puede salir de esa carpeta subiendo directorios. El objetivo es leer el contenido de /etc/passwd.

## Paso a paso

El punto de entrada es el mismo que el del último laboratorio de Command Injection, el endpoint que sirve las imágenes de los productos. La diferencia es que ahora el nombre del archivo se usa para armar una ruta y no para ejecutar un comando.

Entramos a la lista de productos.

![Imagen 1](1.png)

Abrimos un producto cualquiera.

![Imagen 2](2.png)

Cada imagen se pide a /image con el nombre del archivo como parámetro, y ese es el valor que podemos cambiar. Probamos en el navegador con la ruta del passwd, subiendo tres carpetas para salir de /var/www/images y llegar a la raíz. La página no muestra nada, porque la respuesta vuelve marcada como imagen y el navegador no puede dibujar un archivo de texto. Pero el servidor sí leyó el archivo.

Después estuve un rato buscando esa petición en Burp y no aparecía. Era el filtro del historial, que estaba ocultando las peticiones de imágenes. Lo destildamos y ahí sí la encontramos.

![Imagen 3](3.png)

La mandamos al Repeater con la ruta completa.

```
../../../etc/passwd
```

El servidor responde un 200 con el contenido del archivo.

![Imagen 4](4.png)

No hizo falta nada más. Al leer el archivo, ya se dio el laboratorio por resuelto y apareció el cartel.

![Imagen 5](5.png)
