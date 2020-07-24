Bienvenido a Guatemala_App wiki!

# Integracion de endpoints realizado en laravel en el codigo del App de Ionic

Se recomienda crear un provider con el comando siguiente

> ionic generate provider <nombre>

En este caso particular se crea con el nombre de app lo cual da como resultado un archivo llamado app.services.ts.

Dentro de este archivo se recomienda colocar una variable con el path o url a nuestro endpoint, la base del mismo para que se facilite la modificacion y cambio de ambiente, por ejempolo

> const path = 'http://guatemala-api.com';

Luego se procede ala creacion de los metodos en si que haran las peticiones a nuestros endpoints en este caso particual solo consumimos 3 endpoints, ademas de estos se crean metodos que seran utiles dentro de toda la aplicacion como un metodo para almacenar en local storage informacion que debe persistir junto con el app como los datos de usuario, etc. Metodos creados:

* loginUser(usuario, password)
* promotionsList(per_page, current_page, userData)
* promotionById(promotion_id, userData)

## Autenticacion

La autenticacion en este caso se realizo con laravel passport el cual nos brinda un Bearer token para validar si un usuario a iniciado sesion.

La integracion en nuestra aplicacion se realiza agregando un header a nuestra peticion, de la siguiente manera

`headers.append('Authorization', 'Bearer '+userData['token']);`

## Respuesta en los metodos

La respuesta en lo metodos se realiza en el archivo typescript de la ventana donde se necesitara, por ejemplo:

`this.ds.promotionsList(this.per_page, this.current_page, userData).subscribe((resBus) => {
 //logica a realizar con la respuesta del metodo
});`

Lo cual nos permite realizar las acciones necesarias para desplegar nuestro contendio en pantalla.