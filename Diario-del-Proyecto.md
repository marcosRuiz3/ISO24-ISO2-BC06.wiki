## Diario de Errores del Proyecto

### Inicio del Proyecto
- Al principio del proyecto, estábamos un poco perdidos debido a la gran cantidad de información en el enunciado. No sabíamos cómo abordarla de manera efectiva.
- A partir de la Iteración 1, logramos establecer un plan claro y definimos los pasos a seguir, lo que facilitó mucho el trabajo en equipo.

### Problemas con GitHub y Eclipse
- **Enlace con GitHub:** A la hora de enlazar Eclipse con GitHub, algunos miembros del equipo tuvieron problemas. La configuración solo permitía copiar el SSH en lugar de escribir el nombre de usuario y la contraseña. Esto causó confusión y retrasos en la sincronización inicial del repositorio.
- **Problemas de Pull:** Hubo ocasiones en que intentar hacer un `pull` resultaba en un mensaje que indicaba que no había nada para traer desde el remoto, a pesar de que se habían añadido nuevas ramas. Para resolverlo, tuvimos que volver a importar y enlazar el proyecto, lo que resultó ser un proceso tedioso.
### Problemas con Visual Paradigm
- A la hora de generar el código nos dimos cuenta que si una clase, al ser la misma (Agente), la copiabas de un diagrama a otro no se generaba el código a dicha clase por lo que tuvimos manualmente que insertar el código cada vez que queríamos hacer un `push` o un `commit`
### Errores en Testing
- **Informe de JaCoCo:** El mayor obstáculo en la fase de testing fue que no se generaban los informes de JaCoCo como se esperaba.
- **Plugin Surefire:** El plugin Surefire no reconocía correctamente los tests a pesar de que el comando `mvn clean test` indicaba un "BUILD SUCCESS". Esto fue frustrante porque los tests pasaban pero no se reflejaban adecuadamente en los informes.
- Este error de generación de informes de cobertura nos hizo dedicar tiempo adicional a investigar y solucionar el problema, retrasando otros aspectos del proyecto.

### Reflexión
- A pesar de estos desafíos, logramos avanzar y aprender mucho sobre la gestión de dependencias y la integración de herramientas de desarrollo. Cada error y obstáculo nos brindó una oportunidad para fortalecer nuestras habilidades y trabajar mejor como equipo.
