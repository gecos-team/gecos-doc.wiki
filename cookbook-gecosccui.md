# cookbook-gecoscc-ui #

Cookbook de Chef lanzado por el script de [gecoscc-chef-server-repo](https://github.com/gecos-team/gecos-doc/wiki/gecoscc-chef-server-repo) que instala un [gecoscc-ui](https://github.com/gecos-team/gecos-doc/wiki/gecoscc-ui) automáticamente.

<code>attributes/backend.rb</code> contiene varios parámetros a revisar, como la versión a instalar y las urls de conexión a MongoDB y Chef.
<code>templates/default</code> contiene las plantillas para generar los ficheros de configuración de la aplicación, de Nginx y de Supervisord con los valores por defecto habituales para un servidor básico. 

<code>recipes/backend.rb</code> es la receta que realiza la instalación:

  * Instala y configura MongoDB, Nginx y Supervisord
  * Crea un entorno virtual de Python
  * Instala la aplicación web 
  * Configura el firewall del servidor



Código fuente: https://github.com/gecos-team/cookbook-gecosccui