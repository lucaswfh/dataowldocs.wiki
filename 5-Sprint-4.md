Para el Sprint 4 (Fecha 17/11) realizamos una gran mayoría de modificaciones que dejo la aplicación en un punto bastante mas cercano al deseado inicialmente. Mobile y Webaccess fueron las 2 áreas mas modificadas, aunque el sector de backend también recibió algunos cambios para que la aplicación quedara mejor construida (entre ellos, la implementacion del listado de plantas en backend -y que el mismo sea accedido desde Mobile y Webaccess-, a solicitud del ultimo issue)

* **Mobile**: La aplicación ahora muestra un listado con los post realizados hasta el momento. Se implementaron varios cambios en la interfaz mobile, como por ejemplo la forma de ver cada post (ahora muestra un slide de las fotos sacadas en el mismo). También se implemento la función de sacar múltiples fotos por post (el cual hasta el momento estaba hecho con una sola por post) y el delete de post para eliminarlo de la lista. Por ultimo se arreglaron algunos bugs encontrados a lo largo del sprint, relacionados al GPS y al acceso interno del celular.

![](https://github.com/lucaswfh/dataowldocs/blob/master/assests/img/Sprint4/DiagramMobile.jpg)

* **Backend**: Desde el lado de backend se soluciono un nuevo issue de CORS que se presento a mitad del sprint. Se agrego al backend el listado de plantas, desde donde tanto la app Mobile, como el acceso Web traen la información. Se modificaron levemente la estructura de las tablas; y los métodos necesarios para hacer un AB de plantas y usuarios administradores desde el Frontend.

![](https://github.com/lucaswfh/dataowldocs/blob/master/assests/img/Sprint4/DiagramBackend.jpg)

* **Frontend**: En el Webaccess se implemento la autenticación de Auth0, de modo que los chequeos de post deban realizarse estando logueado. Ademas, podrán acceder al área de "Admin Section", donde podrán dar de alta y baja las plantas en la BD y los usuarios Admin. También se modifico bastante la interfaz web: ahora los Posts están separados según si ya fueron chequeados por un técnico o aun falta esta verificación. Cada área de estas presenta un carousel de 3 items, el cual se puede ir moviendo para ver los Post que van llegando. Cada Post puede ser actualizado (Update) y chequeado (Done); o eliminado (Delete).

![](https://github.com/lucaswfh/dataowldocs/blob/master/assests/img/Sprint4/DiagramFrontend.jpg)