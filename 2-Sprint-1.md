Para el Sprint 1 (Fecha 6/10) se decidieron cambiar algunos detalles menores (como logo e iconos), así como algunos mas complejos (como el envío de la imagen completa o la implementacion de MongoDB). La mayoría de los cambios en este sprint fueron realizados sobre backend y mobile. Se detallan a continuación: 

* Mobile: Se mejoraron aspectos mínimos (como cambio de icono de la app, pantalla de login a Auth0 mas agradable), así como cambios mas sustanciales, como el envío de la imagen completa, el envío de la ubicación de GPS con la imagen, o el feedback de la app respecto a lo que aplicación esta realizando (la imagen fue o no enviada, hubo algún error, etc).

![](https://github.com/lucaswfh/dataowldocs/blob/master/assests/img/Sprint1/DiagramMobile.jpg)

* Backend: Se implemento Auth0 sobre el backend, para que todos los movimientos deban realizarse autenticado y de forma segura. Ademas se logro implementar MongoDB justo al ya existente servidor Express+Node. De esta forma ya se pueden guardar usuarios y posts realizados. Todo el server Backend fue subido a Heroku, por lo que ya se pueden realizar envíos al mismo sin estar en la misma red.

![](https://github.com/lucaswfh/dataowldocs/blob/master/assests/img/Sprint1/DiagramBackend.jpg)

* Frontend: El frontend no fue modificado desde la muestra en el POC ya que no se creyó que fuera prioritario. Sin embargo ya se empezaron a realizar las configuraciones necesarias para poder subir el mismo a Heroku (y de esta forma sea accesible desde cualquier lugar); ademas de solucionar el problema con el CORS (lo cual creemos se va a solucionar una vez tengamos solucionado el frente de Heroku).