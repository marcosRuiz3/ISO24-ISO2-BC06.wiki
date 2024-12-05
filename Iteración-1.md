

| Requisitos | Descripción                                                                 |
|--------|------------------------------------------------------------------------------|
| R.F.0  | Login y autenticación   |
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
| R.F.0 | CDU 0  | 1         |1            | 2        | 3       |  30            | 4        |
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
| R.F.0 | CDU 0  | 1         |1            | 2         | 15       |  30            | 2        |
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



### Planificación fases

![Alt](https://github.com/marcosRuiz3/ISO24-ISO2-BC06/blob/resources/TablaIT4.png?raw=true)


### Requisitos
Nombre: login y autenticación 

Descripción: esta funcionalidad permite a los usuarios autenticarse en el sistema mediante sus credenciales 

Para ello el usuario debe estar registrado en el programa y deberá de ser uno de los tipos de usuario que están definidos en el sistema. El servidor se encargará de darle acceso al usuario si se ha registrado o ha accedido con éxito. 


### Análisis
A continuación, hemos realizado el diagrama de análisis correspondiente 
![Alt](https://github.com/marcosRuiz3/ISO24-ISO2-BC06/blob/resources/DiagramaComunicacionit1.png?raw=true)

### Diseño
Hemos realizado el diagrama de clases de diseño de la funcionalidad de Iniciar Sesión. 

Este diseño sigue una arquitectura en capas que separa claramente la lógica de presentación, dominio y persistencia.  

En el lado del cliente, la funcionalidad afecta a todos los tipos de usuario que existen, por lo que hemos decidido incorporar esta funcionalidad en el sistema de Usuario, que será común a todos.  Mientras que, en el lado del servidor, necesitamos saber qué tipo de usuario es el que ha iniciado sesión en el sistema para darle unos permisos u otros.

Diagrama por parte del cliente 

![Alt](https://github.com/marcosRuiz3/ISO24-ISO2-BC06/blob/resources/DiagramaClaseIT1Cliente.png?raw=true)

Diagrama por parte del servidor 

![Alt](https://github.com/marcosRuiz3/ISO24-ISO2-BC06/blob/resources/DiagramaClaseIT1Server.png?raw=true)