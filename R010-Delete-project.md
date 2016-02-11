|  | |
|----------------------|-------------------------------------------|
|Id caso de uso:| R010 |
|Nombre caso de uso:| Delete project |
|Autor: | Diego Ruiz |
|Actor:| ProjectSponsor |
|Resumen:| El actor puede borrar un proyecto en la aplicación|
|Precondición: | El usuario debe estar autenticado en la aplicación, el usuario debe tener al menos un proyecto creado |
|Curso básico de eventos:| 1. El usuario ingresa a la aplicación con el caso de uso R001. |
|                        | 2. EL usuario selecciona la opción de _Project_ del menú principal de la aplicación. |
|                        | 3. El usuario selecciona la opción _Delete_ para el proyecto a borrar en la aplicación. |
|                        | 4. La aplicación borra el proyecto. |
|Postcondición:| El proyecto ha sido borrado y en el menú _Profile_ del usuario ya no aparecerá el proyecto|
|Caminos de excepción: | El usuario no tiene proyectos a borrar en el paso 3|