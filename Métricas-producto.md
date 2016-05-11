* [Líneas de código](#líneas-de-código)
* [Análisis de requerimientos](#análisis-de-requerimientos)
* [Pruebas](#pruebas)
* [Calidad](#calidad)

# Líneas de código

Totalizar las líneas de código incluidas en el ciclo No. 4.

_**Lógica de negocio**_

* _Front end_: 536 LOC
* _Back end Api_: 154 LOC 
* _Back end Logic_: 350 LOC

_**Pruebas**_

* _Front end_: 125 LOC
* _Back end Api services_: 26 LOC 
* _Back end Logic_: 85 LOC
* _Back end Persistence_: 99 LOC 


_**Totalizacion lineas del producto en  todos los ciclos**_

Capa | No. de Líneas
------------ | -------------
Front | 615
Servicios | 325
Back | 1.162
Pruebas | 1.308


# Análisis de requerimientos

Reportar el porcentaje de requerimientos completos implementados


|     Id     |                                                  Descripción      | Porcentaje de avance|
|:------------------:|:----------------------------------------------------------:|------------:|
|     R6    |  El sistema debe permitir que se establezca contacto entre un freelancer y un projectSponsor en el marco de un proyecto dado y que se encuentra en estado abierto. En esta comunicación el freelancer podrá preguntar cualquier aspecto relacionado con el proyecto y el projectSponsor podrá contestar (si quiere) las preguntas planteadas. El sistema deberá llevar un historial de la conversación     | 100% | 
|     R7    | Cuando un freelancer ha sido seleccionado por el sponsor para llevar a cabo para un servicio se le deberá notificar de la decisión vía correo electrónico. En este caso el proyecto deberá cambiar de estado a “Asignado y en ejecución”.  | 100% |
|  R8 |               Cuando una solicitud de servicio cambia de estado a “Asignado y en ejecución” el sistema deberá notificar, vía correo electrónico, a los contratistas no seleccionados.             | 100% |
| R9 |     El sistema debe ofrecer al administrador, el servicio de ver los usuarios registrados en la aplicación y sus roles.     | 100% |
| R10 |      De igual manera el administrador puede habilitar o deshabilitar usuarios que tengan un comportamiento no apto en el marketplace.     | 100% |
| R11 |     El sistema debe permitir a los freelancers la opción de crear un blog. En el blog pueden colocar una descripción más detallada de sus habilidades y experiencia o simplemente publicar algún tema que le llame la atención.     | 100% |

# Pruebas

El desarrollo de las pruebas se planeó y ejecutó de forma independiente para el Front End y el Back End. Los resultados de esta etapa de desarrollo fueron los siguientes:

### Planeación y ejecución de pruebas
![Test](img/testBE2.PNG)

* _**Front end**_: Tiempo total de implementación 13 Horas 49 Minutos 
![Test](img/testFE1.PNG)

* _**Back end**_ : Tiempo total de implementación 10 Horas 23 Minutos 
![Test](img/testBE1.PNG)

### Cubrimiento de pruebas

* A continuación se detalla el cumplimiento de pruebas tanto para Front como para Back

    * Cobertura del 55.4% en el Front _**(Objetivo propuesto al inicio del ciclo: 70%)**_
    * Cobertura del 62.4% en el Back _**(Objetivo propuesto al inicio del ciclo: 70%)**_


![img](img/c3-13.png)

![img](img/c3-14.png)

#Calidad

Los costos de calidad están divididos en prevención de defectos y corrección de defectos. Por un lado, para la primera categoría, se obtienen costos de  24 horas y 12 minutos. Por otro lado, se obtienen costos de 15 horas y 12 minutos. Esto nos deja un _**total de inversión de 39 horas y 24 minutos**_

### Costos de calidad para la prevención de defectos

Costos asociados a las actividades de revisión de código, inspección de código y elaboración de pruebas:

    * Fernanda Calderón: 3 Horas 53 Minutos
    * Camilo Niño: 7 Horas 34 Minutos
    * Nicolás Bonet: 6 Horas 30 Minutos
    * Alex Chacón: 6 Horas 15 Minutos

> _**Total de inversión en la prevención de defectos: 24 horas y 12 minutos**_

Estos datos están soportados por la siguiente información tomada del Teamwork:

   > Costos de calidad para la prevención de defectos en el Backend 


![Test](img/testBack.png)

   > Costos de calidad para la prevención de defectos en el Frontend


![Test](img/testFront.PNG)


### Costos de calidad para la corrección de defectos

Costos asociados a la corrección de defectos después de las revisiones de aseguramiento de calidad:

    * Fernanda Calderón: 1 Hora 02 Minutos
    * Camilo Niño: 2 Horas 20 Minutos
    * Nicolás Bonet: 2 Horas 30 Minutos
    * Alex Chacón: 9 Horas 20 Minutos

> _**Total de inversión en la corrección de defectos: 15 horas y 12 minutos**_

Estos datos están soportados por la siguiente información tomada del Teamwork:


   > Costos asociados a la revisión y al aseguramiento de la calidad 

![Test](img/repTest1.png)


   > Costos asociados a la corrección de defectos 

![Test](img/repTest2.png)