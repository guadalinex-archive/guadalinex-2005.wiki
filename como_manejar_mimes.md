Cómo cambiar el manejo de tipos MIME en Gnome
=============================================

Extraído y traducido de <a href="http://forums.fedoraforum.org/archive/index.php/t-26875.html" class="urlextern" title="http://forums.fedoraforum.org/archive/index.php/t-26875.html">How-To: Mime Types and file associations with FC3 - Gnome 2.8</a>

Este documento explica brevemente qué ficheros hay que modificar para cambiar el manejo de tipos MIME en Gnome. Todos los ficheros siguientes tienen que ser editados como root.

-   `/usr/share/applications/defaults.list`

Este fichero contiene las aplicaciones que responderán a un doble click. Todos los tipos MIME apuntarán a un fichero “desltop”.

-   `/usr/share/applications/[application_name].desktop`

Este es el fichero al que apuntará `defaults.list`. Una de las cosas más importantes de este fichero es la entrada `“MimeType=”`.

-   `/usr/share/applications/mimeinfo.cache`

Contiene información en forma similar a la del fichero `defaults.list` en el mismo directorio. Este fichero contiene **todas** las asociaciones de un tipo MIME. No es necesario un orden especial de los ficheros “desktop”.

-   /usr/share/mime (directorio)

Este directorio contiene varias informaciones. Los subdirectorios -excluyendo los paquetes- contienen información sobre los tipos MIME dados. Notará que ya existen muchos tipos MIME ahí.

-   /usr/share/mime/globs

Este fichero contiene las extensiones de fichero, asociadas a los tipos MIME (se autogenera con update-mime-database).

#### Ejemplo: mplayer debe ejecutarse con un doble click sobre un WMV

He desinstalado Xine y Totem, porque sólo uso MPlayer. Después de instalarlos, observo el desastre: anteriormente, Totem era el reproductor por defecto. Y ahora no había… ¡nada!

##### Crear el fichero "desktop"

Si no existe todavía, cree el fichero `/usr/share/applications/mplayer.desktop` así:

``` file
[Desktop Entry]
Name=Movie Player
Comment=Play multimedia files and media
Icon=mplayer.xpm
Exec=gmplayer %f
Terminal=false
MimeType=video/mpeg;video/x-msvideo;video/quicktime;video/x-ms-asf;video/x-ms-wmv
Type=Application
Categories=Application;AudioVideo;
Encoding=UTF-8
```

Los tipos MIME para `asf` y `wmv` ya existen y están almacenados en la base de datos de tipos MIME (`/usr/share/mime/packages/freedesktop.org.xml`)

##### Modificar ''defaults.list''

Este fichero iniciará nuestra aplicación **por defecto**. Contiene **solo un** fichero “desktop” para **cada** tipo MIME:

``` file
video/x-ms-asf=mplayer.desktop
video/x-ms-wmv=mplayer.desktop
```

##### Modificar ''mimeinfo.cache''

Para que tenga efecto como aplicación por defecto con el doble click, necesitamos modificar también `mimeinfo.cache`:

``` file
video/x-ms-asf=mplayer.desktop
video/x-ms-wmv=mplayer.desktop
```

Este fichero puede usar **más de un** fichero “desktop”. Si quiere poder manejar, por ejemplo, los ficheros `wmv` con distintos reproductores, es aceptable una línea así:

``` file
video/x-ms-wmv=mplayer.desktop;realplay.desktop
```

Esto cambiará el menú del botón derecho e insertará el reproductor Helix, aunque el MPlayer se mantenga como reproductor por defecto (el que se abre con un doble click).

Tras las modificaciones, salga de Gnome y vuelva a entrar.


