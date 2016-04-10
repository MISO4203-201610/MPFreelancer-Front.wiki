## Presentación de mockups de nuevos servicios


### Mockup No. 2 - Project Sponsor - Alex Chacón

**Consideraciones generales:**

* Diseño de la vista de proyectos: Cómo se verán la lista de los proyectos ? aparecerán los skills que se requieren? O esto se podrá ver ingresando al proyecto?
* Diseño de botón el cual permita conocer el listado de usuarios que cumplen con los requisitos. Este botón se podrá encontrar en la lista de proyectos? O ingresando al detalle de este?
* ¿Cómo se verá la lista de los usuarios que cumplen con las características, qué información aparecerá del usuario, será centrado? Cómo se elige a un usuario, checkbox? Drag-drop? Dónde se encontrará el botón de "enviar solicitud" a los freelancers seleccionados
* ¿Cómo y en donde se verá el estado tanto para el freelancer como para el project sponsor de las solicitudes? 
* ¿Cómo verá el project sponsor las respuestas de los freelancers? Aparecerán filtrados por orden de llegada?
* ¿Cómo acepta un project sponsor a un freelancer?

![Mockup No. 1](img/mockupNo1.png)

![Mockup No. 2](img/mockupNo2.png)


**GET** /m-p-freelancer-api/api/freelancers/project/: **idProject**
* **Descripción**: Retorna todos los freelances que presentan los mismos skills definidos en el proyecto con identificador idProject
* **Parámetros (parámetros por url)**:
  * idProject: Identificador del proyecto
* **Retorno ejemplo**

>     [
>     		{
>     		        “name” : “Freelancer name No. 1”,
>     		        “email”: “freelancer.name.1@gmail.com”,
>     		        “rate” : 8
>               },
>               {
>     		        “name” : “Freelancer name No. 2”,
>     		        “email”: “freelancer.name.1@gmail.com”,
>     		        “rate” : 7
>               }
>     ]


* **Observaciones**: La entidad, FreelancerEntity no contiene el nombre del freelancer por lo tanto se debe considerar adicionar este campo en la entidad y llenarlo almomento del registro del usuario.  El campo email se puede extraer de la asociación de Freelancer y Curriculum


**POST** /m-p-freelancer-api/api/freelancers/project/:idProject/:**idFreelancer** 
* **Descripción**: Invita al freelancer identificado con el id idFreelancer a participar en el proyecto identificado con el id idProject. Esta acción deberá crear una nueva entreda en la entidad Agreement y deberá enviar un correo electrónico de notificación al freelancer invitado
* **Parámetros (parámetros por url)**:
   * idProject: Identificador del proyecto
   * idFreelancer: Identificador del freelancer
* **Retorno ejemplo**:
>     {
>         “successFlag” : “true”,
>         “error”: “N/A”,
>         “idAgreement” : 8
>     }

* **Observaciones**: Se deberá crear un nuevo registro en la entidad AgreementEntity y se deberá desarrollar la lógica de negocio necesaria para el envío del correo,