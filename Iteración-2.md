# REQUISITOS 

**Nombre:** `R.F.1` Compartición y gestión de permisos.  

**Descripción:** esta funcionalidad permite a los usuarios compartir datos específicos con otros usuarios o sistemas y gestionar los permisos asociados a esa compartición de datos. El sistema garantizará que los usuarios puedan otorgar, modificar o revocar autorizaciones de uso para sus datos según sus necesidades, respetando los roles y niveles de acceso definidos previamente. 

Para ello, los datos compartidos serán registrados junto con los permisos asignados en un repositorio centralizado, y las operaciones de accesos serán validadas por el sistema antes de ejecutarse. El servidor verificará que los permisos sean válidos y gestionará el acceso según las reglas definidas. 

Por lo tanto, podemos destacar tres funcionalidades que son: 

* `Permitir compartir datos:` Los usuarios deben poder compartir datos con otros usuarios del sistema. 

* `Gestionar permisos de compartición:` Los usuarios deben poder definir y gestionar los permisos de acceso a los datos compartidos. 

* `Autorización del uso del dato:` Los usuarios deben poder autorizar o revocar el uso de los datos compartidos en cualquier momento. 


# ANÁLISIS 

 

A continuación se muestra el diagrama de análisis del lado del cliente 

![Alt](https://github.com/marcosRuiz3/ISO24-ISO2-BC06/blob/it2/Resource_IT2/IT2_Cliente.png?raw=true)


Del lado del servidor: 

![Alt](https://github.com/marcosRuiz3/ISO24-ISO2-BC06/blob/it2/Resource_IT2/IT2_Server.png?raw=true)



# DISEÑO 

 

Hemos realizado el diagrama de clases de diseño de cada uno de los sistemas implicados de la funcionalidad que cubre la iteración 2 ya mencionadas en los Requisitos. 

Cliente: 

![Alt](https://github.com/marcosRuiz3/ISO24-ISO2-BC06/blob/it2/Resource_IT2/IT2_Class_Cliente.png?raw=true)


Servidor: 

![Alt](https://github.com/marcosRuiz3/ISO24-ISO2-BC06/blob/it2/Resource_IT2/IT2_Class_Server.png?raw=true)
