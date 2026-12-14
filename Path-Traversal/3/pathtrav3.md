# Path Traversal - 3
*Portswigger*: Lab: File path traversal, traversal sequences stripped non-recursively

https://portswigger.net/web-security/file-path-traversal/lab-sequences-stripped-non-recursively

Guillermo Acquistapace, 13/12/2026

## Objetivo

Misma vulnerabilidad en la muestra de las imágenes de los productos, pero acá la aplicación elimina las secuencias de subida del nombre antes de usarlo. El filtro se aplica una sola vez sobre el texto, así que se puede burlar dejando la secuencia armada de otra forma. El objetivo es leer el contenido de /etc/passwd.

## Paso a paso

El punto de entrada es el mismo de los dos laboratorios anteriores, la imagen de un producto se pide a /image con el nombre del archivo como parámetro.

Entramos a la lista de productos.

![Imagen 1](1.png)

Abrimos un producto cualquiera.

![Imagen 2](2.png)

En Burp se ve la petición normal, con el nombre de la imagen del producto.

![Imagen 3](3.png)

Este ejercicio tiene la dificultad de que ya no podemos basarnos únicamente en una ruta relativa o absoluta, tenemos que pensar en el filtro que está programado.

Sabemos que el filtro lee de izquierda a derecha y borra todos los intentos de subir en una pasada (todos los `../`). Y también que la ruta resultante parte desde la carpeta actual.

Por lo que si tenemos esta ruta.

```
../../../etc/passwd
```

Va a buscar etc/passwd dentro de la carpeta actual. No va a encontrar nada.

Tenemos que lograr burlar ese filtro. Para eso podemos duplicar los caracteres, con `....//` en lugar de `../`.

Esto va a hacer que el filtro detecte el `../` de `....//`, lo elimine, y termine dejando `../`, lo cual nos va a llevar a la carpeta anterior.

Al armar la ruta con un bloque por cada subida, el filtro los convierte de nuevo en tres `../` y la aplicación termina leyendo el archivo de la raíz.

```
....//....//....//etc/passwd
```

La respuesta es un 200 con el contenido del passwd.

![Imagen 4](4.png)

Con esto quedó resuelto el lab.

![Imagen 5](5.png)
