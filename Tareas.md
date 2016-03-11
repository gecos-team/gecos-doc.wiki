# Tareas #

GECOS Centro de Control mantiene un registro de **tareas** visible en la parte inferior izquierda de la interfaz. Podrá ver las políticas, los elementos a los que afectan y su estado.

Dispone de tres botones, uno para archivar las tareas activas, uno para actualizar el progreso y otro para ampliar la zona a pantalla completa. Si pulsa en este último, podrá observar el registro con todos sus campos y una serie de filtros que le ayudarán a conocer de un vistazo el estado de la red.

Los **filtros** permiten separar las entradas del registro en las siguientes categorías:

  * **Todas las tareas**: todas juntas.
  * **Tareas en proceso**: aquellas que todavía no se han aplicado.
  * **Tareas finalizadas**: las que han acabado satisfactoriamente.
  * **Tareas con advertencias**: las que no han podido aplicarse debido a un error de configuración.
  * **Tareas con errores**: las que no han podido aplicarse debido a un error en la política.

  * **Activas**: las que el usuario no ha archivado.
  * **Archivadas**: las que ya no son necesarias y han sido archivadas.

Los **campos** disponibles en cada filtro son:

  * **Nodo emisor**: [elemento](https://github.com/gecos-team/gecos-doc/wiki/elementos) al que se le ha asignado la política.
  * **Estación de trabajo / Usuario**: puesto de trabajo y usuario afectado por la política.
  * **Política**: la [política](https://github.com/gecos-team/gecos-doc/wiki/politicasPoliticas) asignada.
  * **Traza**: estado, fecha y hora de la última actividad de esta tarea.
# Colores e iconos #

Se emplean **colores** e **iconos** para que sea fácilmente diferenciable el estado de cada tarea:

|  Color/Icono  |  Significado  |
| ------- | ------- |
|  **Verde/Tick**  | La tarea ha terminado con éxito. |
|  **Blanco/Reloj**  | La tarea se encuentra siendo enviada o en proceso. |
|  **Amarillo/Exclamación**  | La tarea necesita una revisión manual por parte del administrador. |
|  **Rojo/Aspa**  | Ha ocurrido un error al aplicar la tarea. |

# Particularidades #

Para entender el funcionamiento de la zona de tareas, conviene conocer las siguientes **particularidades**:
  * Si se asigna una política a una unidad organizativa que no contiene puestos ni usuarios a los que se le pueda aplicar, la política no aparecerá.
  * Cuando una política se aplica a una unidad organizativa, grupo, etc, aparecerán varias líneas, una por cada puesto o usuario afectado.

