Para el POC (Fecha 8/9) se decidió realizar los pasos mas básico de la aplicación, para tener una visión general de como va a ser el producto a futuro. Se realizo lo siguiente:

* Mobile: La aplicacion base de DATAOWL permite al usuario realizar una foto y enviarla al servidor backend. Para esto, es necesario estar logueado en la misma, ya que implementa el sistema Auth0 para poder habilitar el envio (de momento funciona unicamente estando conectado a Internet). La imagen que se guarda es un Thumbnail de la original, algo que se va a modificar en futuros sprints.

![](https://github.com/lucaswfh/dataowldocs/blob/master/assests/img/POC/DiagramMobile.jpg)

* Backend: El servidor backend implementado es el mas basico, de modo que sirva unicamente para propositos de testeos iniciales. A futuro, se va a implementar con MongoDB una base de datos apropiada.

![](https://github.com/lucaswfh/dataowldocs/blob/master/assests/img/POC/DiagramBackend.jpg)

* Webaccess: El frontend implementado permite acceder de forma visual al servidor Express que se esta utilizando. De esta forma, podemos ver de una forma comoda las imagenes que llegan al servidor, y (a futuro) la metadata con la que vienen acompañados (usuario que la realizo, coordenadas de GPS, etc).

![](https://github.com/lucaswfh/dataowldocs/blob/master/assests/img/POC/DiagramWebaccess.jpg)
