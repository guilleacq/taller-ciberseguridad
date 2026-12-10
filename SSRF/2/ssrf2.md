# SSRF - 2
*Portswigger*: Lab: Basic SSRF against another back-end system

https://portswigger.net/web-security/ssrf/lab-basic-ssrf-against-backend-system

Guillermo Acquistapace, 10/12/2026

## Objetivo

Hay una vulnerabilidad de SSRF en la funcionalidad de chequeo de stock. Acá la interfaz de administración no está en el mismo servidor sino en otro back-end de la red interna, así que el objetivo es usar el chequeo de stock para escanear ese rango interno, encontrar la interfaz y borrar el usuario carlos.

## Paso a paso

Partimos de la página principal.

![Imagen 1](1.png)

Según el enunciado, esta vez el panel de administrador no está dentro de este mismo servidor. De hecho, si entramos a /admin no existe, devuelve Not Found.

![Imagen 2](2.png)

Por lo tanto vamos a aprovechar la misma vulnerabilidad del laboratorio anterior para buscar la IP del servidor que sí tiene el endpoint de administrador.

Buscamos el stock de un producto.

![Imagen 3](3.png)

Buscamos el endpoint en Burp y lo mandamos al Repeater. En el body cambiamos la URL de stockApi por una IP de la red interna, en el puerto 8080.

Como hay 254 IPs posibles, mandamos la request a Intruder para probarlas todas cambiando solo el último octeto.

![Imagen 4](4.png)

En Positions marcamos solo el 1 del final de la IP y lo agregamos como posición con Add §.

Para armar la lista de números usamos seq en la terminal.

```bash
seq 1 254
```

Imprime los números del 1 al 254, uno por línea.

![Imagen 5](5.png)

Copiamos esa salida y la pegamos en el panel de Payloads. Intruder toma cada línea como un payload y va reemplazando la posición marcada por cada uno, así que quedan 254 payloads y 254 requests.

![Imagen 6](6.png)

Con eso apretamos Start attack. La Community avisa que el Intruder es una versión demo y que los ataques van frenados, así que hay que darle unos minutos y dejar que recorra la lista.

No anduvo de una. En el proceso se me venció la sesión, así que tuve que crear otro laboratorio, y además había escrito admine en lugar de admin.

![Imagen 7](7.png)

En los resultados de Intruder, la petición a 192.168.0.10:8080/admin es la única que devuelve 200 OK, así que esa es la IP.

![Imagen 8](8.png)

Ahora vamos al Repeater y mandamos ahí la petición de admin.

![Imagen 9](9.png)

Logramos acceder.

Ahora hacemos que el servidor de la página haga una petición al endpoint que elimina a carlos (el usuario, no al Carlos real).

![Imagen 10](10.png)

Y ya queda resuelto el laboratorio.

![Imagen 11](11.png)
