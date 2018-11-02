Para el Sprint 3 (Fecha 03/11) nos centramos en 2 puntos importantes que hasta el momento habíamos dejado de lado: El uso offline de la aplicación; y mejorar los aspectos visuales de la App Mobile y del Frontend en el acceso web (En particular al ingresar a cada post subido). Por ultimo, se logro resolver el issue acontecido en el Sprint 2 que hacia que la aplicación se cerrara sola (se debía a que no estaba recibiendo señal del GPS. Arreglamos este error para que no fuera un requerimiento obligatorio). Los cambios realizados fueron los siguientes (Se deja el Diagrama de Uso adeudado) :

![](https://github.com/lucaswfh/dataowldocs/blob/master/assests/img/Sprint3/CasodeUso.jpg)

* **Mobile**: Se modifico casi por completo la interfaz de la app; lo cual genero cierto problema ya que fue un punto que no tuvimos en cuenta en un principio, al realizar el diseño inicial. Debido a esto, se presentaron algunos problemas y pequeños bugs visuales que decidimos dejarlos para resolver para el próximo sprint. También se implemento lo necesario para el uso offline, de modo que si no encuentra red al momento de enviar, el post se puede guardar y enviar cuando la red este disponible.

![](https://github.com/lucaswfh/dataowldocs/blob/master/assests/img/Sprint3/DiagramMobile.jpg)

* **Backend**: En este Sprint, no se realizaron modificaciones en el Backend.

* **Frontend**: Se agregaron la tarjeta de detalles de cada post, de modo que ahora al ingresar a uno de ellos, te trae la imagen sacada, junto con la información del usuario (Nombre, foto de perfil en GMAIL) y la metadata de la foto (coordenadas). 

![](https://github.com/lucaswfh/dataowldocs/blob/master/assests/img/Sprint3/DiagramFrontend.jpg)
