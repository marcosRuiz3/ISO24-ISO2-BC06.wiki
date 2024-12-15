# Requisitos
**Nombre:** Descubrir datos contenidos en las bases de datos de la organización mediante la gestión de las conexiones a repositorios de datos con conectores (JDBC, ODBC, etc.). 

**Descripción:** Dicho requisito nos indica que se realizará una conexión a la base de datos de los diferentes repositorios usando la API  ODBC (usada para aplicaciones escritas en C) y JDBC (usada para aplicaciones escritas en java), también es imprescindible el uso de un SGBD (gestor de Bases de datos) el cual será my sql. Dicho requisito también abarca lo que conocemos como consultas sql, de esto se encargará el SGBD por lo tanto es ajeno a la aplicación. 

# Análisis

Por parte del cliente tenemos el siguiente diagrama de comunicación:

![Alt](https://github.com/marcosRuiz3/ISO24-ISO2-BC06/blob/it3/Resource%20_IT3/IT3_Cliente.png?raw=true)



Por parte del Servidor tenemos el siguiente diagrama de comunicación:

![Alt](https://github.com/marcosRuiz3/ISO24-ISO2-BC06/blob/it3/Resource%20_IT3/IT3_Servidor.png?raw=true)

# Diseño

Con respecto al diseño es importante remarcar que la parte de la gestión de la base de datos no es necesario modelarlo ya que es ajeno a la aplicación. 

Cliente 

![Alt](https://github.com/marcosRuiz3/ISO24-ISO2-BC06/blob/it3/Resource%20_IT3/Diagrama_clases%20It3_Cliente.png?raw=true)



Servidor


![Alt](https://github.com/marcosRuiz3/ISO24-ISO2-BC06/blob/it3/Resource%20_IT3/Diagrama_clasesIt3_Servidor.png?raw=true)


