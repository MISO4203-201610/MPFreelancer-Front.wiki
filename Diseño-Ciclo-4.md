# Diseño relacionado con el Administrador

## Requerimientos funcional R9	

El sistema debe ofrecer al administrador, el servicio de ver los usuarios registrados en la aplicación y sus roles.

![Disenio](img/Disenio11.png)


**GET** /m-p-freelancer-api/api/users/
* **Descripción**: Retorna todos los usuarios registrados en el sistema
* **Retorno ejemplo**
```

 [
  {
    "name": "Fernando",
    "email": "pf.gutierrez10@gmail.com",
    "rol": "Freelancer",
    "enabled": true
  },
  {
    "name": "Camilo",
    "email": "pf.gutierrez10@gmail.com",
    "rol": "Project Sponsor",
    "enabled": true
  },
  {
    "name": "Nicolás",
    "email": "pf.gutierrez10@gmail.com",
    "rol": "Project Sponsor",
    "enabled": false
  }
]

```

## Requerimientos funcional R10	

De igual manera el administrador puede habilitar o deshabilitar usuarios que tengan un comportamiento no apto en el marketplace.

![Disenio](img/Disenio12.png)

**POST** /m-p-freelancer-api/api/users/deshabilitar
* **Descripción**: Deshabilita la entrada de un usuario al sistema
* **Retorno ejemplo**
```

  {
    "successFlag": "true",
    "error": "N/A"
  }

```

* **Observaciones**: La deshabilitación de un usuario deberá negar su ingreso al sistema. Esta acción implica una actualización de estado de usuario en Stormpath

**POST** /m-p-freelancer-api/api/users/habilitar
* **Descripción**: Habilita la entrada de un usuario al sistema
* **Retorno ejemplo**
```

  {
    "successFlag": "true",
    "error": "N/A"
  }

```

* **Observaciones**: La habilitación de un usuario previamente deshabilitado deberá permitir nuevamente su ingreso al sistema. Esta acción implica una actualización de estado en Stormpath

# Diseño relacionado con el Freelancer

## Requerimientos funcional R6

El sistema debe permitir que se establezca contacto entre un freelancer y un projectSponsor en el marco de un proyecto dado y que se encuentra en estado abierto. En esta comunicación el freelancer podrá preguntar cualquier aspecto relacionado con el proyecto y el projectSponsor podrá contestar (si quiere) las preguntas planteadas. El sistema deberá llevar un historial de la conversación.

![Disenio](img/Disenio1.png)

Actualmente ya existe un servicio que retorna todos los proyectos a los cuales un Freelancer ha sido invitado a cotizar. Sin embargo se sugiere verificar en el back end si los proyectos reportados al usuario están en estado Abierto


**GET** /m-p-freelancer-api/api/agreements/:idFreelancer/agreementsStatusOpen
* **Descripción**: Retorna todos los Agreements en estado Abierto
* **Parámetros (parámetros por url)**:
  * idFreelancer: Identificador del freelancer
* **Retorno ejemplo**
```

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

![Disenio](img/Disenio2.png)


**POST** /m-p-freelancer-api/api/agreements/:idAgrement/question
* **Descripción**: Mecanismo mediante el cual un freelancer puede registrar preguntas asociadas a un Agreement 
* **Parámetros (parámetros por url)**:
  * idAgrement: Identificador del Agreement
* **Parámetros (Body - Form-data)**:
  * subject: Asunto de la pregunta
  * description: Descripción de la pregunta
* **Retorno ejemplo**
```
  {
    "successFlag": "true",
    "error": "N/A"
  }
```


* **Observaciones**: El sistema deberá asociar a la pregunta la fecha y hora del evento de registro.


![Disenio](img/Disenio3.png)



**GET** /m-p-freelancer-api/api/agreements/:idAgrement/history
* **Descripción**: Lista todo el historial de preguntas y respuestas asociadas a un Agreement
* **Parámetros (parámetros por url)**:
  * idAgrement: Identificador del Agreement

* **Retorno ejemplo**
```
 [
        {
            "fecha" : "2016-10-18 19:23",
            "pregunta": true,
            "subject": "Asunto de prueba",
            "description": "Descripción de prueba"
        },
        {
            "fecha" : "2016-11-18 19:23",
            "pregunta": false,
            "subject": "",
            "description": "Respuesta de prueba"
        },
        {
            "fecha" : "2016-13-18 19:23",
            "pregunta": true,
            "subject": "Asunto de prueba",
            "description": "Descripción de prueba"
        },
    ]
