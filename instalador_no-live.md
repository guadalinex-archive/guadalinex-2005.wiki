La teoría
---------

### Introducción

El instalador de Guadalinex2005 será un instalador sencillo, bien integrado con el sistema Debian y compatible con Ubuntu. Hasta ahora, ninguna de las versiones de Guadalinex ha tenido una instalación al estilo *clásico* de las distribuciones Linux, mediante la instalación individual paquetes de software (en Debian, formato .deb). Por el contrario, se hacía una <a href="./instalador_live" class="wikilink1" title="instalador_live">instalación Live</a> en la que se realiza una copia directa a nivel de sistema de ficheros, con sus ventajas y sus inconvenientes.

En la versión 2005 de Guadalinex, se ofrecerá a los usuarios la posibilidad *No Live* o clásica. Aunque se realice una instalación clásica basada en paquetes, el resultado deberá ser idéntico a la <a href="./instalador_live" class="wikilink1" title="instalador_live">instalación Live</a>. Es importante además, coordinar los dos tipos de instalaciones, para hacer las mismas preguntas y que el resultado de la instalación sea la misma.

El instalador no live estará basado en el instalador de Ubuntu (versión Breezy), basado a su vez en código del nuevo instalador de Debian (aka <a href="http://www.debian.org/devel/debian-installer/" class="urlextern" title="http://www.debian.org/devel/debian-installer/">Debian Installer</a>) que se ha utilizado en Debian Sarge.

### Precondiciones

*(Condiciones que han de darse antes de usar el instalador)*

-   El ordenador ha de tener soporte para arranque desde CD o USB dongle.

-   Tener espacio en disco suficinte, particionado previamente o no.

### Postcondiciones

*(Condiciones que han de darse después de usar el instalador)*

-   Disco particionado con una partición para la distribución y una para la *swap* (partición de intercambio), como mínimo.

-   Partición de la distribución formateada (*/target*)

-   Instalación de los contenidos de los paquetes en */target*

-   Hardware configurado.

-   Un usuario creado.

-   Idioma, teclado, red y nombre de la máquina configurados de forma automática.

-   Detectados otros sistemas operativos existentes y añadidos al *Grub* y al *fstab*.

### Puntos a destacar

-   Se configurará todo lo posible en el fichero de (*preseed*) toda o parte de la información necesaria para la instalación.

-   Si la información de un diálogo está preconfigurada (*preseed*), no se mostrará ese diálogo.

-   Ha de ser posible instalar el *HOME* en una partición aparte.

-   La opción predeterminada para el particionado debe ser el particionado automático. (Estamos probando el asistente para particionado inteligente de la Junta).

-   Se ha de poder redimensionar una partición, con espacio suficiente, si no hay espacio sin particionar disponible en el disco.

### Secuencia

Para conocer con mayor profundidad la secuencia de instalación, visita <a href="./secuencia_instalacion_no-live" class="wikilink1" title="secuencia_instalacion_no-live">secuencia_instalacion_no-live</a>

1.  Mensaje inicial

2.  Bienvenida

3.  Particionado

4.  Instalación del sistema base

5.  Grub

6.  Fin de primera fase

7.  Reinicio

8.  Instalación de paquetes

9.  Información del sistema

10. Primer inicio: Asistente de configuración de red

### Debatir

1.  Partición de */home* separada (¿solo en modo experto?).

2.  Las selecciones de la instalación se guardan siempre en la base de datos de debconf, ¿es necesario decirle al usuario que están ahí?.

3.  Posibilidad de añadir módulos en tiempo real a través de disco flexible o USB.

4.  Limitaciones en la longitud del nombre de usuario, de la contraseña y del nombre del equipo. (Provisionalmente: nombre de usuario entre 3 y 24 carateres; contraseña entre 4 y 16 caracteres; nombre del computador entre 3 y 18 caracteres).

(el debate se desarrolla en las <a href="./listas_de_distribucion" class="wikilink1" title="listas_de_distribucion">Listas de Distribución</a>)

