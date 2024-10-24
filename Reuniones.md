#  Reunión 14/10/24 (17:30 - 18:45) Análisis e identificación de los requisitos.

## 1. Participantes: 

Marcos Ruiz Barrajón 

Darío López García 

Adrián Alameda Alcaide 

Samuel Vicente Valiente López 

Álvaro García Martínez 

Pedro Vizcaíno Arroyo 

## 2. Objetivo de la reunión: Identificación de los requisitos del proyecto 

 

En primer lugar, vamos a describir las funcionalidades que debe cubrir el sistema en su primera versión. 

• Elaborar un mapa de activos de datos de la organización  

• Documentar los procesos de negocio en los que se usan esos datos  

• Identificar y documentar los requisitos de datos.  

• Identificar quien está implicado en los proyectos de los datos.  

• Clasificar los datos en categorías tales como confidenciales, no confidenciales, …   

• Definir dominios de datos como categorías grandes donde englobar varios conjuntos, como, por ejemplo, RRHH, contabilidad, operaciones, etc.   

• Permitir compartir y gestionar los permisos de compartición/autorización del uso del dato, con un canal de comunicación entre propietarios y consumidores.   

• Crear nuevos metadatos de negocio, técnicos y operativos para rellenar esos glosarios, catálogos y diccionarios de datos.  

• Disponer de un sistema de solicitud, alertas y avisos sobre los conjuntos de datos de los que somos propietarios o a los que solicitamos acceso  

• Descubrir datos contenidos en las bases de datos de la organización mediante la gestión de las conexiones a repositorios de datos con conectores (JDBC, ODBC, etc.)  

• Describir los datos mediante los metadatos correspondientes a nivel conceptual, lógico y físico  

• Describir el ciclo de vida del dato en los sistemas de información de la organización a través del linaje del dato 

 

En cuanto al tipo de arquitectura de MDX, será una herramienta multidispositivo y en formato cliente-servidor. 

A continuación, realizaremos un análisis de todos los requisitos del sistema y escogeremos los más relevantes. 

Para establecer la línea base de la arquitectura tendremos que llevar a cabo primero una serie de requisitos que serán los siguientes. Una vez realizados estos requisitos se dará por finalizada la fase de elaboración del proyecto. 

 

•  Permitir compartir y gestionar los permisos de compartición/autorización del uso del dato, con un canal de comunicación entre propietarios y consumidores.  

•  Descubrir datos contenidos en las bases de datos de la organización mediante la gestión de las conexiones a repositorios de datos con conectores (JDBC, ODBC, etc.). 

•  Describir los datos mediante los metadatos correspondientes a nivel conceptual, lógico y físico. 

 

Posteriormente, haremos el análisis de los requisitos funcionales que tiene cada tipo de usuario, de los cuales creemos más relevantes los siguientes… 

 

## 3. Propietarios de los datos: 

•  Configurar los proyectos para la creación de un mapa de activos de datos para uno o varios procesos de negocio.  

•  Seleccionar e incorporar a los implicados de los datos como colaboradores específicos de un proyecto habilitándoles en la ejecución de cada uno de proyectos, describiendo los aspectos de seguridad que deben tener para acceder a los datos. 

## 4. Implicados en los datos: 

•  Proponer datos al mapa de datos. 

•  Proponer metadatos para los datos identificados, pudiendo llegar a usar las funcionalidades de descubrir datos en los repositorios de datos. 

 

## 5. Gestores de Seguridad: 

•  Administrar los permisos de acceso a los distintos tipos de usuario (implicados, gestores, …) para que puedan acceder a los recursos gestionados por la herramienta. 

Gestores de Calidad de Datos: 

•  Realizar las pertinentes mediciones y evaluaciones de calidad de datos sobre los mapas de activos de datos. 

Usuarios de los Metadatos: 

•  Acceder a los metadatos y a los distintos tipos de activos considerando las restricciones de seguridad que pueden tener.  

 

Una vez ya seleccionados los requisitos del sistema pasaremos a realizar la planificación del proyecto que llevaremos a cabo en la próxima reunión. 

# 2ª Reunión Domingo 20 de Octubre (20:00 - 22:00) Elaboración de restricciones, planificación y calendario del proyecto.
## 1. Restricciones: 

* Contamos con un equipo de 6 personas. 

* El proyecto comenzó el día 14 de octubre. 

* Trabajaremos 40h laborables 

* Dependiendo de las necesidades, trabajaremos  

* El proyecto debe estar finalizado para el día 20 de diciembre. 

* Las tareas se realizarán al menos entre dos personas. 

* Varias tareas pueden solaparse a lo largo del tiempo. 

* Un Requisito Funcional se mapeará en un solo Caso de Uso (1:1) 