```


* **Observaciones**: Dependiendo del valor de la variable "pregunta" el Front End sabrá si se trata de una pregunta (true) o de na respuesta. Adicionalmente, el back deberá retornar este listado ordenado cronológicamente de menor a mayor por fecha de registro.


![Disenio](img/Disenio4.png)

![Disenio](img/Disenio5.png)

## Requerimientos funcional R11	

El sistema debe permitir a los freelancers la opción de crear un blog. En el blog pueden colocar una descripción más detallada de sus habilidades y experiencia o simplemente publicar algún tema que le llame la atención.

![Disenio](img/Disenio13.png)

Si bien, este es un objeto que se viene trabajando desde el ciclo No. 1. Se debe verificar que cuenta con las siguientes interfaces:


**GET** /m-p-freelancer-api/api/blogs/
* **Descripción**: Retorna todas las entradas de blogs asociadas al usuario actualmente autenticado

* **Retorno ejemplo**
```
 [
        {
            "title" : "2016-10-18 19:23",
            "content": true,
            "subject": "Asunto de prueba",
            "description": "Descripción de prueba"
        },
        {
            "title" : "2016-10-18 19:23",
            "content": true,
            "subject": "Asunto de prueba",
            "description": "Descripción de prueba"
        },
        {
            "title" : "2016-10-18 19:23",
            "content": true,
            "subject": "Asunto de prueba",
            "description": "Descripción de prueba"
        },
    ]
```


**POST** /m-p-freelancer-api/api/blogs/
* **Descripción**: Mecanismo mediante el cual un freelancer puede registrar una nueva entrada de su Blog 
* **Parámetros (Body - Form-data)**:
  * subject: Asunto del blog
  * description: Descripción del blog
  * content: Contenido del blog
  * title: Título del blog
* **Retorno ejemplo**
```
   {
      "title" : "2016-10-18 19:23",
      "content": true,
      "subject": "Asunto de prueba",
      "description": "Descripción de prueba"
   }
```
 
# Diseño relacionado con el Project Sponsor


## Requerimientos funcional R6

El sistema debe permitir que se establezca contacto entre un freelancer y un projectSponsor en el marco de un proyecto dado y que se encuentra en estado abierto. En esta comunicación el freelancer podrá preguntar cualquier aspecto relacionado con el proyecto y el projectSponsor podrá contestar (si quiere) las preguntas planteadas. El sistema deberá llevar un historial de la conversación

![Disenio](img/Disenio6.png)


**GET** /m-p-freelancer-api/api/agreements/:idProject/agreementsStatusOpen
* **Descripción**: Retorna todos los Agreements en estado Abierto para un proyecto dado
* **Parámetros (parámetros por url)**:
  * idProject: Identificador del proyecto
* **Retorno ejemplo**
```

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


![Disenio](img/Disenio7.png)


**POST** /m-p-freelancer-api/api/agreements/:idAgrement/response
* **Descripción**: Mecanismo mediante el cual un project sponsor puede registrar respuestas asociadas a un Agreement 
* **Parámetros (parámetros por url)**:
  * idAgrement: Identificador del Agreement
* **Parámetros (Body - Form-data)**:
  * response: Descripción de la respuesta
* **Retorno ejemplo**
```
  {
    "successFlag": "true",
    "error": "N/A"
  }
```


* **Observaciones**: El sistema deberá asociar a la respuesta la fecha y hora del evento de registro.


![Disenio](img/Disenio8.png)


## Requerimientos funcional R7	

Cuando un freelancer ha sido seleccionado por el sponsor para llevar a cabo para un servicio se le deberá notificar de la decisión vía correo electrónico. En este caso el proyecto deberá cambiar de estado a “Asignado y en ejecución”.

![Disenio](img/Disenio9.png)


**GET** /m-p-freelancer-api/api/agreements/:idProject/agreementsFreelancer
* **Descripción**: Retorna todos los Agreements para los cuales existe una cotización por parte de un freelancer
* **Parámetros (parámetros por url)**:
  * idProject: Identificador del proyecto
* **Retorno ejemplo**
```

   [
        {
            "name" : "Nombre del freelancer",
            "email": "Email del freelancer",
            "rate": "Calificación global del freelancer",
            "quota": "Cotización hecha por el freelancer"
        },
        {
            "name" : "Nombre del freelancer",
            "email": "Email del freelancer",
            "rate": "Calificación global del freelancer",
            "quota": "Cotización hecha por el freelancer"
        },
    ]

```


![Disenio](img/Disenio10.png)


**POST** /m-p-freelancer-api/api/agreements/:idProject/:idFreelancer/agreementsFreelancer
* **Descripción**: Asigna un proyecto a un freelancer dado
* **Parámetros (parámetros por url)**:
  * idProject: Identificador del proyecto
  * idFreelancer: Identificador del freelancer
* **Retorno ejemplo**
```

   {
    "successFlag": "true",
    "error": "N/A"
  }
```


* **Observaciones**: El agreement cambia de estado y se envían correo electrónicos



## Requerimientos funcional R8	

Cuando una solicitud de servicio cambia de estado a “Asignado y en ejecución” el sistema deberá notificar, vía correo electrónico, a los contratistas no seleccionados.

Este requerimiento no implica el desarrollo de una nueva interfaz Web. El requerimiento R8 debe ser implementado en conjunto con el requerimiento R7