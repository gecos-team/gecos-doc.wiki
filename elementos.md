# Elementos #

Los **elementos** disponibles en GECOS Centro de Control se clasifican en los siguientes tipos:

  * **[Puestos de trabajo](#Puestos)**: las máquinas donde se identifican y trabajan los usuarios. Estos elementos son creados automáticamente cuando un puesto de trabajo se vincula con GECOS Centro de Control.
  * **[Usuarios](#Usuarios)**: las personas que pueden identificarse y trabajar en los puestos de trabajo.
  * **[Unidades organizativas](#Unidades)**: estructura que contiene a los demás elementos.
  * **[Grupos](#Grupos)**: estructura para organizar elementos que compartan alguna característica.
  * **[Impresoras](#Impresoras)**: dispositivos de impresión.
  * **[Almacenamientos remotos](#Almacenamientos)**: sistemas de almacenamiento en red.
  * **[Repositorios de software](#Repositorios)**: catálogos de aplicaciones para su uso por los puestos de trabajo.

# Crear la primera unidad organizativa #

Para comenzar a ordenar su parque informático, debería **crear una primera unidad organizativa**.

<img src="/gecos-team/gecos-doc/wiki/images/gecoscc/gecoscc-crearou1.png" width="280" alt="">
<img src="/gecos-team/gecos-doc/wiki/images/gecoscc/gecoscc-crearou2.png" width="280" alt="">
<img src="/gecos-team/gecos-doc/wiki/images/gecoscc/gecoscc-crearou3.png" width="280" alt="">

Paso 1: Haga clic en «Añadir nueva OU raiz», rellene los campos y guárdelos.  |  Paso 2: Haga clic en «Aplicar cambios» para aplicarlos.  |  Paso 3: La nueva unidad organizativa queda creada, lista para añadirle elementos.  |


<img src="/gecos-team/gecos-doc/wiki/images/gecoscc/gecoscc-crearelemento.png" width="100" alt="">


Para **añadir** alguno de los **elementos** disponibles (excepto los puestos de trabajo que se crean solos al vincularlos), haga clic sobre la flecha situada junto al nombre de la unidad organizativa. En el desplegable elija «Añadir nuevo».


<img src="/gecos-team/gecos-doc/wiki/images/gecoscc/elementos.png" width="600" alt="El menú de creación de elementos">

El menú de creación de elementos. 

Puede organizarlos a su vez en unidades organizativas y grupos conformando un árbol. Podrá aplicar [políticas](https://github.com/gecos-team/gecos-doc/wiki/politicasPoliticas) sobre ellos individualmente o sobre conjuntos de ellos.

# <a name="Puestos" /> Puestos de trabajo #


<img src="/gecos-team/gecos-doc/wiki/images/gecoscc/elementos-computer2.png" width="250" alt="Hardware del puesto inventariado automáticamente">

Los **puestos de trabajo** son las máquinas donde se identifican y trabajan los usuarios. La información que se puede guardar sobre ellos es el nombre, tipo, número de registro y grupos.

Además, cierta información es **inventariada automáticamente** por GECOS Centro de Control, como los usuarios que se han conectado alguna vez, el tiempo que lleva en funcionamiento,  la última ejecución de políticas y el fabricante y modelo del equipo. Entre las características que se recopilan están el modelo de CPU, memoria RAM, tarjeta gráfica y discos duros.

Estos elementos son creados automáticamente cuando un puesto de trabajo se vincula a través del [Asistente de Configuración de GECOS](https://github.com/gecos-team/gecos-doc/wiki/firstboot);.

# <a name="Asistente" /> Asistente  #


<img src="/gecos-team/gecos-doc/wiki/images/gecoscc/elementos-computer.png" width="600" alt="Asistente para el elemento puesto de trabajo">
 

# <a name="Parametros" /> Parámetros #


|  Parámetro  | Descripción |
| ------------ | ------------ | 
|  **Nombre**  | Un nombre para el puesto de trabajo. Es obligatorio y no puede superar los 15 caracteres. |
|  **Tipo**  | Si es un ordenador de escritorio, portátil o tablet. |
|  **Número de serie**  | Un código identificativo del puesto. |
|  **Grupos**  | Grupos a los que pertenece el puesto de trabajo. Útil para luego aplicar políticas sobre conjuntos de puestos de trabajo. |


# <a name="Usuarios" /> Usuarios #



<img src="/gecos-team/gecos-doc/wiki/images/gecoscc/elementos-user.png" width="150" alt="Elemento usuario">


Los **usuarios** son las personas que pueden identificarse y trabajar en los puestos de trabajo. La información que se puede almacenar se divide en nombre de usuario, nombre, apellidos, correo electrónico, dirección, teléfono y grupos.

# <a name="Asistente" /> Asistente  #


<img src="/gecos-team/gecos-doc/wiki/images/gecoscc/crear-usuario.png" width="600" alt="Asistente para el elemento usuario">
 

# <a name="Parámetros2" /> Parámetros #

|  Parámetro  | Descripción |
| ------------ | ------------ | 
|  **Nombre de usuario**  | Nombre del usuario del LDAP/Directorio Activo o usuario local. Es obligatorio. |
|  **Nombre**  | Nombre de pila del usuario. |
|  **Apellidos**  | Apellidos del usuario. |
|  **E-mail**  | Correo electrónico. |
|  **Dirección**  | Una dirección de contacto. |
|  **Teléfono**  | Un teléfono de contacto. |
|  **Grupos**  | Grupos a los que pertenece el usuario. Útil para luego aplicar políticas sobre conjuntos de usuarios. |

# <a name="Unidades" />Unidades organizativas #

<img src="/gecos-team/gecos-doc/wiki/images/gecoscc/elementos-ou.png" width="150" alt="Elemento unidad organizativa">

Las **unidades organizativas** son las estructuras que contienen a los demás elementos y también otras unidades. Los campos disponibles son el nombre y uno para información adicional. Cuando vaya a vincular un puesto de trabajo a GECOS Centro de Control con el [Asistente de Configuración de GECOS](https://github.com/gecos-team/gecos-doc/wiki/firstboot), deberá escoger una de las unidades organizativas que haya creado.

Cuando se **elimina** una unidad organizativa, se eliminan **todos los elementos** que estén contenidos en ella, muévalos a otra unidad si no desea perderlos.

# <a name="Asistente" />Asistente #


<img src="/gecos-team/gecos-doc/wiki/images/gecoscc/crear-ou.png" width="600" alt="Asistente para el elemento unida organizativa">


# <a name="Parámetros3" />Parámetros #

|  Parámetro  | Descripción |
| ------------ | ------------ | 
|  **Nombre**  | Nombre de la unidad organizativa. Es obligatorio. |
|  **Información adicional**  | Toda la información que desee añadir para describir la unidad. |

# <a name="Grupos" />Grupos #


<img src="/gecos-team/gecos-doc/wiki/images/gecoscc/elementos-group.png" width="150" alt="Elemento grupo">


Los **grupos** son estructuras para organizar elementos que compartan alguna característica. Los campos son el nombre, los puestos de trabajo y/o usuarios que pertenecen a él y otros grupos que contienen al presente grupo.

Si se borra un grupo, no se borran los elementos que lo contienen.
# Asistente #


<img src="/gecos-team/gecos-doc/wiki/images/gecoscc/crear-grupo.png" width="600" alt="Asistente para el elemento grupo">


# Parámetros #

|  Parámetro  | Descripción |
| ------------ | ------------ |
|  **Nombre**  | Nombre del grupo. Es obligatorio. |
|  **Elementos de este grupo**  | Listado automático de los elementos que pertenecen a este grupo. |
# <a name="Impresoras" />Impresoras #


<img src="/gecos-team/gecos-doc/wiki/images/gecoscc/elementos-printer.png" width="150" alt="Elemento impresora">

Los campos para **impresoras** son por un lado el tipo, fabricante, modelo, número de serie, número de registro y por otro lado el nombre, descripción, lugar, tipo de conexión, ruta, controlador y grupos.

# Asistente #


<img src="/gecos-team/gecos-doc/wiki/images/gecoscc/crear-impresora.png" width="600" alt="Asistente para el elemento impresora">


# Parámetros #
|  Parámetro  | Descripción |
| ------------ | ------------ |
|  **Nombre**  | Nombre de la impresora. Es obligatorio. |
|  **Descripción**  | Una descripción que le ayude a recordar cuál es. |
|  **Lugar**  | Su ubicación física. |
|  **Tipo de conexión**  | Puede ser por red o local. |
|  **Ruta a la impresora**  | La dirección desde la que es accesible. |
|  **Directiva de operación**  | Tipo de autentificación. |
|  **PPD URI**  | URL a un ppd externo. |

|  Parámetro  | Descripción |
| ------------ | ------------ |
|  **Tipo**  | Puede ser láser, de tinta o matricial. |
|  **Marca**  | Nombre del fabricante. |
|  **Modelo**  | Nombre del modelo. |
|  **Número de serie**  | Número de serie. |
|  **Número de registro**  | Número de registro. |

# <a name="Almacenamientos" />Almacenamientos remotos #


<img src="/gecos-team/gecos-doc/wiki/images/gecoscc/elementos-remotestorage.png" width="150" alt="Elemento almacenamiento remoto">

Los campos para los **almacenamientos remotos** son nombre, ruta y grupos.

# Asistente #


<img src="/gecos-team/gecos-doc/wiki/images/gecoscc/crear-almacenamiento.png" width="600" alt="Asistente para el elemento almacenamiento remoto">


# Parámetros #

| | |
| ------------ | ------------ |
|  Parámetro  | Descripción |
|  **Nombre**  | Nombre del almacenamiento remoto. Es obligatorio. |
|  **Ruta**  | La dirección desde la que ese accesible. Es obligatorio. |

# <a name="Repositorios" />Repositorios de software #


<img src="/gecos-team/gecos-doc/wiki/images/gecoscc/elementos-repo.png" width="150" alt="Elemento repositorio">

Los **repositorios de software** son catálogos de aplicaciones para su uso por los puestos de trabajo. Los campos incluyen el nombre, distribución, ruta, clave, servidor de claves y las fuentes deb.

# Asistente #


<img src="/gecos-team/gecos-doc/wiki/images/gecoscc/crear-repo.png" width="600" alt="Asistente para el elemento repositorio de software">


# Parámetros #

|  Parámetro  | Descripción |
| ------------ | ------------ |
|  **Nombre**  | Un nombre para el repositorio. Es obligatorio. |
|  **Distribución**  | La distribución para la que fueron compilados los paquetes del repositorio. |
|  **Url**  | La dirección desde la que es accesible. Es obligatorio. |
|  **Key**  | Identificador de la clave pública en hexadecimal. |
|  **Servidor de claves**  | Servidor de claves necesario para descargar la clave. Si sólo se indica un nombre de host, automáticamente se completará como hkp://nombre_del_host:80. Si es necesario usar un path o puerto específico, debe indicarse el prefijo hkp:// |
|  **Componentes**  | Áreas o partes del repositorio que se utilizarán. |
|  **Fuentes deb**  | En caso de que quiera añadir el repositorio deb-src además del de los binarios deb. |

# <a name="Visibilidad" />Visibilidad de los elementos #


<img src="/gecos-team/gecos-doc/wiki/images/gecoscc/gecoscc-arbol.png" width="300" alt="Árbol de ejemplo">


Los elementos se estructuran en forma de **árbol**, donde las unidades organizativas pueden contener a los demás elementos y a su vez a otras unidades. Los elementos se dividen en:

  * **Elementos activos**: puestos de trabajo, usuarios, unidades organizativas y grupos. Se les puede aplicar políticas.
  * **Elementos pasivos**: almacenamientos remotos, impresoras y repositorios de software. Son componentes asignados en las políticas.

La **visibilidad de los elementos** entre sí no es total, sino que tiene un cierto orden y algunas limitaciones:

  * Las **unidades organizativas** pueden ver los elementos que tienen por **encima** (padres), a su **mismo nivel** (hermanos) y **un** nivel por **debajo** (hijos, pero no nietos, etc).
  * Los **puestos de trabajo**, usuarios y grupos ven los elementos que tienen por **encima** y a su **mismo nivel**.

Para hacer efectiva esta visibilidad, debe utilizar las siguientes **políticas**:
  * **[printer_can_view](https://github.com/gecos-team/gecos-doc/wiki/printer_can_view)**: establece para un puesto de trabajo, unidad organizativa o grupo la visibilidad de una **impresora**.
  * **[repository_can_view](https://github.com/gecos-team/gecos-doc/wiki/repository_can_view)**: establece para un puesto de trabajo, unidad organizativa o grupo la visibilidad de un **repositorio de software**.
  * **[storage_can_view](https://github.com/gecos-team/gecos-doc/wiki/Politicasstorage_can_view)**: establece para un usuario o grupo la visibilidad de un **almacenamiento remoto**.

Las impresoras, repositorios y almacenamientos debe haberlos creado previamente siguiendo las instrucciones indicadas en las secciones anteriores. Cuando abra el asistente de estas políticas, aparecerá un listado con los elementos visibles desde esa posición del árbol.

Esta misma visibilidad es la que se aplica para que un usuario o una estación de trabajo pertenezca a un Grupo.

Como regla general si tenemos impresoras, repositorios, almacenamientos o grupos que no sabemos que puestos/usuarios van a necesitar verlos lo mejor es ponerlos colgando directamente del Dominio. Pero siempre que conozcamos que uno de estos elementos solo debe de ser visible por una parte del árbol es mejor colocarlo debajo de la unidad organizativa correspondiente.
# Borrar elementos #


<img src="/gecos-team/gecos-doc/wiki/images/gecoscc/elementos-borrar.png" alt="Botón de borrar">

Para **borrar elementos** debe presionar sobre su nombre para acceder al asistente, donde encontrará un botón de borrado. Al presionarlo, la acción será encolada y se aplicará finalmente cuando pulse en el botón «Aplicar cambios».


<img src="/gecos-team/gecos-doc/wiki/images/gecoscc/elementos-borrar2.png" width="280" alt="">

Cola de elementos a borrar.  

Verifique los elementos antes de borrar pues una vez eliminados no se pueden recuperar.