|  | |
|----------------------|-------------------------------------------|
|Id caso de uso:| R009 |
|Nombre caso de uso:| Edit project |
|Autor: | Diego Ruiz |
|Actor:| ProjectSponsor |
|Resumen:| El actor puede editar un proyecto en la aplicación, El usuario debe tener al menos un proyecto creado |
|Precondición: | El usuario debe estar autenticado en la aplicación |
|Curso básico de eventos:| 1. El usuario ingresa a la aplicación con el caso de uso R001. |
|                        | 2. EL usuario selecciona la opción de _Project_ del menú principal de la aplicación. |
|                        | 3. El usuario selecciona la opción _Create_ en la aplicación. |
|                        | 4. La aplicación despliega un formulario con los campos para crear un nuevo proyecto. |
|                        | 5. El usuario digita los campos para crear un nuevo proyecto. |
|                        | 6. El usuario selecciona la opción _Save_ para guardar y crear el proyecto. |
|                        | 7. La aplicación guarda el nuevo proyecto. |
|Postcondición:| Se puede ver el proyecto creado en el menú _Project_ y en el menú _Profile_ del usuario|
|Caminos de excepción: | El usuario no completa los campos del formulario correctamente en el paso 5 |