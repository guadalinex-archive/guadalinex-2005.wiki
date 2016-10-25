Guadalinex ya tiene una imagen conocida, pero cada versión debe mostrar algún rasgo distintivo para que se note la evolución de la distribución y para evitar confusiones en los usuarios.

#### Imágenes en la distribución

| Nombre                                                                                                                          | Tamaño             | Colores             | Comentarios                                                                           | ¿List@? |
|---------------------------------------------------------------------------------------------------------------------------------|--------------------|---------------------|---------------------------------------------------------------------------------------|---------|
| Imágenes para instalador “live” (1)                                                                                             | n/a                | n/a                 | Cada imagen con sus propias características                                           | No      |
| <a href="./fondo_de_escritorio" class="wikilink1" title="fondo_de_escritorio">Fondo de escritorio</a>                           | 1600×1200          | 24bits              | Las resoluciones inferiores se escalan                                                | SI      |
| Página de inicio para FireFox                                                                                                   | n/a                | n/a                 | En formato .html                                                                      | SI      |
| Botón rojo para apagar el equipo                                                                                                | n/a                | n/a                 | No necesario: se utiliza el estándar de GNOME                                         | SI      |
| Tema para GDM                                                                                                                   | n/a                | n/a                 | n/a                                                                                   | No      |
| Configuración de colores/tema para metacity                                                                                     | n/a                | n/a                 | n/a                                                                                   | No      |
| Iconos papelera, volúmenes                                                                                                      | n/a                | n/a                 | Opcional                                                                              | No      |
| Imagen para arranque del sistema (<a href="./usplash" class="wikilink1" title="usplash">usplash</a>)                            | 1024×768           | 24bits              | n/a                                                                                   | No      |
| Imagen/tema para salvapantallas                                                                                                 | n/a                | n/a                 | Si es imagen → 1600×1200 (24 bits)                                                    | No      |
| Imágenes para uda-postinstall (2)                                                                                               | 1600×1200          | 24 bits             | n/a                                                                                   | No      |
| <a href="./imagen_para_grub" class="wikilink1" title="imagen_para_grub">Imagen para GRUB</a> (3)                                | 1024×768           | 14 bits             | Formato .xpm                                                                          | No      |
| <a href="./imagen_de_arranque_de_cd" class="wikilink1" title="imagen_de_arranque_de_cd">Imagen de arranque de CD</a> (isolinux) | 640×480            | 16 Colores          | Formato ppm (4)                                                                       | No      |
| Arranque Gnome                                                                                                                  | ¿420×340? (5)      | 24bits              | Es más pequeña que el fondo                                                           | No      |
| Icono de aplicación Gnome (.icon, SVG, PNG, XPM…)                                                                               | Múltiple (¿32×32?) | Colores del sistema | Para el instalador en directo. ¿También para el clonador y el asistente ADSL, quizás? | No      |
| Página de impresión de prueba                                                                                                   | A4                 | x bits              | n/a                                                                                   | SI      |
| Artwork para la “mini”                                                                                                          | n/a                | n/a                 | Hace falta un subconjunto de los elementos anteriores para la mini                    | No      |
| Fondo escritorio Guadalinex Mini                                                                                                | 800×600            | 24bits              | n/a                                                                                   | No      |
| Logo XDM Guadalinex Mini                                                                                                        | 202×266            | 24bits              | Rectángulo a la derecha                                                               | No      |
| Fondo XDM Guadalinex Mini                                                                                                       | 800×600            | 24bits              | n/a                                                                                   | No      |

(1) Hay que rehacer las que aparecen en el paquete “ubuntu-express-guadalinex-artwork”, actualmente en el ftp del proyecto. Básicamente las imágenes que hay que crear son:

-   /usr/share/ubuntu-express/glade/pixmaps/guadalinex/logo.png

Logo corporativo del instalador Live. Aparecerá en todas las pantallas arriba a la izquierda

-   /usr/share/ubuntu-express/glade/pixmaps/guadalinex/lockscreen\_icon.png

-   /usr/share/ubuntu-express/glade/pixmaps/guadalinex/nameresolution\_id.png

-   /usr/share/ubuntu-express/glade/pixmaps/guadalinex/users.png

Iconos que aparecen en la página de Información del sistema. Habría que validarlos o crear nuevos iconos (sería mejor que se hagan nuevos). Particularmente el lockscreen es muy mejorable, pero no había nada mejor. Además está sobredimensionado.

-   /usr/share/ubuntu-express/glade/pixmaps/guadalinex/snapshot1.png

-   /usr/share/ubuntu-express/glade/pixmaps/guadalinex/snapshot2.png

