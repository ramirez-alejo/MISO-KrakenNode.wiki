# Listado de escenarios por tipo de datos de prueba
Se llevaron a cabo 120 escenarios implemetando las 3 siguientes estrategias de generación de datos :
## a-priori
Para la generación de datos destinados al pool de datos a priori, se empleó la herramienta Mockaroo. Los archivos resultantes se almacenan en la siguiente ruta: `cypress-ghost/cypress/fixtures/data-pool-a-priori`. En dicha ubicación, se han creado dos carpetas:

### datos-members:

- `crear_miembro_datos_erroneos.csv`: Este archivo contiene datos que no cumplen con las validaciones requeridas por los campos del formulario de creación/edición  de miembros.

- `datos_miembros.csv`: Contiene datos correctos destinados a la creación/edición de miembros.

### datos-tags:

- `datos_prueba_tag_ghost.csv`:

Este archivo incluye datos correctos para la creación/edición de tags.

- `datos_tag_fail.csv`: Por otro lado, este archivo alberga datos incorrectos, los cuales no cumplen con las validaciones necesarias para la creación/edición de tags.

Estos conjuntos de datos proporcionan una variedad de escenarios para realizar pruebas exhaustivas en relación con la creación y edición de miembros y tags en el sistema.


Si se busca generar nuevos conjuntos de datos de prueba, se pueden emplear los siguientes API's:

