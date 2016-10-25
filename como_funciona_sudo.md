¿Qué es sudo?
=============

sudo es una orden que permite a los usuarios especificados en el archivo de configuración /etc/sudoers tener acceso temporal como root sobre determinadas ordenes.

-   La orden que se pretenda ejecutar como root debe de comenzar con “sudo” seguido de la orden deseada.

-   Cuando lanze la orden, antes de que se ejecute se le solicitará su contraseña de usuario. Puede lanzar otras ordenes con sudo durante un periodo de cinco minutos sin necesidad de volver a introducir la contraseña.

La orden visudo
===============

-   visudo es la orden usada para editar el fichero de configuración /etc/sudoers. No se recomienda que use otro editor para modificar los parametros de sudo.

-   visudo requiere de permisos de administración para poder ejecutarse. Es decir: “sudo visudo”

El fichero /etc/sudoers
=======================

Directrices generales
---------------------

-   El fichero /etc/sudoers tiene el siguiente formato:

``` code
    nombredeusuario/grupo  objetivo-servidordenombre = orden
```

-   Un grupo se diferencian respecto a los usuarios normales con un % al comienzo.

<!-- -->

-   El carácter \# al comienzo de una linea significa que es un comentario

<!-- -->

-   Puede tener muchos usuarios en cada linea separados por comas

<!-- -->

-   Muchas ordenes también pueden ser separados por comas. Los espacios se consideran parte de la orden.

<!-- -->

-   La palabra clave “ALL” puede significar: todos los usuarios, grupos, ordenes y servidores.

<!-- -->

-   Si se le acaba el espacio de una linea, puede escribir al final de la linea el carácter \\ y continuar en la siguiente linea.

<!-- -->

-   La palabra clave NOPASSWD le da acceso sin necesidad de introducir contraseña.

Ejemplos de ficheros sudoers
----------------------------

-   Los usuarios “aolmo”, “gcoronel” y “rmartin” tienen acceso a todas las ordenes que requieren permisos de root.

``` code
    aolmo, gcoronel, rmartin   ALL=(ALL) ALL
```

-   Los usuarios que pertenezcan al grupo “flamenco” tendrán acceso a todas las ordenes y no se les solicitará contraseña.

``` code
    %flamenco   ALL=(ALL) NOPASSWD: ALL
```

Como usar sudo
==============

-   En el siguiente ejemplo, el usuario “teo” intentará ver el contenido del fichero /etc/sudoers

``` code
    [teo@gnuisnotunix]$ more /etc/sudoers
    /etc/sudoers: Permission denied
    [teo@gnuisnotunix]$
```

-   Teo vuelve a intentarlo usando en esta ocasión “sudo” y su contraseña personal.

``` code
    [teo@gnuisnotunix]$ sudo more /etc/sudoers
    Password:
    # /etc/sudoers
    #
    # This file MUST be edited with the 'visudo' command as root.
    #
    # See the man page for details on how to write a sudoers file.
    #
    ...
    [teo@gnuisnotunix]$
```


