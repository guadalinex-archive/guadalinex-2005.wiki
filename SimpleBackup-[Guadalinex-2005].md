
SImpleBackup
===

Versión: sbackup 0.10.5ubuntu2
Orígen: repositorios Ubuntu
Idioma: Español ( en las entradas del menu administración sale en inglés)


Descripción de la aplicación
====

Sencilla aplicación para backups con dos entradas en el menu de Administración, una para hacer la copia (Simple Backup Config) y otra para restaurarla (Simple Backup Restore).

Simple Backup Config, configuramos los parámetros para crear la copia, el propio programa recomienda una configuración por lo que ayuda a usuarios que entienden menos del tema. Nos informa con un icono en la parte superior del progreso de respaldo.
Nos crea un archivo de extensión ".ful" en el directorio de destino.

Simple Backup Restore, mas complejo de usar ya que al restaurar las copias que hemos hecho 

Ventajas VS Inconvenientes
====

Ventajas
=====
 
 * __Sencilla interfaz de configuración con parámetros recomendados__ (comentarios explicativos sobre cada opción)
 * Fácil incluir directorios y excluir éstos (__se puede excluir por tipos de archivos y peso de éstos__)
 * Copias en lugares externos, ftp o ssh y Discos externos (los reconoce automáticamente)
 * Respaldos incrementales
 * Gran posibilidad de programación, por horas, días, día de la semana, etc.
 * Autoeliminación de copias antiguas
 

Inconvenientes
=====
 
 * No totalmente traducida (se escapan palabras)
 * Lentitud para realizar la primera copia
 * Las copias las restaura en carpetas con nombre automático en el directorio donde queremos restaurar. Para acceder a estas carpetas hay que ser root.
   Esto puede causar bastantes confusiones entre los usuarios.
