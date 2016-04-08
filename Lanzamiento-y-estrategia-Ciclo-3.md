# Lanzamiento

Cada integrante del equipo realizó un análisis individual de los objetivos generales y luego en la reunión de grupo se discutieron, revisaron y entendieron cada uno de estos objetivos teniendo en cuenta los siguientes puntos:

* Objetivos Generales para el Equipo:

  * Definir los objetivos del ciclo 3 de acuerdo con el plan de mejora del ciclo 2
  * Analizar y seleccionar un conjunto de requerimientos para el ciclo 3 a partir de los propuestos por el cliente.
  * Producir un incremento funcional en la aplicación que incluya pruebas automatizadas de todas las capas y que se evidencie en los  indicadores de cubrimiento. 
  * Mantener actualizada la matriz de requerimientos funcionales del ciclo
  * Estimar el tiempo de construcción de los artefactos del ciclo 3 del producto utilizando Probe
  * Realizar una planeación semanal y hacer seguimiento utilizando la técnica de valor ganado

Cada miembro del equipo realizó una revisión y entendimiento de los objetivos de los integrantes teniendo en cuenta los siguientes puntos:

* Objetivos Integrantes

  * Incluir en su plan de acción acciones de mejora que respondan constructivamente con la evaluación de pares.
  * Participar, colaborar, proponer, atender las reuniones, seguir cumpliendo las reglas de funcionamiento y propender porque el plan de mejora del ciclo 2 se incluya en las acciones del ciclo 3
  * Entender los objetivos del ciclo 3
  * Participar en la adaptación de los nuevos integrantes del grupo o con su nuevo grupo.
  * Mantener actualizada la matriz de requerimientos
  * Registrar los tiempos invertidos en las tareas.

## Objetivos de mejora

Se establecieron los siguientes objetivos de mejora con sus respectivas métricas.

| **Objetivos de mejora del Equipo** | **Métrica** |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------|
| Mejorar el seguimiento de tareas, actividades, compromisos y responsables. (Estrella de mar Ciclo 2) | <ul><li>>= a 6 reuniones en el ciclo 3.</li><li>Reuniones de seguimiento diarias durante todo el ciclo, con la participación de todos los integrantes.</li></ul> |
| Mejorar la Planeación. Realizar una planeación detallada en el Team. (Estrella de mar Ciclo 2) | Disminuir Misceláneos en un 35% |
| Potenciar en el grupo los conocimientos sobre las tecnologías, arquitectura y herramientas utilizadas; apoyados en la experiencia de cada integrante con el fin de realizar  capacitaciones internas. | <ul><li>Encuestas con retroalimentación de las capacitaciones.</li><li>Porcentaje de cumplimiento en la implementación de los requerimientos de cada integrante.</li></ul>|
| Mejorar la calidad de lo que se produce mediante el control de la deuda técnica e indicador de cubrimiento. | <ul><li>Disminuir deuda técnica al 70% en front y back</li><li>Indicador de Cubrimiento</li></ul> |

# Estrategia

## Requerimientos seleccionados

