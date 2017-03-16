### Ejecutar el proyecto:
* node --harmony index.js
* node start;  (si el script start esta declarado en el el package.json)

### iniciar proyecto nuevo:
* npm init –f
* descripción -> genera un package.json.

###  Instalación koa:
* npm install –save koa@next

### Instalación koa-loger:
* npm install --save koa-logger
* descripción -> librería de logger propia de koa, que nos muestra por consola
información sobre la request que entra e información de cuando se responde.


### Instalación bunyan
* npm install --save bunyan
 * descripción -> nos permite escribir logs en diferentes niveles (debug, info, warn, error, etc).
### Router 
* npm install --save koa-router@next koa-body@2
 * descripción-> librería que nos permite enrutar las peticiones que entran en nuestro servidor
utilizando el path y el método de la petición (nos permite de una manera muy sencilla definir urls y definir el método javaScript que servirá cada petición).

### koa-mount:
 * npm install --save koa-mount@next
 * descripción ->Esta librería nos permite añadir un prefijo a
todos nuestras rutas de una manera muy sencilla y por tanto añadir la versión en nuestro
path.  

### Validaciones:
 * npm install --save koa-validate
 * descripción -> librería que nos va a facilitar la vida con las validaciones de la
información que envía el cliente en las peticiones que hace (tenemos disponibles
una serie de métodos que nos permiten validar partes de la request como son el body,
parámetros, query params, etc).
### Templates:
 * npm install --save koa-views@next ejs
 * descripción-> permite renderizar html.

### Sesion:
 * npm install --save koa-convert koa-generic-session koa-generic-session-file
 * descripción-> koa nos permite gestionar sesiones por cliente. Estas
sesiones se crean gracias a las cookies. Cada vez que un usuario hace una petición a un
servidor con sesiones, el servidor setea una cookie en la respuesta con un id único para ese
cliente. Despues esa cookie es enviada por el browser cada vez que el usuario vuelve ha
hacer una petición al servidor
* Anotacion ---> La librería koa-genericsession aun no ha sido portada a koa2 por tanto tenemos que utilizar koa-convert para utilizar librerías de koa1 en koa2

### Instalación koa-loger:
* npm install --save mongoose
* descripción -> ORM (Object Relational Mapping) de MongoDB para nodejs. Nos permite
definir esquemas de los objetos de una colección. El esquema es la definición de la estructura de un documento en la colección.

### Anotaciones:
* --save: sobre npm guarda en el pakcage.json la instalación de la librería.