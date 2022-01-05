# GastroAcademi

## Descripción

Es una plataforma web la cual presenta una interfaz amigable divida en 4 secciones principales, las tres primeras secciones nos muestran: Técnicas culinarias, Métodos de cocción y Métodos de preservación, la cuarta sección muestra un buscador que permite filtrar recetas por: nombre, ingredientes, Técnicas culinarias, Métodos de cocción y Métodos de preservación.  
En la presentación de la receta se da la opción de calcular la cantidad de ingredientes dependiendo de la cantidad de comensales. 
## Casos de Uso
![casos de uso](https://media.discordapp.net/attachments/509747639839883267/928389633765687336/unknown.png)


|Especificación||
|--------------|-------|
|Sistema:|GastroAcademi| 
|Caso de uso:|Buscar Receta| 
|Actores:|Usuario| 
|Descripción:|El usuario ingresara los parámetros de búsqueda para filtrar las recetas que se muestran en pantalla|
|**Flujo básico:**| |   
||1. El sistema carga todas las recetas ordenadas alfabéticamente |
|2. El usuario ingresa el nombre de la receta||
||3. El usuario filtra las recetas por ingredientes|
|4. El usuario filtra las recetas por ingredientes||
||5.  El sistema filtra las recetas de acuerdo con los ingredientes seleccionados por el usuario|
|6. El usuario filtra las recetas por tipo de tiempos ||
||7. El sistema filtra las recetas de acuerdo con el tipo de tiempos seleccionados|
|8. El usuario da clic en la receta deseada||
|Precondiciones:|El usuario ingreso a la página de \buscar-recetas|
|Post Condición:|El usuario selecciona la receta deseada|
|**Flujos alternos:**||  
|No hay recetas con los parámetros asignados|En el paso 2, 4 y/o 6 si los parámetros usados no coinciden con la base el sistema no presentara resultados|
|No se usan todos los filtros|Omitir el paso 2, 4 y/o 6 o realizarlos en otro orden no afectara el desarrollo del filtrado|
|**Escenarios:** ||
|_Exitosos_||
|Filtrado por nombre de receta.|Flujo normal hasta el paso 3|
|Filtrado por ingredientes|Flujo normal solo pasos 1, 4 y 5|
|Filtrado por tipo de tiempo|Flujo normal solo pasos 1, 6 y 7| 
|Filtrado compuesto|Flujo normal|  
|_Fallidos_||  
|Flujo Alterno A.| 

 

