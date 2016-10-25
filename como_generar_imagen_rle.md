Cómo generar una imagen rle
===========================

Este tipo de imagenes se usan en isolinux/syslinux para mostrar una pantalla gráfica nada mas iniciar.

El procedimiento a seguir:

1.  Instalar el paquete syslinux.

2.  Editar con gimp la imagen deseada.

3.  Redimensionar la imagen a uno de los siguientes tamaños:

    -   640 x 480 La imagen ocupará practicamente toda la pantalla.

    -   640 x 400 La imagen dejará algo de espacio para escribir un texto debajo.

4.  Importante **aplanar la imagen** llegados a este punto.

5.  Imagen → Modo → Indexado

    -   Seleccionar 14 colores.

    -   Seleccionar Floyd-Steinberg (sangrado de color reducido).

6.  Guardar imagen como .ppm

7.  Ejecutar:

``` code
ppmtolss16 ___#c0cfc0=7___ < imagen.ppm > imagen.rle
```

**Truco para probar la imagen sin regenerar un cd entero**

-   Nos desplazamos al directorio padre en el cual esté contenido isolinux, en el caso de la no-live:

``` code
guadalinex2005/trunk/generation_system/no_live/cdimage/scratch/guadalinex/tmp/breezy-i386/boot1
```

-   Generaremos una pequeña imagen ejecutando:

mkisofs -l -r -J -V “${VOLUMENAME}” -hide-rr-moved -v -b isolinux/isolinux.bin -c boot.cat -no-emul-boot -boot-load-size 4 -boot-info-table -o prueba.iso .

-   Es necesario tener qemu instalado (apt-get install qemu), posteriormente:

``` code
qemu -cdrom prueba.iso
```

Información extendida: <a href="http://sweb.cz/Frantisek.Rysanek/splash/isolinux-splash-HOWTO.html" class="uri" class="urlextern" title="http://sweb.cz/Frantisek.Rysanek/splash/isolinux-splash-HOWTO.html">http://sweb.cz/Frantisek.Rysanek/splash/isolinux-splash-HOWTO.html</a>


