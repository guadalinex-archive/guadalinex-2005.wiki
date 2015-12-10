 Clonador en red 
===

El clonador en red consiste en un sistema para hacer instalaciones masivas en una red local, utilizando un servidor que distribuye Guadalinex a sus clientes y costa de 2 partes:

**Servidor**: Live CD o sistema instalado con una imagen de la distro a clonar, un servidor dhcp y un servidor de archivos (ftp, nfs, etc).
**Cliente**: MiniCD Live preconfigurado con los datos de particionado y del usuario que obtiene por red la imagen a clonar y la clona mediante el *Instalador Live*.

**Nota previa**:Un programa en el servidor o cualquier otro equipo genera la mini-iso después de preguntar por el esquema de particionado y los datos de instalación (nombre de usuario, pass, etc).
Esta mini-iso contiene un gestor de arranque (probablemente Grub o isolinux), un kernel (el mismo de la distro) y un initramfs con:
  * Los drivers necesarios para encontrar el disco a instalar
  * Los drivers necesarios para hacer arrancar el dispositivos de red
  * Los programas y librerías necesarias para particionar y formatear el disco
  * Los programas y librerías para detectar la red y para copiar al disco la imagen de la distro desde un servidor


 Proceso 
====
  - Se genera la mini-iso.
  - Se pone a la escucha el dhcp y el servidor de ficheros en el server.
  - Se carga el contenido de la mini-iso en los clientes(se puede sacar el CD despues de cargarse el contenido).
  - El cliente arranca y se monta su mini-sistema live local,
  - detecta el disco, lo particiona, formatea y monta (o activa en el caso de la swap),
  - detecta la red  y copia desde el servidor la imagen hasta la particion principal del disco,
  - monta la imagen y lo pone como raiz del sistema (previos cambios con unionfs y demas),
  - arranca los servicios basicos de deteccion y configuracion de hardware de la distro,
  - arranca el *Instalador Live* en modo clonacion por red, que copia la distro al disco y deja todo configurado,
  - borra la imagen de la particion principal,
  - desmonta todo y reinicia.


 Observaciones 
====
  * Se podría bajar la iso desde el servidor con multicast, pero habría que tener en cuenta lo siguiente:
   * Si hay elementos dividiendo la red, harían falta enrutadores multicast.
   * El servidor debe esperar a que todos los clientes esten listos para recibir ya que se mandan todos paquetes de red a la vez a todos los clientes.
   * A consecuencia de ésto, habria que implementar un programa que vigile las conexiones entrantes al servidor y que de al administrador la posibilidad de empezar a transmitior cuando este lo desee (normalmente cuando crea que todos se han conectado).


 Limitaciones de esta versión 
====
  * 1 sólo disco en el cliente (en cualquier caso se usaría el primer disco encontrado)
  * Arranque de los clientes desde CD
  * Usa el disco completo
  * Debe tener un disco duro de al menos 4 Gb


 Debatir 
====

(añadir las cuestiones a debatir en las [Listas de Distribución](https://github.com/junta-de-andalucia/guadalinex-2005/wiki/listas_de_distribucion-%5BGuadalinex-2005%5D))

 Conclusiones 
====

