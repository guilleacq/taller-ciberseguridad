# Path Traversal - 2
*Portswigger*: Lab: File path traversal, traversal sequences blocked with absolute path bypass

https://portswigger.net/web-security/file-path-traversal/lab-absolute-path-bypass

Guillermo Acquistapace, 13/12/2026

## Objetivo

Misma vulnerabilidad de path traversal en la muestra de las imágenes de los productos, pero acá la aplicación bloquea las secuencias de subida. Lo que no contempla es que también se puede pedir una ruta completa desde la raíz, que llega al mismo lugar sin necesidad de subir ningún directorio. El objetivo es leer el contenido de /etc/passwd.

## Paso a paso

El punto de entrada es el mismo del laboratorio anterior, la imagen de un producto se pide a /image con el nombre del archivo como parámetro.

Entramos a la lista de productos.

![Imagen 1](1.png)

Abrimos un producto cualquiera.

![Imagen 2](2.png)

En Burp se ve la petición normal, con el nombre de la imagen del producto.

![Imagen 3](3.png)

La mandamos al Repeater y probamos la técnica del laboratorio anterior, subiendo tres carpetas hasta la raíz. Esta vez la aplicación bloquea la secuencia de subida y responde un 400 con No such file.

```
../../../etc/passwd
```

![Imagen 4](4.png)

El punto de este laboratorio es que no está permitido ir hacia atrás desde la ruta relativa. Vamos a usar una ruta absoluta y para eso, una ruta que empieza con una barra ya arranca en la raíz, así que no necesita ningún `../` para llegar. La aplicación no le agrega la carpeta de imágenes adelante y resuelve el nombre tal cual, así que el archivo aparece directo.

```
/etc/passwd
```

La respuesta es un 200 con el contenido del passwd.

![Imagen 5](5.png)

Con eso alcanzó. Al leer el archivo apareció el cartel de que el laboratorio estaba resuelto.

![Imagen 6](6.png)
