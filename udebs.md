udebs
=====

La palabra udeb se lee como “micro”-deb. Este prefijo resalta el escueto tamaño de este tipo de paquetes.

Algunas de las diferencias con un .deb normal son las siguientes:

1.  No tiene porqué llevar una copia de su licencia (para ahorrar espacio)

2.  No tiene porqué cumplir con la policy de debian.

3.  etc..

Al fin y al cabo tenemos exactamente lo mismo que un .deb pero reducido al máximo de tamaño.

#### ¿Dónde puedo descargar un udeb?

En el fichero sources.list estamos acostumbrados a ver lineas tal que:

deb <a href="http://archive.ubuntu.com/ubuntu" class="uri" class="urlextern" title="http://archive.ubuntu.com/ubuntu">http://archive.ubuntu.com/ubuntu</a> breezy main

En repositorios oficiales, tambien suele haber un directorio llamado debian-installer, es aquí donde están listados los udebs. Añadiendo a nuestro sources.list la siguiente linea:

deb <a href="http://archive.ubuntu.com/ubuntu" class="uri" class="urlextern" title="http://archive.ubuntu.com/ubuntu">http://archive.ubuntu.com/ubuntu</a> breezy main/debian-installer

Y haciendo un apt-get update, ahora podremos descargar nuestros udebs. Ejecuta 'apt-cache search udeb' para ver todos los udebs que tienes disponible. Ejecuta 'apt-get install -d nombre\_del\_udeb' para descargar el udeb deseado, lo encontrarás en /var/cache/apt/archives

#### ¿Dónde están las fuentes de los udebs?

Existen paquetes fuentes “nombre\_del\_paquete”-udeb, al compilar este tipo de paquetes, sólo suelen generar .udebs

El otro caso muy común es que un paquete fuente genere .debs y .udebs. Por ejemplo:

`Package: cdebconf`

`Binary: cdebconf-slang-udeb, cdebconf, cdebconf-udeb, cdebconf-gtk-udeb, cdebconf-text-udeb, libdebconfclient0-udeb, libdebconfclient0-dev, cdebconf-newt-udeb, libdebconfclient0, cdebconf-priority`

Esto quiere decir, que al compilar el paquete cdebconf, se obtendrán todos los binarios mostrados en el campo “Binary:”

Por tanto, con la siguiente linea en nuestro sources.list:

deb-src <a href="http://archive.ubuntu.com/ubuntu" class="uri" class="urlextern" title="http://archive.ubuntu.com/ubuntu">http://archive.ubuntu.com/ubuntu</a> breezy main restricted

Podremos descargar las fuentes tanto de los .deb como los .udeb. Notese que en el caso de los binarios era necesario añadir main/debian-installer, para las fuentes NO hay que añadir dicha palabra, dentro de main se comparten las fuentes de los .deb y .udeb


