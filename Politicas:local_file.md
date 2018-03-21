# Políticas #

# Archivos locales #

La política **Archivos locales** hace **operaciones con ficheros** locales, como copiar o borrar. Los ficheros se copian desde una URL y puede elegir el propietario y los permisos que tendrá entre otras opciones. A la hora de borrar, puede escoger si hacer una copia de seguridad antes.

# Asistente #

<img src="/gecos-team/gecos-doc/wiki/images/gecoscc/politicas/gecoscc-localfiles.png" width="600" alt="px">
  


# Parámetros #
<WRAP right round info 30%>
Políticas relacionadas: [folder_sync](https://github.com/gecos-team/gecos-doc/wiki/Politicasfolder_sync)
</WRAP>

* Opción de **copiar fichero**.

|  Parámetro  | Descripción | Valor por defecto (1) |
| -------------| --------------| -------------|
|  **Usuario**  | Usuario al que pertenecerá el fichero. | root (2) |
|  **Grupo**  | Grupo al que pertenecerá el fichero. | El grupo principal del usuario |
|  **URL del archivo**  | Dirección donde se encuentra el fichero. | Parámetro obligatorio |
|  **Ruta del archivo**  | Ruta de destino donde copiar el fichero. | Parámetro obligatorio (3) |
|  **Permisos**  | Permisos del fichero. | 755 rwxr-xr-x |
|  **Sobrescribir**  | Establece si se reescribe en caso de que ya exista. | No sobreescribir |

(1) Si se omite el valor de alguno de los parámetros opcionales, se tomará el indicado en esta columna.

(2) ¡Ojo! Esta omisión puede ser arriesgada.

(3) Si se indica como destino un directorio, el nombre del fichero destino será el mismo que el del fichero origen.



* Opción de **borrar fichero**.

|  Parámetro  | Descripción |
| ------------ | ------------ |
|  **¿Crear copia de seguridad?**  | Crea una copia de seguridad del fichero en ''/var/chef/backup''. |
|  **Archivo**  | Fichero a borrar. |

Puede copiar y/o borrar todos los ficheros que desee.
# Implicaciones de retirar la política #

Se deja de vigilar que el fichero indicado en la política ha sido copiado o borrado según el caso.

# Ejemplo #

Pulse **+** junto a **File list to copy** e introduzca los siguientes datos: 
   * Usuario: root
   * Grupo: root
   * URL del archivo: http://v2.gecos.guadalinex.org/demo/fondo-jda.png
   * Ruta del archivo: /usr/share/backgrounds/fondo-jda.png
   * Permisos: 644
   * Sobrescribir: Sí

Pulse **Guardar**. Encole los cambios.

Vaya al puesto de trabajo y espere a que se actualice. Use el administrador de ficheros para comprobar que en el directorio **/usr/share/backgrounds/** existe un nuevo fichero llamado **fondo-jda.png**. Compruebe también que el propietario del fichero es el usuario **root** y que los permisos del fichero permiten lectura y escritura al propietario y sólo lectura a los demás.