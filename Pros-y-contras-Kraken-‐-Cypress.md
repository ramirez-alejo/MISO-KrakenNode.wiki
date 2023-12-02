# Pros y contras Kraken - Cypress

## Kraken
### Ventajas:

* Facilita la implementación del patrón Page Object de manera intuitiva, lo cual simplifica la desvinculación de las pruebas de la interfaz gráfica. Esta practicidad promueve la reutilización del código, mejora la mantenibilidad y establece una estructura más clara para las pruebas automatizadas.
* Es multiplataforma, siendo aplicable tanto para entornos Android como web. Aunque no hemos empleado la funcionalidad específica para Android, su disponibilidad según la documentación refuerza la flexibilidad de la herramienta
* Después de la configuración inicial, la herramienta destaca por su interfaz amigable que facilita la creación de escenarios. Además, posibilita la generación de documentación clara y activa mediante el uso del lenguaje de especificación Gherkin

### Desventajas:

* La documentación de la herramienta en algunos casos es insuficiente, es de vital importancia mejorar la documentación y agregar más ejemplos
* Cuando surge un error, los registros proporcionados por la herramienta no son claros ni ofrecen una ayuda adecuada para identificar la solución
* La configuración de la herramienta es compleja y está fuertemente vinculada al sistema operativo

## Cypress:
### Ventajas:

* La instalación es fácil 
* Dispone de una documentación exhaustiva en su sitio web, además de abundante información sobre su implementación en diversos blogs y artículos. Esto facilita la resolución de problemas y errores durante
* Cuenta con una interfaz gráfica que exhibe de inmediato las pruebas disponibles en la carpeta. Es intuitiva y altamente funcional, permitiendo la ejecución de una o todas las pruebas de manera sencilla la creación e implementación de pruebas.
* Se puede utilizas el patrón page object de manera relativamente sencilla 
* Existe integración con Gherkin , esto optimiza la claridad y estandarización de las especificaciones de prueba al utilizar un lenguaje natural, facilita la colaboración entre equipos técnicos y no técnicos

### Desventajas 

* Problemas para interactuar con iframes
* Puede tener una curva de aprendizaje alta si el tester no tiene algo de conocimiento de jsvascript
* Puede tener dificultades para manejar ventanas emergentes que provienen de diferentes dominios debido a restricciones de seguridad del navegador.
* Se centra principalmente en Google Chrome, lo que podría limitar su utilidad si se requiere una amplia compatibilidad con diferentes navegadores.



