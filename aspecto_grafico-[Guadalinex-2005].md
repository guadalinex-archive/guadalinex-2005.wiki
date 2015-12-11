Guadalinex ya tiene una imagen conocida, pero cada versión debe mostrar algún rasgo distintivo para que se note la evolución de la distribución y para evitar confusiones en los usuarios.

 Imágenes en la distribución 
====

|Nombre|Tamaño |Colores |Comentarios |¿List@? |
|---|---|---|---|---|
Imágenes para instalador "live" (1)| n/a | n/a | Cada imagen con sus propias características | No |
[Fondo de escritorio](https://github.com/junta-de-andalucia/guadalinex-2005/wiki/Fondo_de_escritorio-%5BGuadalinex-2005%5D)| 1600x1200 | 24bits | Las resoluciones inferiores se escalan | SI |
Página de inicio para FireFox| n/a | n/a | En formato .html | SI |
Botón rojo para apagar el equipo| n/a | n/a | No necesario: se utiliza el estándar de GNOME | SI |
Tema para GDM| n/a | n/a | n/a | No |
Configuración de colores/tema para metacity| n/a | n/a | n/a | No |
Iconos papelera, volúmenes| n/a | n/a | Opcional | No |
Imagen para arranque del sistema ([usplash](https://github.com/junta-de-andalucia/guadalinex-2005/wiki/usplash-%5BGuadalinex-2005%5D))| 1024x768 | 24bits | n/a | No |
Imagen/tema para salvapantallas| n/a | n/a | Si es imagen -> 1600x1200 (24 bits) | No |
Imágenes para uda-postinstall (2) | 1600x1200 | 24 bits | n/a | No |
[Imagen para GRUB](https://github.com/junta-de-andalucia/guadalinex-2005/wiki/Imagen_para_GRUB-%5BGuadalinex-2005%5D) (3)| 1024x768 | 14 bits | Formato .xpm | No |
[Imagen de arranque de CD](https://github.com/junta-de-andalucia/guadalinex-2005/wiki/Imagen_de_arranque_de_CD-%5BGuadalinex-2005%5D) (isolinux)| 640x480 | 16 Colores | Formato ppm (4) | No |
Arranque Gnome| ¿420x340? (5) | 24bits |Es más pequeña que el fondo | No |
 Icono de aplicación Gnome (.icon, SVG, PNG, XPM...) | Múltiple (¿32×32?) | Colores del sistema | Para el instalador en directo. ¿También para el clonador y el asistente ADSL, quizás? | No |
Página de impresión de prueba| A4 | x bits | n/a | SI |
Artwork para la "mini"| n/a | n/a | Hace falta un subconjunto de los elementos anteriores para la mini | No |
Fondo escritorio Guadalinex Mini| 800x600 | 24bits | n/a | No |
Logo XDM Guadalinex Mini| 202x266 | 24bits | Rectángulo a la derecha | No |
Fondo XDM Guadalinex Mini| 800x600 | 24bits | n/a | No |


(1) Hay que rehacer las que aparecen en el paquete "ubuntu-express-guadalinex-artwork", actualmente en el ftp del proyecto. Básicamente las imágenes que hay que crear son:

 * /usr/share/ubuntu-express/glade/pixmaps/guadalinex/logo.png
Logo corporativo del instalador Live. Aparecerá en todas las
pantallas arriba a la izquierda

 * /usr/share/ubuntu-express/glade/pixmaps/guadalinex/lockscreen_icon.png
 * /usr/share/ubuntu-express/glade/pixmaps/guadalinex/nameresolution_id.png
 * /usr/share/ubuntu-express/glade/pixmaps/guadalinex/users.png

Iconos que aparecen en la página de Información del sistema. Habría
que validarlos o crear nuevos iconos (sería mejor que se hagan nuevos). 
Particularmente el lockscreen es muy mejorable, pero no había nada mejor. 
Además está sobredimensionado.

 * /usr/share/ubuntu-express/glade/pixmaps/guadalinex/snapshot1.png
 * /usr/share/ubuntu-express/glade/pixmaps/guadalinex/snapshot2.png
 * /usr/share/ubuntu-express/glade/pixmaps/guadalinex/snapshot3.png
 * /usr/share/ubuntu-express/glade/pixmaps/guadalinex/snapshot4.png
 * /usr/share/ubuntu-express/glade/pixmaps/guadalinex/snapshot5.png
 * /usr/share/ubuntu-express/glade/pixmaps/guadalinex/snapshot6.png
 * /usr/share/ubuntu-express/glade/pixmaps/guadalinex/snapshot7.png

Snapshots que aparecen en la pantalla de instalación durante la
copia del sistema a Disco. Irán acompañadas con texto sobre cada una de
ellas conforme se va instalando el sistema.

También son necesarias unas snapshots para la Quickguide del mozembed, 
que serán iguales a las que aparecen en el paquete ubuntu-express-ubuntu-doc, 
pero con el tema de Guadalinex:

 * /usr/share/ubuntu-express/htmldocs/ubuntu/snapshot1.png
 * /usr/share/ubuntu-express/htmldocs/ubuntu/snapshot2.png
 * /usr/share/ubuntu-express/htmldocs/ubuntu/snapshot3.png
 * /usr/share/ubuntu-express/htmldocs/ubuntu/snapshot4.png
 * /usr/share/ubuntu-express/htmldocs/ubuntu/snapshot5.png

(2) Imágenes que se muestran durante la segunda parte de la instalación "no live" (parte gráfica):
http:*ws314.juntadeandalucia.es/guadalinex2005/no_live_installer/default/src/uda-postinstall/uda-postinstall-0.19/src/branding/Guadalinex/es/

(3) Normas e ideas para Grub:
http:*jaeger.morpheus.net/linux/grubsplash.html
http:*ruslug.rutgers.edu/~mcgrof/grub-images/images/

(4) Cómo generar este formato de imagen: [como_generar_imagen_rle](https://github.com/junta-de-andalucia/guadalinex-2005/wiki/como_generar_imagen_rle-%5BGuadalinex-2005%5D)

(5) Es sólo una aproximación; en una pantalla de 1280x1024 parece ocupar untercio del ancho y del alto.

 Otras imágenes 
====

  * La funda del CD/DVD
  * La carátula del CD/DVD
  * Material promocional (camisetas, alfombrillas...)


 Normas para el diseño de una identidad para Guadalinex 2005 
====
 
 * Mostrar una continuidad y evolución desde Guadalinex 2004
 * Mostrar siempre el logo y el color de la Consejería de Innovación, Ciencia y Empresa
 * Mostrar la mascota Andatuz (disponible en vectorial en el área de
descargas de la web)
 * Mostrar la leyenda "Sistema completo. No es una demostración" a modo
de sello, suficientemente visible.
 * Mostrar la URL www.guadalinex.org
 * Incluir los logos de Debian, Ubuntu y Metadistro en pequeñito
 * Incluir las instrucciones de instalación en la parte de atrás

Para la camiseta:

 * Que incluya el nombre "Guadalinex" y la url www.guadalinex.org *
 * Que incluya la mascota Andatuz
 * Que el nombre Guadalinex se integre con Andatuz (lo sostenga, lo escriba, lo diga, se lo ponga de sombrero o de cinturón, lo pasee de una correa, o algo así).
 * Que incluya el logo de la Consejería de Innovación, Ciencia y Empresa
 * Que tenga sitio para un lema como "Software Libre Made in Spain", a ser posible en pequeñito.


En ambos casos debe incluir el logo de Guadalinex que debería
evolucionar hacia un mayor protagonismo de la parte "guada".

(*) Dice nombre y no logo  con toda intención. El logo de Guadalinex es feo y deberíamos evitarlo en las camisetas.
