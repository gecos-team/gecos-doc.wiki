# Políticas #

# Fondo de escritorio #

La política **Fondo de escritorio** permite establecer una imagen como **fondo de escritorio**.

# Asistente #


<img src="/gecos-team/gecos-doc/wiki/images/gecoscc/politicas/gecoscc-background.png" width="600" alt="px">
  

Se trata de la ruta a un fichero local. Si se desea usar un fondo que no se encuentra presente en la máquina, debe usarse la política  **[local_files](https://github.com/gecos-team/gecos-doc/wiki/politicasLocalFile)** para copiarlo a la máquina; pueden aplicarse ambas políticas en la misma sincronización del puesto.


# Parámetros #
<WRAP right round info 30%>
Políticas relacionadas: [screensaver](https://github.com/gecos-team/gecos-doc/wiki/Politicasscreensaver) y 
[local_files](https://github.com/gecos-team/gecos-doc/wiki/politicasLocalFile)
</WRAP>

|  Parámetro  | Descripción |
|----|----|
|  **Imagen**  | Ruta del fichero que se usará como fondo de escritorio. |

# Implicaciones de retirar la política #

Se deja de vigilar que el fondo de escritorio sea el que se indicó en la política, aunque no se retira.

# Ejemplo #

Busque un fichero de imagen apropiado en el puesto y teclee la ruta completa , Por ejemplo **/usr/share/backgrounds/linuxmint-qiana/9dzign_flame.png**

Pulse **Guardar**. Acepte los cambios.

Vaya al puesto de trabajo y entre con un usuario al que le esté aplicando esta política. Espere a que se actualice. Compruebe que el fondo de escritorio ha cambiado.

<WRAP center round tip 60%>
En un entorno real, el fondo de escritorio estaría empaquetado en el repositorio o se descargaría desde una url usando la política de copia de ficheros.
</WRAP>

