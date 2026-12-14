# API Testing - 2
*Portswigger*: Lab: Finding and exploiting an unused API endpoint

https://portswigger.net/web-security/api-testing/lab-exploiting-unused-api-endpoint

Guillermo Acquistapace, 13/12/2026

## Objetivo

La aplicación tiene un endpoint de la API que la interfaz no usa y que sigue activo. El objetivo es encontrarlo y aprovecharlo para comprar la campera Lightweight L33t Leather Jacket, cambiando el precio que asigna la tienda.

## Paso a paso

La tienda vende una campera que cuesta 1337 dólares y la cuenta arranca con 0 de crédito. Hay que ver si podemos encontrar encontrar dónde se define el precio.

Lo primero que hice fue hacer un scan de los endpoints que estaban en toda la aplicación, para ver si algo en particular podía servirnos.

Entramos a la tienda.

![Imagen 1](1.png)

Agregamos productos al carrito para recorrer el flujo normal. Sumamos ocho unidades de un producto barato y el total quedó en 326.64.

![Imagen 2](2.png)

Probamos con un cupón inventado y la aplicación lo rechazó.

![Imagen 3](3.png)

Al intentar cerrar la compra nos pidió login, porque no teníamos sesión.

![Imagen 4](4.png)

Iniciamos sesión con wiener y vimos que el crédito era 0.

![Imagen 5](5.png)

Con la sesión abierta volvimos a intentar y el error cambió. No hay crédito suficiente para esa compra.

![Imagen 6](6.png)

Ahí quedó claro que el flujo normal no lleva a ningún lado. La aplicación compara el total contra el crédito, y el precio no se puede tocar desde la tienda.

La pista estaba en la página del producto. Cuando se carga, la aplicación pide el precio a la API, y eso aparece en el historial de Burp.

![Imagen 7](7.png)

Ese endpoint solo se usa para leer, pero existe y acepta otros métodos. Lo mandamos al Repeater y probamos con POST. La respuesta fue un 405, con un header Allow que mostraba los métodos disponibles, GET y PATCH.

![Imagen 8](8.png)

Con PATCH el primer intento dio 400, porque mandé el cuerpo como formulario y sin el header de tipo de contenido. La aplicación solo acepta JSON.

![Imagen 9](9.png)

Con el tipo de contenido correcto y el precio en cero, la respuesta fue un 200.

```
PATCH /api/products/1/price
Content-Type: application/json

{"price":0}
```

![Imagen 10](10.png)

Volvemos a pedir el precio para confirmar y ya vemos que está en cero.

![Imagen 11](11.png)

Después vaciamos el carrito, dejamos solo la campera y el total quedó en 0.

![Imagen 12](12.png)

Ahí sí pudimos cerrar la compra y el laboratorio quedó resuelto.

![Imagen 13](13.png)
