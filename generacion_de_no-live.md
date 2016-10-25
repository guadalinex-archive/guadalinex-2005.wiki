La base de la distribución será esta versión no live. Una distribución en la que todo archivo procede de un paquete.

El proceso de generación de esta versión no live se puede descomponer en dos partes claramente diferenciadas:

-   Generación de paquetes

<!-- -->

-   Generación del CD instalable

### Generación de paquetes

La estructura de paquetes y metapaquetes que da lugar a la distribución es esta:

\* gdx2005.deb

-   gdx2005-base-conf.deb

    -   gdx2005-base

        -   aplicacion1.deb

        -   aplicacion2.deb

        -   aplicacion3.deb

        -   (…)

-   gdx2005-desktop-conf.deb

    -   gdx2005-desktop

        -   aplicacion1.deb

        -   aplicacion2.deb

        -   aplicacion3.deb

        -   (…)

#### Debatir

\* ¿ Qué prefijo ponemos a los paquetes ? ¿ guadalinex2005 ? ¿ glx2005 ? ¿ gx2005 ?

### Generación del CD instalable

Dentro de esta tarea, se está trabajando en un sistema que permita generar un CD instalable de la distribución a partir del repositorio de paquetes y del instalador en su versión no live.

### Conclusiones