- [Generar archivo crear_miembro_datos_erroneos.csv](https://my.api.mockaroo.com/crear_miembro_datos_erroneos.csv?key=3ce5ced0)

- [Generar archivo datos_miembros.csv](https://my.api.mockaroo.com/datos_miembros.csv?key=3ce5ced0)

- [Generar archivo datos_prueba_tag_ghost.csv](https://my.api.mockaroo.com/datos_prueba_tag_ghost.csv?key=3ce5ced0)

- [Generar archivo datos_tag_fail.csv](https://my.api.mockaroo.com/datos_tag_fail.csv?key=3ce5ced0)

### Estrategia de generación de escenarios

Los datos obtenidos a través de los API's fueron empleados para crear diversos escenarios utilizando el formato Scenario Outline de Gherkin. Este enfoque nos permitió reutilizar nuestro código de manera eficiente, ya que pudimos validar múltiples situaciones simplemente modificando los datos de entrada. 

Ejemplo:  
![image](https://github.com/ramirez-alejo/MISO-KrakenNode/assets/142703349/8f7db848-13af-4651-a8f9-b709173f7e2d)


| Feature | Escenario | 
|---------|-----------|
|Tags| Crear tag con nombre corto y descripción vacía |
|Tags| Crear tag con nombre compuesto de espacios y descripción  |
|Tags| Crear tag con nombre de 190 caracteres (límite máximo permitido) y descripción  |
|Tags| Editar tag Descripción vacía  |
|Tags| Editar tag descripción  |
|Tags| No debe crear tag con nombre de tag vacío  |
|Tags| No debe crear tag con nombre mayor a 191 caracteres |
|Tags| No debe crear tag con color en formato incorrecto|
|Tags| No debe crear tag con slug mayor a 191 caracteres |
|Tags| No debe crear tag con descripción mayor a 500 caracteres  |
|Tags| No debe editar tag con nombre de tag vacío  |
|Tags| No debe editar tag con nombre mayor a 191 caracteres |
|Tags| No debe editar tag con color en formato incorrecto|
|Tags| No debe editar tag con slug mayor a 191 caracteres |
|Tags| No debe editar tag con descripción mayor a 500 caracteres  |
|Tags| En la creación del tag ,con nombre de tag vacío,  debe presentar el mensaje de error  en pantalla:'You must specify a name for the tag.'|
|Tags|En la creación del tag ,con nombre de tag mayor a 191 caracteres , debe presentar el mensaje de error en pantalla:'Tag names cannot be longer than 191 characters.'|
|Tags|En la creación del tag ,con color en formato incorrecto  debe presentar el mensaje de error  en pantalla:'The colour should be in valid hex format' |
|Tags|En la creación del tag ,con slug mayor a 191 caracteres , debe presentar el mensaje de error  en pantalla:'URL cannot be longer than 191 characters.' |
|Tags|En la creación del tag ,con descripción mayor a 500 caracteres , debe presentar el mensaje de error en pantalla:'Description cannot be longer than 500 characters.' |
|Tags|En la edición del tag, con nombre de tag vacío,  debe presentar el mensaje de error  en pantalla:'You must specify a name for the tag.'|
|Tags|En la edición del tag, con nombre de tag mayor a 191 caracteres , debe presentar el mensaje de error en pantalla:'Tag names cannot be longer than 191 characters.'|
|Tags|En la edición del tag, con color en formato incorrecto  debe presentar el mensaje de error  en pantalla:'The colour should be in valid hex format' |
|Tags|En la edición del tag, con slug mayor a 191 caracteres , debe presentar el mensaje de error  en pantalla:'URL cannot be longer than 191 characters.' |
|Tags|En la edición del tag, con descripción mayor a 500 caracteres , debe presentar el mensaje de error en pantalla:'Description cannot be longer than 500 characters.' |
|members|No debe agregar miembro con correo vacío|
|members|No debe agregar miembro con correo en un formato no peritido|
|members|No debe agregar miembro con nota mayor a 500 caracteres|
|members|Al agregar miembro con correo vacío , debe presentar el mensaje de error  en pantalla:'Please enter an email.'|
|members|Al agregar miembro con correo en un formato no permitido:'Invalid Email.'|
|members|Al agregar miembro con nota mayor a 500 caracteres, debe presentar el mensaje de error  en pantalla:'Note is too long.'|
## Dinámicos
Para la generación de los datos dinámicos hicimos uso de [Mockaroo](https://mockaroo.com/), los escenarios que se listan a continuación fueron implementados usando Kraken, obtenemos los valores que vamos a usar en la prueba antes iniciar, al tenerlos disponibles durante todo el escenario nos facilita hacer la comparación de estos valores para verificar que los escenarios se ejecutaran correctamente.

Los archivos de los escenarios se pueden encontrar en la ruta `/Kraken/escenarios`

| Feature | Escenario | 
|---------|-----------|
| Post | Creacion de Drafts y eliminar |
| Post | Creacion y verificacion de Post y eliminar |
| Post | Eliminar Post |
| Post | Editar y eliminar Post |
| Post | Despublicar y eliminar Post |
| Post | Creacion de Drafts con titulos dinamicos invalidos |
| Post | Creacion de Drafts con el video de youtube dinamico invalido |
| Post | Creacion de Drafts con el link de twitter dinamico |
| Post | Creacion de Drafts con el video de Vimeo dinamico |
| Post | Creacion de Drafts con el link de CodePen dinamico |
| Post | Creacion de Drafts con el SoundCloud dinamico |
| Post | Creacion de Drafts con link to otras plataformas dinamico |
| Post | creacion de Drafts sin autor |
|Tags|Crear con nombre vacio|
|Tags|Crear con nombre muy largo|
|Tags|Crear con color invalido|
|Tags|Crear con slug vacio|
|Tags|Crear con slug muy largo|
|Tags|Crear con descripción muy larga|
|Tags|Crear con título de metadata muy largo|
|Tags|Crear con descripción de metadata muy larga|
|Tags|Crear con url de metadata invalida|
|Tags|Crear con título de X-Card muy largo|
|Tags|Crear con descripción de X-Card muy larga|
|Tags|Crear con título de Facebook muy largo|
|Tags|Crear con descripción de Facebook muy larga|
| Page | Creacion de Drafts y eliminar |
| Page | Creacion y verificacion de Page y eliminar |
| Page | Eliminar Page |
| Page | Editar y eliminar Page |
| Page | Despublicar y eliminar Page |
| Page | Creacion de Drafts con titulos dinamicos invalidos |
| Page | Creacion de Drafts con el video de youtube dinamico invalido |
| Page | Creacion de Drafts con el link de twitter dinamico |
| Page | Creacion de Drafts con el video de Vimeo dinamico |
| Page | Creacion de Drafts con el link de CodePen dinamico |
| Page | Creacion de Drafts con el SoundCloud dinamico |
| Page | Creacion de Drafts con link to otras plataformas dinamico |
| Page | creacion de Drafts sin autor |

## Aleatorios
### (ii) pool de datos (pseudo)
Para la funcionalidad de Page y Post con Kraken, generando variables por medio de Faker y reutilizando estas variables dentro de algunos de los escenarios.


### (iii) escenario aleatorio
Se genero un mock API en Mockaroo que genera un pool de datos que se guarda en memoria, y de ahi se seleccion una fila de manera aleatoria, no se reautilizan variables dentro del escenario

En Cypress se generaron outlines de escenarios con datos apriori para lograr generar cada una de las etiquetas dentro del post, pero se usó **Faker** para que los contenidos en cada prueba fueran aleatorios y diferentes.
| Feature | Escenario |
| --- | --- |
| Member | Crear un nuevo miembro |
| Member | Elminar un miembro |
| Member | Impersonar un miembro |
| Menu | Agragar un nuevo link al menu |
| Menu | Eliminar un link del menu |
| Pages | Asociar tag |
| Pages | Crear |
| Pages | Crear un draft|
| Pages | Des-Publicar página|
| Pages | Editar página |
| Pages | Eliminar |
| Post | Asociar tag |
| Post | Crear |
| Post | Crear un draft|
| Post | Des-Publicar página|
| Post | Editar página |
| Post | Eliminar |
| Post | Creación de callout |
| Post | Creación de caja de markdown |
| Post | Creación de codeblock |
| Post | Creación de caja de html |
| Post | Creación de lista numerada |
| Post | Creación de bulletlist |
| Post | Creación de blockquote |
| Post | Creación de heading 1 |
| Post | Creación de heading 2 |
| Post | Creación de heading 3 |
| Post | Creación de heading 4 |
| Post | Creación de heading 5 |
| Post | Creación de heading 6 |
| Post | Creación de párrafo |
| Tags | Crear un tag|
| Tags | Eliminar un tag|
| Tags | Editar un tag |