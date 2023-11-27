# Listado de escenarios por tipo de datos de prueba
Se llevaron a cabo 120 escenarios implemetando las 3 siguientes estrategias de generación de datos :
## a-priori
<descrpción y escenarios>
## Dinámicos
Para la generación de los datos dinámicos hicimos uso de [Mockaroo](https://mockaroo.com/), los escenarios que se listan a continuación fueron implementados usando Kraken, obtenemos los valores que vamos a usar en la prueba antes iniciar, al tenerlos disponibles durante todo el escenario nos facilita hacer la comparación de estos valores para verificar que los escenarios se ejecutaran correctamente.

Los archivos de los escenarios se pueden encontrar en la ruta `/Kraken/escenarios`

| Feature | Escenario | 
|---------|-----------|
|Tags|Crear con nombre vacio|
|Tags|Crear con nombre muy largo|
|Tags|Crear con color invalido|
|Tags|Crear con slug vacio|
|Tags|Crear con slug muy largo|
|Tags|Crear con descripción muy larga|
|Tags|Crear con título de metadata muy largo|
|Tags|Crear con descripción de metadata muy larga|

## Aleatorios
<descrpción y escenarios>