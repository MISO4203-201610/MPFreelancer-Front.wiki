## Análisis de las conclusiones del ciclo No. 1

1. Se encontraron falencias frente al correcto uso de Git, por tal motivo se acuerda una reunión cuyo fin sea la explicación del funcionamiento del Git y cómo resolver conflictos.

  **Análisis y resultados**: Para el ciclo No. 2 se da una capacitación sobre el manejo básico del repositorio git y el cual comprendió los siguientes aspectos básicos:
  * Cómo trabajar sobre la rama personal.
  * Cómo hacer commit y push en la rama personal
  * Cómo hacer un pull del repositorio remoto
  * Cómo hacer merge con la rama development
  * Cómo resolver conflictos
2. Para el ciclo No. 2 en adelante se optará por la incorporación de un GIT FLOW en el cual existirán las siguientes ramas: (i) master, (ii) develop, (iii) features y (iv)hotfixes. Cada miembro del equipo trabajará bajo su rama feature y se llevará un merge con develop. Solo hasta que el líder de calidad apruebe se llevará un merge con la rama master.

  **Análisis y resultados**: Para el ciclo No. 2 se adopta una estrategia un poco menos elaborada pero ampliamente efectiva para el manejo del repositorio GIT: se han creado ramas por cada miembro del equipo de trabajo tal como se muestra en la siguiente imagen.

  ![image](https://cloud.githubusercontent.com/assets/2312513/13795504/3866d990-eacf-11e5-81e0-43720c28b8f9.png).
  
  Las reglas de trabajo establecidas fueron las siguientes (i) Todo desarrollador trabaja exclusivamente sobre su rama, (ii) Todo desarrollador es el encargado de hacer merge con la rama development y (iii) los roles de integrador están a cargo de hacer merge con master.
3. Se encuentran ciertas falencias en el manejo de JPA y las relaciones many2many, one2many y many2one. Para salir adelante con esta tecnología se acuerda otra reunión con el fin de aclarar todas las dudas que existan y con ello poder ejecutar los siguientes requerimientos de forma más efectiva.

  **Análisis y resultados**: En el ciclo No. 2 se llevó a cabo una capacitación para la correcta implementación de relaciones OneToMany y ManyToOne. en particular, se llevó a cabo una explicación detallada con el siguiente ejemplo: 

  ![image](https://cloud.githubusercontent.com/assets/2312513/13795614/ea4fc144-eacf-11e5-92f9-f0995e2e0914.png)

4. Se acuerda una nueva regla de trabajo: No se llevarán a cabo acciones de push al repositorio sin que existan pruebas de funcionamiento básico y despliegue efectivo.

  **Análisis y resultados**: Es necesario seguir trabajando en este tema. La plataforma Travis muestra los siguientes reportes.

  ![image](https://cloud.githubusercontent.com/assets/2312513/13795651/1709eb24-ead0-11e5-873c-d4c394838536.png)

5. Todos los días se llevará a cabo análisis de la deuda técnica por medio de los reportes de Sonar Qube

  **Análisis y resultados**: El Sonar Qube se convirtió en una herramienta de análisis en el cual el equipo evaluaba de manera diaria la deuda técnica y la calidad del código implementado por medio del índice de cobertura de pruebas.
6. A la fecha existen 6 días y una hora de deuda técnica. De esta deuda técnica 48 Issues con críticos y 95 Issues son mayores. Por lo tanto, el grupo decide resolver los 48 Issues críticos antes de iniciar el ciclo No. 2.

  **Análisis y resultados**: A la fecha existe una deuda técnica de 3 días y 3 horas tal como se muestra en la siguiente gráfica.

  ![image](https://cloud.githubusercontent.com/assets/2312513/13795688/55ef64a4-ead0-11e5-824c-aa5dcd485a6d.png)

  Por otro lado, la cobertura de pruebas asciende al 59.6%

  ![image](https://cloud.githubusercontent.com/assets/2312513/13795705/639cac24-ead0-11e5-9ddd-7f5611cee8a1.png)

7. Actualmente, la plataforma de integración continua Travis está reportando errores en la ejecución de las pruebas automáticas aún cuando la solución se está desplegando correctamente. La prioridad de inicio del ciclo No. 2 es corregir el código asociado a las pruebas automáticas para así garantizar una correcta interpretación de los indicadores de ejecución de Travis.

  **Análisis y resultados**: Al final del ciclo No. 2 la plataforma de integración contínua Travis reporta una ejecución exitosa de pruebas sobre las ramas develop y master del proyecto.

  ![image](https://cloud.githubusercontent.com/assets/2312513/13795773/c37dc7b8-ead0-11e5-9cc6-48fd7e575303.png)

## Revisar los riesgos del proyecto

Para el ciclo dos de desarrollo se han identificado 7 riesgos. Cada riesgo y sus respectivas medidas de mitigación se especifican a continuación:
* **Manejo de Git (Probabilidad de ocurrencia Alta e impacto Alto)**
  * Se acuerda una reunión cuyo fin sea la explicación del funcionamiento del Git y cómo resolver conflictos.
  * Análisis, estudio y ejemplos de Git
  * Cada integrante generaría un backup individual
  * El miembro con rol integrador generará releases cada 3 días directamente en el GitHub con el objetivo de mantener una versión funcional de la solución.
  * Se capacita al rol integrador para la generación de releases.
  * Se capacita al equipo en el manejo de GitFlow
  * Se propone la creación de releases sobre la rama development
* **El equipo no trabaja de manera organizada y coordinada (Probabilidad de ocurrencia Alta e impacto Alto)**
  * Seguimiento al plan de trabajo.
  * Compromiso de seguimiento de reuniones jueves y sábado con las personas que se encuentren disponibles en el horario acordado para la reunión.
  * Cambio de responsabilidad de líder a Fernando y Ernesto con el objetivo de hacer seguimiento diario vía Whatsapp u otros medios.
* **Implementación y ejecución de pruebas en el BackEnd (Probabilidad de ocurrencia Alta e impacto Alto)**
  * Capacitaciones en el framework de implementación y ejecución de pruebas del backend
* **Implementación y ejecución de pruebas en el FrontEnd (Probabilidad de ocurrencia Alta e impacto Alto)**
  * Capacitaciones en el framework de implementación y ejecución de pruebas del frontend
* **El equipo no tiene un entendimiento suficiente sobre la arquitectura y las tecnologías del proyecto. (Probabilidad de ocurrencia Alta e impacto Alto)**
  * Resolver dudas con monitor.
  * Realización de talleres adicionales.
  * Leer documentación de gitbook.
  * Organizar capacitaciones internas sobre el manejo de Angular, GIT y JPA
* **Manejo de los ambientes de desarrollo (Probabilidad de ocurrencia Alta e impacto Alto)**
  * Para los ambientes de desarrollo varios integrantes del equipo optaron por el uso de máquinas virtuales. En este caso se sugiere utilizar una máquina local.
* **El equipo no entiende los requerimientos (Probabilidad de ocurrencia Baja e impacto Alto)**
  * Leer documento de requerimientos
  * Reuniones de aclaración de alcance de requerimientos
  * Reuniones de seguimiento

## Identificación de requerimientos

Se definieron los siguientes requerimientos para el Ciclo 2.

| Requerimiento | Responsable |
|----------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------|
| Como sponsor quiero tener una opción en mi usuario para poder asociar sprints a mis proyectos. | Alex Chacón |
| Como freelancer quiero ver todos los proyectos a los cuales he aplicado. | Camilo Niño |
| Enriquecer la entidad WorkExperience con los campos “Precio”, “Rate” y “URL”.  Además como FreeLancer quiero ver, crear, modificar y eliminar todos mis curriculums. | Maria Fernanda Calderón |
| Como FreeLancer quiero ver, crear, modificar y eliminar todos mis curriculums. | Pedro Fernando Gutierrez |
| Como freelancer quiero ver, crear, modificar y eliminar todas mis entradas de blogs. | Ernesto Nobmann |

## Criterios de selección de requerimientos para el ciclo No. 2

La elección de los requerimientos fue realizada de acuerdo a los siguientes criterios:

* Impacto y valor para el cliente: de acuerdo al enunciado se han seleccionado los requerimientos funcionales que más valor le dan al cliente. Estos requerimientos fueron valorados y estimados por cada miembro del equipo de trabajo.

* Los requerimientos seleccionados están ampliamente relacionados con la línea de trabajo definida para el ciclo No. 1. Es decir, cada miembro del equipo trabajo sobre la continuación de requerimientos del ciclo No. 1