* Un Caso de Uso se realizará en una y solo una iteración (1:1) 

* La línea base de la arquitectura quedará definida una vez acabados los tres primeros casos de uso, es decir, la iteración 1, 2 y 3 

* Para dar por finalizada la fase de elaboración tenemos que tener terminados los tres primeros casos de uso. 

* Todos los trabajadores saben hacer de todo. 

* Como la arquitectura del sistema es cliente/servidor con la misma especificación de requisitos de usuario, hay que desarrollar dos sistemas para los que se han identificado sus esfuerzos en las dos siguientes tablas (Tabla Cliente y T. Servidor). 

* Todos los trabajadores cobran 20€/hora  

## 2. Planificación:
| Requisitos | Descripción                                                                 |
|--------|------------------------------------------------------------------------------|
| R.F.1  | Permitir compartir y gestionar los permisos de compartición/autorización del uso del dato…  |
| R.F.2  | Descubrir datos contenidos en las bases de datos de la organización mediante la gestión de las conexiones a repositorios de datos con conectores (JDBC, ODBC, etc.).   |
| R.F.3  | Describir los datos mediante los metadatos correspondientes a nivel conceptual, lógico y físico.   |
| R.F.4  | Configurar los proyectos para la creación de un mapa de activos de datos…   |
| R.F.5  | Seleccionar e incorporar a los implicados de los datos como colaboradores específicos de un proyecto…   |
| R.F.6  | Proponer datos al mapa de datos.   |
| R.F.7  | Proponer metadatos para los datos identificados…  |
| R.F.8  | Administrar los permisos de acceso a los distintos tipos de usuario (implicados, gestores, …) para que puedan acceder a los recursos gestionados por la herramienta.  |
| R.F.9  | Realizar las pertinentes mediciones y evaluaciones de calidad de datos…  |
| R.F.10 | Acceder a los metadatos y a los distintos tipos de activos considerando las restricciones de seguridad que pueden tener.  |

### Cliente

| Req  | CDU    | Prioridad | Requisitos | Análisis | Diseño | Implementación | Pruebas |
|-------|--------|-----------|------------|----------|--------|----------------|---------|
| R.F.1 | CDU 1  | 1         | 2          | 7        | 30     | 50             | 6       |
| R.F.2 | CDU 2  | 1         | 2          | 4       | 15     | 20             | 4       |
| R.F.3 | CDU 3  | 1        | 1          | 3        | 15     | 30             | 2       |
| R.F.4 | CDU 4  | 2         | 3          | 1       | 12     | 15             | 3       |
| R.F.5 | CDU 5  | 2         | 3          | 4        | 7      | 10             | 4       |
| R.F.6 | CDU 6  | 3        | 2         | 3        | 16     | 25             | 5       |
| R.F.7 | CDU 7  | 3         | 2          | 5        | 12     | 15             | 4       |
| R.F.8 | CDU 8  | 4         | 2          | 5        | 12     | 15             | 4       |
| R.F.9 | CDU 9  | 5         | 2          | 5       | 14     | 18             | 5       |
| R.F.10| CDU 10 | 6         | 2          | 5        | 6      | 16             | 2       |



### Servidor

| Req  | CDU    | Prioridad | Requisitos | Análisis | Diseño | Implementación | Pruebas |
|-------|--------|-----------|------------|----------|--------|----------------|---------|
| R.F.1 | CDU 1  | 1         |3            | 9         | 50       |  70            | 8        |
| R.F.2 | CDU 2  | 1         |2           |   5       |  20     |    30          |  5       |
| R.F.3 | CDU 3  | 1         |2            |   3       |   20     |   40           | 4         |
| R.F.4 | CDU 4  | 2         |1            |   4      |    15  |    20            | 3         |
| R.F.5 | CDU 5  | 2         |4            |   5     |    10  |    15           |  5       |
| R.F.6 | CDU 6  | 3         |2            |  3        | 20       |  30           |  7      |
| R.F.7 | CDU 7  | 3         |3            |   5       |  15      |   20            | 4        |
| R.F.8 | CDU 8  | 4         |1            |    4      |  15      |  30            | 5        |
| R.F.9 | CDU 9  | 5         |2            |  7        |  20     |   30             | 6         |
| R.F.10| CDU 10 | 6         |1            |  6        | 10       |  20              | 4        |

### Planificación horas y coste

![Alt](https://github.com/marcosRuiz3/ISO24-ISO2-BC06/blob/resources/Tabla3.png?raw=true)

### Planificación fases

![Alt](https://github.com/marcosRuiz3/ISO24-ISO2-BC06/blob/resources/Tabla4.png?raw=true)



# 3ª Reunión Domingo 27 de Octubre (20:00) Provisional.
## 3. Calendario: 

