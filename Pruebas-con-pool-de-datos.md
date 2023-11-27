# Listado de escenarios por tipo de datos de prueba
Se llevaron a cabo 120 escenarios implemetando las 3 siguientes estrategias de generación de datos :
## a-priori
<descrpción y escenarios>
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
# (ii) pool de datos (pseudo)
Para la funcionalidad de Page y Post con Kraken, generando variables por medio de Faker y re-utilizando estas variables dentro de algunos de los escenarios
##(iii) escenario aleatorio
Se genero un mock API en Mockaroo que genera un pool de datos que se guarda en memoria, y de ahi se seleccion una fila de manera aleatoria, no se reautilizan variables dentro del escenario

<descrpción y escenarios>