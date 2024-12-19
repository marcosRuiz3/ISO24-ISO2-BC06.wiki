

## Requisitos del Sistema

| **Requisitos** | **Descripción**                                                                 |
|----------------|---------------------------------------------------------------------------------|
| **R.F.0**      | Login y autenticación.                                                         |
| **R.F.1**      | Permitir compartir y gestionar los permisos de compartición/autorización del uso del dato. |
| **R.F.2**      | Descubrir datos contenidos en las bases de datos mediante conectores JDBC/ODBC. |
| **R.F.3**      | Describir los datos mediante metadatos a nivel conceptual, lógico y físico.     |
| **R.F.4**      | Configurar proyectos para la creación de mapas de activos de datos.            |
| **R.F.5**      | Seleccionar e incorporar a los implicados de los datos como colaboradores.      |
| **R.F.6**      | Proponer datos al mapa de datos.                                               |
| **R.F.7**      | Proponer metadatos para los datos identificados.                               |
| **R.F.8**      | Administrar permisos de acceso para usuarios y gestores.                       |
| **R.F.9**      | Realizar mediciones y evaluaciones de calidad de datos.                        |
| **R.F.10**     | Acceder a metadatos considerando restricciones de seguridad.                   |

---

## Cliente

| **Req**  | **CDU**  | **Prioridad** | **Requisitos** | **Análisis** | **Diseño** | **Implementación** | **Pruebas** |
|----------|----------|---------------|----------------|--------------|------------|--------------------|-------------|
| R.F.0    | CDU 0    | 1             | 1              | 2            | 3          | 30                 | 4           |
| R.F.1    | CDU 1    | 1             | 2              | 7            | 30         | 50                 | 6           |
| R.F.2    | CDU 2    | 1             | 2              | 4            | 15         | 20                 | 4           |
| R.F.3    | CDU 3    | 1             | 1              | 3            | 15         | 30                 | 2           |
| R.F.4    | CDU 4    | 2             | 3              | 1            | 12         | 15                 | 3           |
| R.F.5    | CDU 5    | 2             | 3              | 4            | 7          | 10                 | 4           |
| R.F.6    | CDU 6    | 3             | 2              | 3            | 16         | 25                 | 5           |
| R.F.7    | CDU 7    | 3             | 2              | 5            | 12         | 15                 | 4           |
| R.F.8    | CDU 8    | 4             | 2              | 5            | 12         | 15                 | 4           |
| R.F.9    | CDU 9    | 5             | 2              | 5            | 14         | 18                 | 5           |
| R.F.10   | CDU 10   | 6             | 2              | 5            | 6          | 16                 | 2           |

---

## Servidor

| **Req**  | **CDU**  | **Prioridad** | **Requisitos** | **Análisis** | **Diseño** | **Implementación** | **Pruebas** |
|----------|----------|---------------|----------------|--------------|------------|--------------------|-------------|
| R.F.0    | CDU 0    | 1             | 1              | 2            | 15         | 30                 | 2           |
| R.F.1    | CDU 1    | 1             | 3              | 9            | 50         | 70                 | 8           |
| R.F.2    | CDU 2    | 1             | 2              | 5            | 20         | 30                 | 5           |
| R.F.3    | CDU 3    | 1             | 2              | 3            | 20         | 40                 | 4           |
| R.F.4    | CDU 4    | 2             | 1              | 4            | 15         | 20                 | 3           |
| R.F.5    | CDU 5    | 2             | 4              | 5            | 10         | 15                 | 5           |
| R.F.6    | CDU 6    | 3             | 2              | 3            | 20         | 30                 | 7           |
| R.F.7    | CDU 7    | 3             | 3              | 5            | 15         | 20                 | 4           |
| R.F.8    | CDU 8    | 4             | 1              | 4            | 15         | 30                 | 5           |
| R.F.9    | CDU 9    | 5             | 2              | 7            | 20         | 30                 | 6           |
| R.F.10   | CDU 10   | 6             | 1              | 6            | 10         | 20                 | 4           |

---

## Planificación de Fases

![Planificación de Fases](https://github.com/marcosRuiz3/ISO24-ISO2-BC06/blob/resources/TablaIT4.png?raw=true)

---

## Requisito R.F.0: Login y Autenticación

### **Descripción**
Esta funcionalidad permite a los usuarios autenticarse en el sistema mediante sus credenciales.  
El usuario debe estar registrado en el programa y será identificado como uno de los tipos de usuario definidos en el sistema.  
El servidor verificará el acceso del usuario para garantizar la autenticación correcta.

---

### **Análisis**
**Diagrama de Análisis:**

![Diagrama de Análisis](https://github.com/marcosRuiz3/ISO24-ISO2-BC06/blob/it1/Resource/DiagramaAn%C3%A1lisis.png?raw=true)

---

### **Diseño**

Hemos realizado el diagrama de clases de diseño de la funcionalidad de Iniciar Sesión.

Este diseño sigue una arquitectura en capas que separa claramente la lógica de presentación, dominio y persistencia. 

En el lado del cliente, la funcionalidad afecta a todos los tipos de usuario que existen, por lo que hemos decidido incorporar esta funcionalidad en el sistema de Usuario, que será común a todos.  Mientras que, en el lado del servidor, necesitamos saber qué tipo de usuario es el que ha iniciado sesión en el sistema para darle unos permisos u otros.


**Diagrama de Clases del Cliente:**

![Diagrama Cliente](https://github.com/marcosRuiz3/ISO24-ISO2-BC06/blob/it1/Resource/DiagramaClses_Cliente.png?raw=true)  


**Diagrama de Clases del Servidor:**

![Diagrama Servidor](https://github.com/marcosRuiz3/ISO24-ISO2-BC06/blob/it1/Resource/DiagramaClses_Servidor.png?raw=true)



---
