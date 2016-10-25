Un parche es un fichero de texto que contiene los cambios que has realizado a uno o varios ficheros. Para crear un parche necesitarás instalar las utilidades diff. El estándar 'GNU Diff Utils' es mucho más que suficiente.

INSTRUCCIONES PARA SUBVERSION
-----------------------------

En primer lugar, se debe tener una copia fresca del repositorio:

``` code
svn up -> Actualiza los ficheros
svn co http://ws314.juntadeandalucia.es/guadalinex2005 -> descarga el repositorio completo
```

Preparar un parche es fácil, diferenciaremos dos casos:

``` code
===== Crear un parche para un grupo de ficheros =====
```

``` code
 1. Realizamos todos los cambios en un grupo de ficheros contenidos en el repositorio de subversion, una vez guardados todos los ficheros, nos desplazamos a un directorio que contenga a todos los ficheros modificados y siga estando dentro del arbol de subversion. 
 2. Ejecutamos la orden 'svn update'. Esto actualizará tu copia de trabajo con los últimos cambios del repositorio. Estos ficheros son los más "frescos", los últimos que han utilizado los desarrolladores. Llegados a este punto, aquí podemos hacer todas las modificaciones que posteriormente mandaremos en forma de parche.
 3. Ejecutamos 'svn status'. Este comando nos mostrará el estado de los ficheros, hay que comprobar que todos los conflictos están resueltos.
 4. Ejecutamos la orden 'svn diff > nombredelparche.txt'
```

Hemos creado el parche “nombredelparche.txt”, el cual contiene las diferencias entre nuestra copia local de trabajo y la última revisión del repositorio.

``` code
===== Crear un parche para un fichero específico =====
```

``` code
 1. Nos desplazamos al directorio de trabajo que contiene el fichero que vamos a modificar.
 2. Ejecutamos 'svn update nombredefichero". Esta orden actualizará el fichero a la última revisión. Llegados a este punto, realizamos todos los cambios al fichero.
 3. Ejecutamos 'svn diff nombredefichero > nombredefichero.diff'
```

Hemos creado el parche “nombredefichero.diff”, el cual contiene las diferencias entre nuestro fichero local y la última revisión del subversion.

MÁS ALLÁ DEL SUBVERSION
-----------------------

No siempre trabajarás sobre una copia del subversion para estos casos se utiliza “diff -u”:

diff -u Archivo1 Archivo2 &gt; parche

El parche generado es el que hay que aplicar a Archivo1 para que quede como Archivo2

También pueden pasarse como argumentos directorios:

diff -u Directorio1 Directorio2 &gt; parche

El parche aplicado en Directorio1 lo dejará como Directorio2


