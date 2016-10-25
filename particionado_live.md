### Secuencia de pantallas del particionado

1.  Que se detecte si se puede autoparticionar (existe espacio suficiente sin particionar en el disco; no existe, pero existe alguna particion con espacio libre suficiente para redimensionarla y crear las particiones necesarias, etc).

    1.  Si se puede, se informa al usuario de lo que se va a hacer (de manera clara y sencilla) y se le muestra un boton de “DO IT!” <img src="https://github.com/guadalinex-archive/guadalinex-2005/wiki/media/" alt=":-P" class="icon" />

    2.  Si **no** se puede, se muestra una informacion muy escueta pero completa y clara sobre lo que debe hacer (hacer hueco en el disco, crear 3 particiones (/, /home, swap) con tamaños X, Y y Z…) y un boton para continuar, que le mostraria el Gparted empotrado.

2.  Se dice al usuario si se realizo la operacion con exito y se le dice lo que pasara a continuacion (formateo de las particiones, copia de la distro al disco, configuracion de la distro,etc) y se muestra un boton para continuar.