-   /usr/share/ubuntu-express/glade/pixmaps/guadalinex/snapshot3.png

-   /usr/share/ubuntu-express/glade/pixmaps/guadalinex/snapshot4.png

-   /usr/share/ubuntu-express/glade/pixmaps/guadalinex/snapshot5.png

-   /usr/share/ubuntu-express/glade/pixmaps/guadalinex/snapshot6.png

-   /usr/share/ubuntu-express/glade/pixmaps/guadalinex/snapshot7.png

Snapshots que aparecen en la pantalla de instalación durante la copia del sistema a Disco. Irán acompañadas con texto sobre cada una de ellas conforme se va instalando el sistema.

También son necesarias unas snapshots para la Quickguide del mozembed, que serán iguales a las que aparecen en el paquete ubuntu-express-ubuntu-doc, pero con el tema de Guadalinex:

-   /usr/share/ubuntu-express/htmldocs/ubuntu/snapshot1.png

-   /usr/share/ubuntu-express/htmldocs/ubuntu/snapshot2.png

-   /usr/share/ubuntu-express/htmldocs/ubuntu/snapshot3.png

-   /usr/share/ubuntu-express/htmldocs/ubuntu/snapshot4.png

-   /usr/share/ubuntu-express/htmldocs/ubuntu/snapshot5.png

(2) Imágenes que se muestran durante la segunda parte de la instalación “no live” (parte gráfica): <a href="http://ws314.juntadeandalucia.es/guadalinex2005/no_live_installer/default/src/uda-postinstall/uda-postinstall-0.19/src/branding/Guadalinex/es/" class="uri" class="urlextern" title="http://ws314.juntadeandalucia.es/guadalinex2005/no_live_installer/default/src/uda-postinstall/uda-postinstall-0.19/src/branding/Guadalinex/es/">http://ws314.juntadeandalucia.es/guadalinex2005/no_live_installer/default/src/uda-postinstall/uda-postinstall-0.19/src/branding/Guadalinex/es/</a>

(3) Normas e ideas para Grub: <a href="http://jaeger.morpheus.net/linux/grubsplash.html" class="uri" class="urlextern" title="http://jaeger.morpheus.net/linux/grubsplash.html">http://jaeger.morpheus.net/linux/grubsplash.html</a> <a href="http://ruslug.rutgers.edu/~mcgrof/grub-images/images/" class="uri" class="urlextern" title="http://ruslug.rutgers.edu/~mcgrof/grub-images/images/">http://ruslug.rutgers.edu/~mcgrof/grub-images/images/</a>

(4) Cómo generar este formato de imagen: <a href="./como_generar_imagen_rle" class="wikilink1" title="como_generar_imagen_rle">como_generar_imagen_rle</a>

(5) Es sólo una aproximación; en una pantalla de 1280×1024 parece ocupar untercio del ancho y del alto.

#### Otras imágenes

-   La funda del CD/DVD

-   La carátula del CD/DVD

-   Material promocional (camisetas, alfombrillas…)

#### Normas para el diseño de una identidad para Guadalinex 2005

-   Mostrar una continuidad y evolución desde Guadalinex 2004

-   Mostrar siempre el logo y el color de la Consejería de Innovación, Ciencia y Empresa

-   Mostrar la mascota Andatuz (disponible en vectorial en el área de

descargas de la web)

-   Mostrar la leyenda “Sistema completo. No es una demostración” a modo

de sello, suficientemente visible.

-   Mostrar la URL <a href="http://www.guadalinex.org" class="urlextern" title="http://www.guadalinex.org">www.guadalinex.org</a>

-   Incluir los logos de Debian, Ubuntu y Metadistro en pequeñito

-   Incluir las instrucciones de instalación en la parte de atrás

Para la camiseta:

-   Que incluya el nombre “Guadalinex” y la url <a href="http://www.guadalinex.org" class="urlextern" title="http://www.guadalinex.org">www.guadalinex.org</a> \*

-   Que incluya la mascota Andatuz

-   Que el nombre Guadalinex se integre con Andatuz (lo sostenga, lo escriba, lo diga, se lo ponga de sombrero o de cinturón, lo pasee de una correa, o algo así).

-   Que incluya el logo de la Consejería de Innovación, Ciencia y Empresa

-   Que tenga sitio para un lema como “Software Libre Made in Spain”, a ser posible en pequeñito.

En ambos casos debe incluir el logo de Guadalinex que debería evolucionar hacia un mayor protagonismo de la parte “guada”.

(\*) Dice nombre y no logo con toda intención. El logo de Guadalinex es feo y deberíamos evitarlo en las camisetas.