Realizamos una estimación inicial de la implementación de los requerimientos utilizando el método de juicio de expertos (Delphi), siguiendo las instrucciones Método Delphi, los resultados se encuentran en el [documento compartido](https://docs.google.com/spreadsheets/d/1khqj3nz06yL5oHMXlH3UGyN-Owms-OeNfm44bcYRPuk/edit?usp=sharing). La priorización de cada uno de los requerimientos se realizó  teniendo en cuenta los siguientes aspectos:

* **Distribución del trabajo**: Se tuvo en cuenta que la estimación de tiempos para los requerimientos del ciclo 3 y 4 fuera aproximadamente la misma.

* **Valor para el cliente**: Se planteó hacer dos entregables importantes al clientes. Para el ciclo 3 , entregar la una nueva funcionalidad para la solicitud de nuevos proyectos . Finalmente para el ciclo 4, el envío de correos y la generación de blogs por parte de los usuarios.

* **Estimación**: A partir de la estimación realizada por cada uno de los integrantes del equipo, se calculó un promedio del tiempo requerido para ejecutar la totalidad de los requerimientos. Con ese cálculo se logró hacer una distribución de las horas diarias requeridas para el desarrollo por cada miembro del equipo durante las seis semanas que comprenden los ciclo 3 y 4, dando un valor de  tres horas aproximadamente. ![image](https://cloud.githubusercontent.com/assets/2312513/14370914/f7d553a8-fcf7-11e5-9538-2610b36465bf.png)

* **Mitigación de Riesgos**: Teniendo en cuenta los riegos se asignaron menos requerimientos al ciclo tres con el fin de poder dedicar tiempo a la curva de aprendizaje en la generación de pruebas a nivel de frontEnd y a la reducción de la deuda técnica.


## Plan de calidad

Teniendo en cuenta los resultados de ciclos anteriores, se establece el siguiente plan de calidad de software.

* Se establecen las siguientes directrices respecto a los resultados de SonarQube:

   * **Deuda técnica**: Para asegurar que la deuda técnica no sea mayor, se realizará un seguimiento con las herramientas proveídas por SonarQube, comparando cada rama en un antes y después de subir la información a Github, asegurándose de mantener la disminución de la deuda técnica por debajo el 30%, esto deberá quedado anexado en la tarea de Teamwork.
   * **Cobertura de pruebas**: Los miembros del equipo se comprometen a que la cobertura al finalizar el ciclo será del 70%.
   * **Revisión y corrección de issues**: Similar al ciclo anterior, cada miembro tomará 5 issues los cuales deberá resolver en el transcurso del ciclo.

* Respecto a temas de versionamiento se define:

  * Debido a inconvenientes en el ciclo anterior, el último día en el que se pueden subir cambios será el día domingo, esto para que el lunes se pueda realizar el proceso de merge a la rama master y creación de documentos de análisis.

## Replanteamiento de los riesgos

De acuerdo a los riesgos identificados en el ciclo No. 2, el desarrollo global del producto y las características del equipo de trabajo se replantea el plan de riesgo del ciclo No. 3 de la siguiente manera:

| ID | FUENTE | PROBABILIDAD | IMPACTO | PLAN DE MITIGACIÓN |
|----|-----------------------------------------------------------------------------------------------------------------|--------------|---------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1 | El equipo no está cumpliendo con las reuniones de seguimiento | 90% | Alto | <ul><li>Actualmente, las reuniones de trabajo se programaron para los días jueves y los sábados. Sin embargo, las reuniones de los sábados no se están llevando a cabo lo cual representa un riesgo de alto impacto en las etapas finales del proyecto.</li> <li>Se propone una reunión de seguimiento adicional el día domingo a las 7:00 p.m. con el objetivo de analizar el avance del proyecto y resolver dudas de implementación y preguntas relacionadas con la metodología de desarrollo</li></ul>|
| 2 | Implementación y ejecución de pruebas en el FrontEnd | 90% | Alto | <ul><li>Todos los miembros del equipo de trabajo deberán tomar la capacitación de pruebas de front end dada por la monitoría del curso.</li><li>Un miembro del equipo de trabajo estará encargado de solucionar dudas relacionadas con la pruebas de la capa de front end</li></ul> |
| 3 | Implementación y ejecución de pruebas en el BackEnd | 90% | Alto | <ul><li>Se deberán corregir las pruebas de backend que fallaron en el ciclo No. 2</li><li>Se deberá dar nuevamente una capacitación en pruebas de BackEnd.</li><li>Un miembro del equipo deberá estar monitoreando la plataforma travis con el objetivo de alertar al equipo de desarrollo en el momento en que alguna de las pruebas falle.</li><li>Este miembro del equipo también será responsable de ayudar a corregir el error reportado. </li></ul>|
| 4 | Manejo del repositorio de fuentes  Git | 50% | Alto | <ul><li>Cada miembro del equipo deberá utilizar SourceTree y se deberá implementar GitFlow para el desarrollo de las nuevas funcionalidades.</li><li>No se recomienda utilizar las herramientas de manejo de control de versiones embebidas en el IDE de desarrollo.</li></ul> |
| 5 | Aumento de la deuda técnica relacionada con la cobertura de código asociada a las pruebas de FrontEnd y BackEnd | 90% | Alto | <ul><li>Cada miembro del equipo estará encargado de implementar las pruebas de FrontEnd y BackEnd y deberá garantizar que la cobertura de código de estas pruebas se ve reflejada en la plataforma Sonar.</li><li>Un miembro del equipo controlará la cobertura de código de Sonar y alertará a los demás miembros en las reuniones de seguimiento</li></ul> |

## Presentación

Se creó presentación en Prezi la cual puede ser vista en el siguiente [link](https://prezi.com/oxcjtxh4bt6g/software-designr/?utm_campaign=share&utm_medium=copy).