# Presentación de mockups de nuevos servicios


## Mockup No. 2 - Project Sponsor - Alex Chacón

**Consideraciones generales:**

* Diseño de la vista de proyectos: Cómo se verán la lista de los proyectos ? aparecerán los skills que se requieren? O esto se podrá ver ingresando al proyecto?
* Diseño de botón el cual permita conocer el listado de usuarios que cumplen con los requisitos. Este botón se podrá encontrar en la lista de proyectos? O ingresando al detalle de este?
* ¿Cómo se verá la lista de los usuarios que cumplen con las características, qué información aparecerá del usuario, será centrado? Cómo se elige a un usuario, checkbox? Drag-drop? Dónde se encontrará el botón de "enviar solicitud" a los freelancers seleccionados
* ¿Cómo y en donde se verá el estado tanto para el freelancer como para el project sponsor de las solicitudes? 
* ¿Cómo verá el project sponsor las respuestas de los freelancers? Aparecerán filtrados por orden de llegada?
* ¿Cómo acepta un project sponsor a un freelancer?

![Mockup No. 1](img/mockupNo1.png)

![Mockup No. 2](img/mockupNo2.png)


**GET** /m-p-freelancer-api/api/freelancers/**:idProject**/totalSkills 
* **Descripción**: Retorna todos los freelances que presentan los mismos skills definidos en el proyecto con identificador idProject
* **Parámetros (parámetros por url)**:
  * idProject: Identificador del proyecto
* **Retorno ejemplo**
```

 [
  {
    "id": 5,
    "name": "pf.gutierrez10",
    "rate": 1,
    "bithday": "2016-03-01",
    "skills": [
      {
        "id": 6,
        "name": "Mysql",
        "description": "Descripcion Mysql",
        "skillLevel": "2",
        "projects": [],
        "freelancers": []
      }
    ],
    "experiences": [],
    "titles": [],
    "blogEntries": [],
    "agreements": []
  },
  {
    "id": 6,
    "name": "Freelancer 2",
    "skills": [
      {
        "id": 5,
        "name": "Java",
        "description": "Descripcion Java",
        "skillLevel": "1",
        "projects": [],
        "freelancers": []
      },
      {
        "id": 8,
        "name": "Rubby",
        "description": "Descripcion Rubby",
        "skillLevel": "4",
        "projects": [],
        "freelancers": []
      }
    ],
    "experiences": [],
    "titles": [],
    "blogEntries": [],
    "agreements": []
  }
]

```

* **Observaciones**: La entidad, FreelancerEntity no contiene el nombre del freelancer por lo tanto se debe considerar adicionar este campo en la entidad y llenarlo almomento del registro del usuario.  El campo email se puede extraer de la asociación de Freelancer y Curriculum


**POST** /m-p-freelancer-api/api/agreements/**:idFreelancer**/agreementsInvited/**:idProject** 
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

* **Observaciones**: Se deberá crear un nuevo registro en la entidad AgreementEntity y se deberá desarrollar la lógica de negocio necesaria para el envío del correo.

![Mockup No. 3](img/mockupNo3.png)


**GET** /m-p-freelancer-api/api/curriculums/:**idFreelancer**/freelancer
* **Descripción**: Retorna todos los curriculums asociados al freelancer con identificador idFreelancer
* **Parámetros (parámetros por url)**:
   * **idFreelancer**: Identificador del freelancer
* **Retorno ejemplo**
```
[
  {
    "id": 21,
    "profile": "Curriculum Profile",
    "identification": "Curriculum Identification",
    "email": "Curriculum email",
    "mobile": "Curriculum Mobile",
    "freelancer": {
      "id": 5,
      "name": "pf.gutierrez10",
      "rate": 1,
      "bithday": "2016-03-01",
      "skills": [],
      "experiences": [],
      "titles": [],
      "blogEntries": [],
      "agreements": []
    }
  },
  {
    "id": 22,
    "profile": "Curriculum profile 2",
    "identification": "Curriculum Identification 2",
    "email": "Curriculum Email 2",
    "mobile": "2222222",
    "freelancer": {
      "id": 5,
      "name": "pf.gutierrez10",
      "rate": 1,
      "bithday": "2016-03-01",
      "skills": [],
      "experiences": [],
      "titles": [],
      "blogEntries": [],
      "agreements": []
    }
  }
]

```
* **Observaciones**: La entidad, CurriculumsEntity contiene toda la información solicitada

**GET** /m-p-freelancer-api/api/educations/:**idFreelancer**/freelancer
* **Descripción**: Retorna todos los registros de formación asociados al freelancer con identificador idFreelancer
* **Parámetros (parámetros por url)**:
    * **idFreelancer**: Identificador del freelancer
* **Retorno ejemplo**
>     	[
>     		{
>     			“startDate” : “2015/03/01”,
>     			“endDate”: “2016/03/01”,
>     			“institution” : “Andes University”,
>     			“title” : “Master degree”,
>     			“description” : “Master”
>               },
>               {
>     			“startDate” : “2014/03/01”,
>     			“endDate”: “2015/03/01”,
>     			“institution” : “Andes University”,
>     			“title” : “Pregrade degree”,
>     			“Description” : “System engineering”
>               }
>     ]

* **Observaciones**: La entidad, EducationEntity contiene toda la información solicitada

## Mockup 3 - Freelancer - Ernesto Nobmann

* Cómo verá el freelancer sus nuevas notificaciones? Listado? Qué información tiene ese listado? Nombre del sponsor? Nombre del proyecto? Skills los cuales hicieron match?
* Cómo será la pantalla donde acepta o declina?
* Cómo se enviará el monto a cobrar?

![Mockup 3](https://cloud.githubusercontent.com/assets/2312513/14411585/4ab7ce86-ff12-11e5-83c0-03fbad8107cf.png)

### Obtener Información

* GET /m-p-freelancer-api/api/agreements/**:idFreelancer**/agreementsStatus1 
* **Descripción**: Retorna toda la estructura de una invitación para un Freelancer.
* **Parámetros** (parámetros por url):
  * idFreelancer: Identificador del Freelancer
* **Retorno Ejemplo**
```json
	[
		{
			"projectName" : "Proyecto Uniandes",
			"sponsorName": "Ernesto Nobmann",
			"description": "Diseñar mockups",
			"Estado": "Invitado"
		},
		{
			"projectName": "Proyecto Bose",
			"sponsorName": "Fulanito",
			"description": "Lorem Ipsum",
			"Estado": "Invitado"
		}
	]
```
* **Observaciones**: Todos los campos regresados deben ser de tipo String

### Actualizar información

* PUT /m-p-freelancer-api/api/agreements/**:idFreelancer**/agreementsStatus2 
* **Descripción**: Modifica la asociación realizada cambiando el estado dependiendo de la acción realizada. Si se acepta el estado deberá ser "Aceptado + Monto", si se rechaza el estado deberá se "Rechazado".
parámetros (parámetros por url):
  * **idFreelancer**: Identificador del Freelancer
  * **idAgreement**: Identificador del Agreement (relación)
  * **Monto**: En caso de aceptar, se encontrará un valor entero por el valor de la propuesta, si se rechaza la propuesta este valor será 0.
  * **Acción**: Aceptado o rechazado.
* **Retorno Ejemplo**:
```json
{
	"successFlag" : "true",
	"error": "",
	"idAgreement" : 8
}
```