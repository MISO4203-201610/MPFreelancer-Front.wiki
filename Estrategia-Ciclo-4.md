# Estimación de tamaño y esfuerzo

Estimar el tamaño y el esfuerzo para el nuevo ciclo como se explicó en clase utilizando los históricos propuestos con el punto adicional de su proyecto.

## Tamaños relativos

Se presenta la siguiente tabla de tamaños relativos para cada uno de los frentes de desarrollo (Front, Services y Back) resultado de estimaciones históricas de pasadas proyectos con las siguientes consideraciones:


* Front

    * Muy pequeño: validación de campo.
    * Pequeño: crear campo con validación.
    * Mediano: crear de interfaz de la relación de una entidad
    * Grande: crear todos los campos de una entidad.
    * Muy grande: crear interfaz para crear una entidad y sus relaciones.

* Services

    * Muy pequeño:agregar campo mapeado.
    * Pequeño: agregar una relación mapeada.
    * Mediano: crear conversor de una entidad.
    * Grande: crear operación de servicio.
    * Muy Grande: crear servicio CRUD de una entidad.

* Back

    * Muy pequeño:agregar campo de entidad.
    * Pequeño: agregar una relación relación de una entidad.
    * Mediano: crear mapeo de una entidad.
    * Grande: crear operación de negocio.
    * Muy Grande: crear capas de negocio de una entidad.


|       |     Muy Pequeño (MP)    |       Pequeño (P)        | Mediano (M) | Grande (G) |  Muy Grande (MG) |
|:-----:|:-----------------------:|:------------------------:|:-----------:|:----------:|:----------------:|:
|  Front     |    20     |          80            |     150     |     300     |    450          |
|  Services     |    30     |          50            |     100     |     150     |    200          |
|  Back     |    100     |          250            |     350     |     400     |    500          |


## Clasificación de requerimientos

Para los requerimientos identificados como desarrollables se estima su posible tamaño para cada uno de los frentes.

|   Requerimiento    |     Front    |       Servicio        | Back |
|:-----:|:-----------------------:|:------------------------:|:-----------:|:
|  R6     |    G     |          G            |     G     |     
|  R7     |    MP     |          P            |     M     |  
|  R8     |    MP     |          P            |     M     |    
|  R9     |    M     |          M            |     M     |    
|  R10     |    M     |          M            |     M     |    
|  R11     |    G     |          G            |     G    |    


## Cálculo LOCS de acuerdo con la clasificación

Se realizan los cálculos de los tamaños estimados y las líneas de código estimadas

|   Front    |     Totales    |   LOCs | Servicios|Totales |LOCs |Back |Totales |LOCs |
|:-----:|:----------:|:------------:|:-----------:|:-----------:|:-----------:|:-----------:|:-----------:|:-----------:|:
|  **MP**     |    2     |  40          |     **MP**     |  0  | 0      | **MP**     | 0| 0  |
|  **P**     |     0     |  0           |     **P**     |   2  | 100    | **P**      | 0| 0|
|  **M**     |    2     |   300         |     **M**     |   2  | 200    | **M**      | 4| 1400|
|  **G**     |    2     |   600         |     **G**     |   2  | 300    | **G**      | 2| 800|
|  **MG**     |    0     |  0           |     **MG**     |  0  | 0      | **MG**     | 0| 0|
|       |          |    _**940**_   |          |       | _**600**_   |   |  | _**2200**_|

## Tamaños Totales estimados

* **Front**: 940 LOCs
* **Services + Back**:	2800 LOCs 

## Estimación de tiempo
Usando el método Probe, aplicando formulaciones para el cálculo de la regresión lineal, obtenemos los siguientes datos:


|   Proyecto |     Tamaño LOCS|   Horas| Rango|%Rango |LPI= Estimado -Rango |UPI= Estimado +Rango
|:-----:|:----------:|:------------:|:-----------:|:-----------:|:-----------:|:-----------:|:
|  **Front**     |    940     |  73          |     3.53     |  2054%  | 69.00      | 76.07     |


![EstimacionFront](img/Estimacion1.png)

|   Proyecto |     Tamaño LOCS|   Horas| Rango|%Rango |LPI= Estimado -Rango |UPI= Estimado +Rango
|:-----:|:----------:|:------------:|:-----------:|:-----------:|:-----------:|:-----------:|:
|  **Back**     |    2800     |  67          |     45     |  148%  | 21.66      | 112.21     |

![EstimacionBack](img/Estimacion2.png)


# Riesgos

Volver a valorar los riesgos teniendo en cuenta los cambios de integrantes y los de requerimientos.

![Risk1](img/r1.png)
![Risk2](img/r2.PNG)
![Risk3](img/r3.PNG)
![Risk4](img/r4.PNG)
![Risk5](img/r5.PNG)


# Milestones 

Definir los milestones para cada semana (3 semanas) del ciclo 4 teniendo en cuenta las nuevas tareas de cálculo de costos

![Milestones](img/c4-1.png)

#Calidad

Precisar cómo se va  a medir los costos de calidad.

# Riesgos

Volver a valorar los riesgos teniendo en cuenta los cambios de integrantes y los de requerimientos.

![Risk1](img/r1.png)
![Risk2](img/r2.PNG)
![Risk3](img/r3.PNG)
![Risk4](img/r4.PNG)
![Risk5](img/r5.PNG)


# Milestones 

Definir los milestones para cada semana (3 semanas) del ciclo 4 teniendo en cuenta las nuevas tareas de cálculo de costos

![Milestones](img/c4-1.png)

#Calidad

Precisar cómo se va  a medir los costos de calidad.

En la planeación del Ciclo No. 4 se definieron 3 etapas relacionadas con la calidad del producto:

* Ciclo No. 4 Pruebas
* Ciclo No. 4 Revisión y aseguramiento de calidad
* Ciclo No. 4 Ajustes

Estas tres etapas serán ejecutadas en la semana No. 3 del ciclo con los siguientes detalles y características:

## Ciclo No. 4 Pruebas

![CostosDeCalidad](img/calidad1.png)

## Ciclo No. 4 Revisión y aseguramiento de calidad

![CostosDeCalidad](img/calidad2.png)

## Ciclo No. 4 Ajustes

![CostosDeCalidad](img/calidad3.png)

