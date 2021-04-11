# Fragmentos relevantes de la consigna

>La aplicación móvil requiere que los postores se encuentren registrados y se identifiquen antes de su participación. (Y QUE LA SUBASTA COINCIDA CON SU CATEGORIA)

>El usuario determina una cantidad (debe ser mayor a la mejor oferta hasta el momento) y puja en la subasta pasando a ser esta la mayor hasta que aparezca una mejor. Si nadie puja con un valor más alto, el usuario de la última puja pasa a ser el nuevo dueño de la pieza y se registra la venta del objeto con el medio de pago seleccionado y los datos del usuario.  

>El monto de la puja nunca puede ser menor al 1% del valor del valor base del bien, y excepto en las subastas del categorías oro y platino, el valor del pujo no puede exceder el 20% del valor actual (el del último pujo). Ejemplo: un bien tiene un valor base de 100, por lo que el pujo mínimo será siempre de 1 peso. Si en un momento el valor del bien fuera de 140, el valor máximo del pujo sería de 28. Nuestra app debe controlar esto.

>De cada subasta se deben guardar todos los pujes realizados por cada usuario, respetando el orden de estos. Se debe garantizar que los usuarios están seguros de los pujes realizados, por lo que cuando un usuario hace un puje la aplicación no debe permitir otro hasta haber recibido la confirmación por parte del sistema que la transacción fue realizada con éxito.


# Pasos

1.	 El usuario ingresa a la aplicación creando una cuenta (CU: Crear cuenta) o se loguea con su usuario (CU: Ingresar usuario) en caso de tenerlo.
2.	En el menú principal el usuario que se encuentra registrado y con un ID de la subasta (CU: registrarse en subasta) presionará el botón “Mis subastas”
3.	Le aparecerán por pantalla las distintas subastas en las que esté registrado y podrá presionar sobre la que desee para ingresar en ella siempre y cuando sea dentro de el/los día/s y horario/s establecido/s.
4.	Al presionar sobre una subasta la aplicación lo llevará a una pantalla en la cual tendrá 2 botones: “Participar en subasta” o “Ver Online”
5.	El usuario presionará en “Participar”
6.	La aplicación le mostrará a través de una foto el artículo que se está subastando con su precio actual, tiempo restante, historial de ofertantes con sus respectivas ofertas y el botón “Ofertar”.
7.	El sistema mostrará un modal con la oferta mínima(+1% del base aplicado al precio actual) y máxima (+20% del precio actual) posible para el usuario
8.	El usuario ingresara el valor que desea ofertar y presionara el botón “Pujar”
9.	El sistema actualizará mostrará el mensaje de que y oferta se realizó de manera correcta y el precio actual; pudiendo volver al menú del artículo.
9.	Finalizado el tiempo desde la ultima oferta, se le notificará al usuario que ganó el producto pujado.

### Pantallas
1.	Acceso
2.	Ingresar
3.	Menu Principal
4.	Listado de MisSubastas
5.	Participar/ver
6.	Subasta
7.	Pujar
8.	Pujado
9.	Historial de Pujas

### Backend



### Diagrama de secuencia
