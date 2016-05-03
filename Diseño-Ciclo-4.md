# Diseño relacionado con el Administrador

## Requerimientos funcional R9	

El sistema debe ofrecer al administrador, el servicio de ver los usuarios registrados en la aplicación y sus roles.

![Disenio](img/Disenio11.png)


**GET** /m-p-freelancer-api/api/users/**:idProject**/totalSkills 
* **Descripción**: Retorna todos los usuarios registrados en el sistema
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


## Requerimientos funcional R10	

De igual manera el administrador puede habilitar o deshabilitar usuarios que tengan un comportamiento no apto en el marketplace.

![Disenio](img/Disenio12.png)

# Diseño relacionado con el Freelancer

## Requerimientos funcional R6

El sistema debe permitir que se establezca contacto entre un freelancer y un projectSponsor en el marco de un proyecto dado y que se encuentra en estado abierto. En esta comunicación el freelancer podrá preguntar cualquier aspecto relacionado con el proyecto y el projectSponsor podrá contestar (si quiere) las preguntas planteadas. El sistema deberá llevar un historial de la conversación.

![Disenio](img/Disenio1.png)

![Disenio](img/Disenio2.png)

![Disenio](img/Disenio3.png)

![Disenio](img/Disenio4.png)

![Disenio](img/Disenio5.png)

## Requerimientos funcional R11	

El sistema debe permitir a los freelancers la opción de crear un blog. En el blog pueden colocar una descripción más detallada de sus habilidades y experiencia o simplemente publicar algún tema que le llame la atención.

![Disenio](img/Disenio13.png)

# Diseño relacionado con el Project Sponsor


## Requerimientos funcional R6

El sistema debe permitir que se establezca contacto entre un freelancer y un projectSponsor en el marco de un proyecto dado y que se encuentra en estado abierto. En esta comunicación el freelancer podrá preguntar cualquier aspecto relacionado con el proyecto y el projectSponsor podrá contestar (si quiere) las preguntas planteadas. El sistema deberá llevar un historial de la conversación

![Disenio](img/Disenio6.png)

![Disenio](img/Disenio7.png)

![Disenio](img/Disenio8.png)


## Requerimientos funcional R7	

Cuando un freelancer ha sido seleccionado por el sponsor para llevar a cabo para un servicio se le deberá notificar de la decisión vía correo electrónico. En este caso el proyecto deberá cambiar de estado a “Asignado y en ejecución”.

![Disenio](img/Disenio9.png)

![Disenio](img/Disenio10.png)


## Requerimientos funcional R8	

Cuando una solicitud de servicio cambia de estado a “Asignado y en ejecución” el sistema deberá notificar, vía correo electrónico, a los contratistas no seleccionados.

Este requerimiento no implica el desarrollo de una nueva interfaz Web. El requerimiento R8 debe ser implementado en conjunto con el requerimiento R7