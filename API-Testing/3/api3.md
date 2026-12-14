# API Testing - 3
*Portswigger*: Lab: Exploiting a mass assignment vulnerability

https://portswigger.net/web-security/api-testing/lab-exploiting-mass-assignment-vulnerability

Guillermo Acquistapace, 13/12/2026

## Objetivo

La API de la tienda toma el objeto que recibe y aplica todos los campos, incluso los que la interfaz no manda. El objetivo es agregar el campo que falta para comprar la campera con un descuento que la tienda no ofrece.

## Paso a paso

Este laboratorio también va de comprar la campera, pero la idea es distinta. El precio es 1337 y el crédito es 0, así que hay que encontrar qué campo define el total.

Entré a la tienda.

![Imagen 1](1.png)

Inicié sesión con wiener.

![Imagen 2](2.png)

Abrí la campera y la agregué al carrito.

![Imagen 3](3.png)

El carrito quedó con una unidad y el total en 1337.

![Imagen 4](4.png)

Intenté cerrar la compra y la aplicación me dijo que no hay crédito suficiente.

![Imagen 5](5.png)

Ahí confirmé que por el flujo normal no se llega a ningún lado. Lo siguiente fue mirar el tráfico del checkout.

![Imagen 6](6.png)

La página pide el carrito a la API y la respuesta trae el objeto completo. Aparece un campo chosen_discount con el porcentaje en cero, que la interfaz nunca muestra.

![Imagen 7](7.png)

Como el descuento viaja en el mismo objeto, lo probé en la orden. Primero intenté cambiar el item_price de los productos a cero y no funcionó. El servidor recalcula el precio desde el catálogo, así que el pedido volvió a fallar por crédito.

![Imagen 8](8.png)

Después agregué el chosen_discount con el porcentaje en 100, que es el campo que sí define el total. La respuesta cambió y la orden quedó confirmada.

```
POST /api/checkout
Content-Type: text/plain;charset=UTF-8

{
    "chosen_discount":{
        "percentage":100
    },
    "chosen_products":[
        {
            "product_id":"1",
            "quantity":1
        }
    ]
}
```

![Imagen 9](9.png)

Con eso el laboratorio se resolvió.

![Imagen 10](10.png)
