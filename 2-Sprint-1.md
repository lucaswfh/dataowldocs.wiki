Para el Sprint 1 (Fecha 6/10) se decidieron cambiar algunos detalles menores (como logo e iconos), asi como algunos mas complejos (como el envio de la imagen completa o la implementacion de MongoDB). La mayoria de los cambios en este sprint fueron realizados sobre backend y mobile. Se detallan a continuacion: 

* Mobile: Se mejoraron aspectos minimos (como cambio de icono de la app, pantalla de login a Auth0 mas agradable), asi como cambios mas sustanciales, como el envio de la imagen completa, el envio de la ubicacion de GPS con la imagen, o el feedback de la app respecto a lo que aplicacion esta realizando (la imagen fue o no enviada, hubo algun error, etc).

![](https://github.com/lucaswfh/dataowldocs/blob/master/assests/img/Sprint1/DiagramMobile.jpg)

* Backend: Se implemento Auth0 sobre el backend, para que todos los movimientos deban realizarse autenticado y de forma segura. Ademas se logro implementar MongoDB justo al ya existente servidor Express+Node. De esta forma ya se pueden guardar usuarios y posts realizados. Todo el server Backend fue subido a Heroku, por lo que ya se pueden realizar envios al mismo sin estar en la misma red.

![](https://github.com/lucaswfh/dataowldocs/blob/master/assests/img/Sprint1/DiagramBackend.jpg)

* Frontend: El frontend no fue modificado desde la muestra en el POC ya que no se creyo que fuera prioritario. Sin embargo ya se empezaron a realizar las configuraciones necesarias para poder subir el mismo a Heroku (y de esta forma sea accesible desde cualquier lugar); ademas de solucionar el problema con el CORS (lo cual creemos se va a solucionar una vez tengamos solucionado el frente de Heroku.