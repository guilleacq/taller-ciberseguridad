# API Testing - 1
*Portswigger*: Lab: Exploiting an API endpoint using documentation

https://portswigger.net/web-security/api-testing/lab-exploiting-api-endpoint-using-documentation

Guillermo Acquistapace, 13/12/2026

## Objetivo

La tienda expone la documentación de su API en una ruta pública, con los endpoints disponibles y las operaciones que acepta cada uno. El objetivo es usar esa documentación para encontrar la operación que elimina un usuario y borrar a carlos.

## Paso a paso

Este laboratorio arranca como los anteriores, con la tienda y el usuario de siempre. La diferencia es que acá no hay que atacar una imagen ni un formulario, hay que encontrar la documentación de la API que usa la tienda.

Entramos a la tienda.

![Imagen 1](1.png)

Iniciamos sesión con el usuario wiener.

![Imagen 2](2.png)

Ya con la sesión abierta buscamos la documentación. Probé algunas rutas que conocía, como /api/swagger y /swagger, y ninguna existía. Ahí busqué una lista online de las rutas más comunes donde se publica la documentación de una API, y fui probando hasta que apareció.

La que funcionó fue /api.

![Imagen 3](3.png)

La página muestra una tabla con los endpoints y los métodos que acepta cada uno. Hay tres operaciones sobre el usuario, GET para leerlo, DELETE para borrarlo y PATCH para cambiar el email. La que nos interesa es DELETE, y recibe el nombre del usuario en la ruta.

```
DELETE /api/user/carlos
```

La misma página trae una herramienta para ejecutar cada operación, así que la podemos usar desde ahí en lugar de armar la request a mano. Elegimos DELETE y le pasamos el nombre carlos.

![Imagen 4](4.png)

La respuesta es un 200 con el mensaje User deleted.

![Imagen 5](5.png)

El servidor confirmó la baja del usuario y apareció el cartel de resuelto.

![Imagen 6](6.png)