La práctica
-----------

### Documentación de Debian Installer

La <a href="http://d-i.alioth.debian.org/svn/debian-installer/installer/doc/devel/" class="urlextern" title="http://d-i.alioth.debian.org/svn/debian-installer/installer/doc/devel/">documentación</a> de Debian Installer existe, aunque esté un poco escondida.

-   <a href="http://d-i.alioth.debian.org/svn/debian-installer/installer/doc/devel/design.txt" class="urlextern" title="http://d-i.alioth.debian.org/svn/debian-installer/installer/doc/devel/design.txt">Diseño</a> del instalador

-   Información sobre los <a href="http://d-i.alioth.debian.org/svn/debian-installer/installer/doc/devel/modules.txt" class="urlextern" title="http://d-i.alioth.debian.org/svn/debian-installer/installer/doc/devel/modules.txt">módulos</a> y los nuevos scripts de control.

-   <a href="http://d-i.alioth.debian.org/svn/debian-installer/installer/doc/devel/" class="urlextern" title="http://d-i.alioth.debian.org/svn/debian-installer/installer/doc/devel/">Etcétera</a>…

### Obtener Debian Installer

Voy a explicar (Carlos) cómo bajar las fuentes de los udebs:

-   Añadir las siguientes lineas al sources.list:

``` file
deb http://archive.ubuntu.com/ubuntu breezy main universe
deb http://archive.ubuntu.com/ubuntu breezy main/debian-installer
deb-src http://es.archive.ubuntu.com/ubuntu breezy main restricted
```

-   `apt-get update`

<!-- -->

-   Ejecutar `./download-sources.sh udebs_sources`

El script descargará todas las fuentes de los paquetes contenidos en la lista *udebs\_sources* creando un directorio *src*/ donde se descargarán todas las fuentes.

##### download-sources.sh

``` code
#!/bin/sh
# Important: you need the package dpkg-dev installed in your system
 
[ "$1" == "" ] && echo "Usage:" && echo "download-sources.sh file_containing_packages_to_download" && exit
 
[ -d src ] || mkdir src
 
for pkg_src in $(cat $1)
do
    if [ "$pkg_src" == "linux-source-2.6.12" ]; then
        echo "Ignoring linux-source-2.6.12..."
    else
        [ -d src/$pkg_src ] || mkdir -p src/$pkg_src
        cd src/$pkg_src
        apt-get source $pkg_src
        cd ../..
    fi
done
```

##### udebs\_sources

``` file
anna
archive-copier
base-config
baseconfig-udeb
base-installer
bogl
brltty
bterm-unifont
busybox-cvs
casper
cdebconf
cdrom-checker
cdrom-detect
cdrom-retriever
choose-mirror
console-data
ddetect
debian-installer-utils
debootstrap
devmapper
dhcp
e2fsprogs
eject
evms
fbset
floppy-retriever
fribidi
glibc
gnupg
grepmap
grub-installer
hdparm
hotplug
installation-report
iso-codes
iso-scan
jfsutils
kbd-chooser
kickseed
libdebian-installer
libusb
lilo-installer
linux-ntfs
linux-source-2.6.12
localechooser
lowmem
lsb-release
lvm2
lvmcfg
main-menu
mdadm
mdcfg
mii-diag
module-init-tools
mountfloppy
multiseat
nano
netcfg
net-retriever
nobootloader
openssh
openssl
os-prober
partconf
parted
partman
partman-auto
partman-auto-lvm
partman-basicfilesystems
partman-basicmethods
partman-ext3
partman-jfs
partman-lvm
partman-md
partman-partitioning
partman-reiserfs
partman-target
partman-xfs
pciutils
pcmcia-cs
ppp
prebaseconfig
preseed
progsreiserfs
reiserfsprogs
rescue
rootskel
shadow
slang
ubuntu-keyring
udev
udpkg
usb-discover
usbutils
util-linux
wireless-tools
xfsprogs
zlib
```


