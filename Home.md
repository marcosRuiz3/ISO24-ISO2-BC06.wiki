## Bienvenido a la wiki de ISO  Grupo BC06

# 1. Integrantes del equipo
 
 - Marcos Ruiz Barrajón
 - Pedro Vizcaino Arroyo
 - Samuel Valiente López
 - Adrián Alameda Alcaide 
 - Darío López García
 - Álvaro García Martínez

# 2. Actas de reuniones
 - Reunión 14/10/24 (17:30 - 18:45) Elaboración de los requisitos, casos de usos y tareas.

#Participantes: 

Marcos Ruiz Barrajón 

Darío López García 

Adrián Alameda Alcaide 

Samuel Vicente Valiente López 

Álvaro García Martínez 

Pedro Vizcaíno Arroyo 

# Objetivo de la reunión: Identificación de los requisitos del proyecto 

 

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

 

#Propietarios de los datos: 

•  Configurar los proyectos para la creación de un mapa de activos de datos para uno o varios procesos de negocio.  

•  Seleccionar e incorporar a los implicados de los datos como colaboradores específicos de un proyecto habilitándoles en la ejecución de cada uno de proyectos, describiendo los aspectos de seguridad que deben tener para acceder a los datos. 

Implicados en los datos: 

•  Proponer datos al mapa de datos. 

•  Proponer metadatos para los datos identificados, pudiendo llegar a usar las funcionalidades de descubrir datos en los repositorios de datos. 

 

Gestores de Seguridad: 

•  Administrar los permisos de acceso a los distintos tipos de usuario (implicados, gestores, …) para que puedan acceder a los recursos gestionados por la herramienta. 

Gestores de Calidad de Datos: 

•  Realizar las pertinentes mediciones y evaluaciones de calidad de datos sobre los mapas de activos de datos. 

Usuarios de los Metadatos: 

•  Acceder a los metadatos y a los distintos tipos de activos considerando las restricciones de seguridad que pueden tener.  

 

Una vez ya seleccionados los requisitos del sistema pasaremos a realizar la planificación del proyecto que llevaremos a cabo en la próxima reunión. 