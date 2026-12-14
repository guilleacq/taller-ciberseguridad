# Access Control - 2
*Portswigger*: Lab: User ID controlled by request parameter

https://portswigger.net/web-security/access-control/lab-user-id-controlled-by-request-parameter

Guillermo Acquistapace, 13/12/2026

## Objetivo

La página de la cuenta identifica al usuario con un parámetro que viaja en la petición, y la aplicación no comprueba que ese usuario sea el dueño de la sesión. El objetivo es cambiar el identificador para entrar a la cuenta de otro usuario y quedarse con su clave de API.

## Paso a paso

Este laboratorio es de escalada horizontal. La página de la cuenta decide qué usuario mostrar con un parámetro que viaja en la URL, y no comprueba que ese usuario sea el dueño de la sesión.

Entré a la tienda.

![Imagen 1](1.png)

Inicié sesión con wiener.

![Imagen 2](2.png)

Mi cuenta se abre con el usuario en la URL, y la página muestra el nombre y la clave de API.

![Imagen 3](3.png)

Ahí cambié el valor del parámetro por carlos.

```
GET /my-account?id=carlos
```

La aplicación no comparó ese nombre con la sesión. Cargó la cuenta de carlos con su clave de API.

![Imagen 4](4.png)

Con esa clave envié la solución desde el botón Submit solution.

![Imagen 5](5.png)

El laboratorio quedó resuelto.

![Imagen 6](6.png)

Acá la falla está en que el servidor le cree al cliente. La sesión dice quién sos, y la petición no puede decidir qué cuenta te muestra.
