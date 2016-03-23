# Administradores #

En esta pestaña situada en la zona superior derecha podrá gestionar los **administradores** de GECOS Centro de Control. Existen tres tipos con capacidades distintas:

  * **Superadministrador**: posee todos los privilegios, puede crear otros administradores desde la interfaz y asignarles unidades organizativas.
  * **Administrador (tipo I)**: puede controlar las unidades organizativas que le haya asignado un superadministrador y [aplicar políticas](https://github.com/gecos-team/gecos-doc/wiki/politicasPoliticas).
  * **Administrador (tipo II)**: puede vincular puestos de trabajo al servidor GECOS a través del [Asistente de Configuración de GECOS](https://github.com/gecos-team/gecos-doc/wiki/firstboot) (pero no controla los puestos desde la interfaz).

# Creación de administradores #

Para **crear un administrador** vaya a la pestaña «Administradores» y siga el asistente.

<style type="text/css">
.tg  {border-collapse:collapse;border-spacing:0;}
.tg td{font-family:Arial, sans-serif;font-size:14px;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
.tg th{font-family:Arial, sans-serif;font-size:14px;font-weight:normal;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
.tg .tg-yw4l{vertical-align:top}
</style>
<table class="tg">
  <tr>
    <th class="tg-yw4l">{{:gecoscc:gecoscc-admin1.png?280|}}</th>
    <th class="tg-yw4l">{{:gecoscc:gecoscc-admin2.png?280|}}</th>
    <th class="tg-yw4l">{{:gecoscc:gecoscc-admin3.png?280|}}</th>
  </tr>
  <tr>
    <td class="tg-yw4l">Paso 1: Vaya a la pestaña «Administradores» y pulse en «Añadir administrador».</td>
    <td class="tg-yw4l">Paso 2: Rellene los campos para el nuevo administrador.</td>
    <td class="tg-yw4l">Paso 3: El nuevo administrador queda añadido.</td>
  </tr>
</table>

Para convertirlo en **superadministrador**, entre en su perfil y presione en «Definir como superadministrador».

# Asignación de unidades organizativas #

Es posible **asignar unidades organizativas** a los administradores, definiendo de esta forma qué zonas del árbol podrá ver. Para ello vaya a la pestaña «Administradores» y dentro del perfil indique, mediante el botón «Asignar OU», qué privilegios debe tener sobre cada unidad.

Existen dos opciones a marcar:
  * **Unidades organizativas a controlar**: aquellas unidades sobre las que el administrador podrá [aplicar políticas](https://github.com/gecos-team/gecos-doc/wiki/politicasPoliticas).
  * **Unidades organizativas a las que puede vincular puestos**: aquellas unidades a las que el administrador puede vincular puestos de trabajo con el [Asistente de Configuración de GECOS](https://github.com/gecos-team/gecos-doc/wiki/firstboot). Si solo se escoge esta opción, no podrá controlarlas desde GECOS Centro de Control.

Esta división en dos tipos está pensada por si se desea dar permiso a ciertos administradores para vincular puestos pero que no puedan aplicar políticas sobre ellos. La labor de aplicación de políticas se dejaría para otro administrador o superadministrador.
|  <img src="/gecos-team/gecos-doc/wiki/images/cinnamon-accesibilidad1.png" width="280" alt="">{{ :cinnamon-accesibilidad1.png?280 }}  |  <img src="/gecos-team/gecos-doc/wiki/images/cinnamon-accesibilidad2.png" width="280" alt="">{{ :cinnamon-accesibilidad2.png?280 }}  |  <img src="/gecos-team/gecos-doc/wiki/images/cinnamon-accesibilidad3.png" width="280" alt="">{{ :cinnamon-accesibilidad3.png?280 }}  |
| ----- | ----- | ----- |
|  Opciones de accesibilidad para **visión**.  |  **Alto contraste** activado.  |  **Texto grande** activado.  |




|  <img src="/gecos-team/gecos-doc/wiki/images/gecoscc/gecoscc-asignarou1.png" width="280">  |  <img src="/gecos-team/gecos-doc/wiki/images/gecoscc/gecoscc-asignarou2.png" width="280">  |  <img src="/gecos-team/gecos-doc/wiki/images/gecoscc/gecoscc-asignarou3.png" width="280">  || ----- | ----- | ----- ||  Paso 1: Vaya al perfil del administrador en la pestaña «Administradores». Haga clic en «Asignar OU».  |  Paso 2: Seleccione las unidades organizativas que dicho administrador controlará y/o a las que podrá vincular puestos de trabajo.  |  Paso 3: Pulse en «Enviar» y los cambios quedan guardados.  |

# Eliminación de administradores #

Para **eliminar un administrador** vaya a la pestaña «Administradores», haga clic en el nombre y luego en «Borrar».

|  <img src="/gecos-team/gecos-doc/wiki/images/gecoscc/gecoscc-admin4.png" width="280">  |  <img src="/gecos-team/gecos-doc/wiki/images/gecoscc/gecoscc-admin5.png" width="280">  |  <img src="/gecos-team/gecos-doc/wiki/images/gecoscc/gecoscc-admin6.png" width="280">  |
|  Paso 1: Vaya a la pestaña «Administradores» y pulse en el nombre del administrador a borrar.  |  Paso 2: Haga clic en el botón «Borrar».  |  Paso 3: Le pedirá confirmación, acepte.  |

|  <img src="/gecos-team/gecos-doc/wiki/images/gecoscc/gecoscc-admin7.png" width="280">  |
|  Paso 4: El administrador queda eliminado.  |

Borrar un administrador **no borra ninguna unidad organizativa** que tuviera asignada ni políticas que hubiera aplicado. Simplemente quedan a la espera de que se le asigne otro administrador.