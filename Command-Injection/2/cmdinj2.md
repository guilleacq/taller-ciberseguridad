# Command Injection - 2
*Portswigger*: Lab: Blind OS command injection with time delays

https://portswigger.net/web-security/os-command-injection/lab-blind-time-delays

Guillermo Acquistapace, 13/12/2026

## Objetivo

Hay una vulnerabilidad de inyección de comandos ciega en la función de feedback, donde la aplicación mete los datos del formulario dentro de un comando del sistema. La salida no vuelve en la respuesta y tampoco hay forma de leerla desde afuera, así que la única señal es el tiempo. El objetivo es confirmar que el comando se ejecuta provocando una demora de 10 segundos en la respuesta.

## Paso a paso

Este laboratorio sabemos que es más difícil porque no vamos a recibir textualmente el feedback de cada acción que hagamos, por eso se conoce como blind injection. Estamos trabajando sin ver.

Tenemos que lograr verificar que esa inyección es posible y para eso vamos a obligar una espera de unos segundos, para ver si el servidor se quedó a hacer ese proceso en lugar de respondernos.

Entramos a la lista de productos.

![Imagen 1](1.png)

Abrimos un producto cualquiera.

![Imagen 2](2.png)

Esta vez tenemos una opción de Submit feedback, que nos lleva al formulario.

![Imagen 3](3.png)

Una vez dentro ponemos cualquier dato, con el fin de entender cómo se envía esta request.

![Imagen 4](4.png)

Buscamos esa request en el historial y la mandamos al Repeater para trabajar con ella.

![Imagen 5](5.png)

La respuesta es un 200 sin contenido, así que por acá no vamos a ver nada.

Para tener una referencia de cuánto tarda la aplicación en responder normalmente, mandamos la request sin tocar nada. Vuelve en 246 milisegundos.

![Imagen 6](6.png)

Tras varias pruebas con cada campo, verifico que el llega al comando es el email, que se manda como cuerpo del mail. Ahí armamos el payload, cerrando el comando anterior con `||` y volviendo a cerrar al final, así el destinatario del mail no se ejecuta.

```
prueba@example.com || ping -c 10 127.0.0.1 ||
```

El ping va a la dirección local porque asi no depende de si hay conexion a internet o no desde el laboratorio.

La respuesta tarda 19.517 milisegundos, casi veinte segundos. El comando se ejecutó.

![Imagen 7](7.png)

Asi dejamos el lab completado.

![Imagen 8](8.png)