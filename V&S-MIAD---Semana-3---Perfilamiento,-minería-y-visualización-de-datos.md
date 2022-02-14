## Extracción de datos 
Inicialmente para el perfilamiento de los datos, se extrajo la base de datos “Ask A Manager Salary Survey 2021” de "AskAManager.org" disponible en el siguiente link: 

[Ask A Manager Salary Survey 2021](https://docs.google.com/spreadsheets/d/1IPS5dBSGtwYVbjsfbaMCYIWnOuRmJcbequohNxCyGVw/edit?resourcekey#gid=1625408792))

Una vez descargada, este data set fue cargado en una hoja de google sheets con el fin de conocer y analizar los datos que se estaban trabajando para posteriormente ser importados a Google Data Studio. Uno de los objetivos principales fue limpiar las variables "city" y "country" con el fin de homogenizar los nombres de los lugares geográficos que serían presentados en el dashboard; para lograr esto; se crearon dos columnas adicionales en el dataset para conocer los valores únicos e irrepetibles por cada uno de estos campos tal como se muestra a continuación:

![Paises únicos](https://user-images.githubusercontent.com/99573718/153739441-177da99d-7389-4033-98f1-d18987328d8f.png)

![Ciudades únicas](https://user-images.githubusercontent.com/99573718/153739477-8c20c84f-3d7d-4e06-959c-56050b3ca331.png)

De las imágenes anteriores se puede apreciar que para países hay un total de 310 valores únicos y para ciudad un total 3863 valores, en este orden de ideas estas listas fueron almacenadas en una "hoja 2" del data set con el fin de ser organizadas ascendentemente y lograr así identificar de manera ordenada los posibles valores a cada ciudad y país.

NOTA: es importante mencionar que se identificaron líneas en blanco en el data set, lo cual impedía una óptima manipulación de los datos, estas líneas fueron eliminadas de manera manual.

## Limpieza de los datos 
Al importar el data set a "Google Data Studio" desde Google Sheets y después de haber identificado en la extracción de los datos que el nombre de las variables estaba en inglés tal como se muestra a continuación, se decidió cambiar el nombre de las variables:

![Variables data set](https://user-images.githubusercontent.com/99573718/153739724-6a08bad3-bb20-4d8b-ac73-2148bbac0fe8.png)

De la imagen anterior se puede apreciar que las variables son tipo numéricas y texto, para este caso; se realizó el cambio de las variables "ciudad" y "país" a variables geográficas, ya que son estas ciudades las que se presentan en el mapa. Por otro lado las variables tiene información relevante de los diferentes trabajadores tales como su edad, profesión, industria en la que se desempeña, título profesional y por último un grupo particular de variables que relacionan los devengos de cada trabajador con su respectiva moneda, la cual será una variable a utilizar para minar el data set mas adelante de este informe.

Se procedió entonces a realizar el cambio de nombre de las variables a español, esto con el fin de trabajar cómodamente con la data, a continuación se presenta cada una de las variables con su nuevo nombre:

![Variables en español](https://user-images.githubusercontent.com/99573718/153739989-bfa09be1-f7d4-4e0e-aed3-fea4e1acdcec.png)

Una ves realizado el cambio de nombre de variables, se procedió a realizar la limpieza en primera instancia del campo "País", para esto se implementó el siguiente script que se muestra a continuación, donde a pesar que los datos que se están trabajando son estáticos, estas líneas de código serán de gran utilidad mas adelante donde el data set se vuelva dinámico:

![Script limpieza país](https://user-images.githubusercontent.com/99573718/153791425-7ed6596b-462c-4173-966a-94874e2f988d.png)

Es importante mencionar que la cantidad de valores únicos que habían registrados en el data set para la variable "país" era en cierto modo trabajable, pero teniendo en cuenta la limitante del tiempo para la entrega de esta actividad y debido a la cantidad de valores únicos para la variable "ciudad", se decide realizar solo la limpieza de la variable "país", teniendo en cuenta que el mapa geográfico será presentado por países. Además también es importante indicar que la limpieza de este atributo requirió de un trabajo manual mas al detalle, debido a que se debía consultar muchas ciudades que eran completamente desconocidas y no se relacionaban a ningún país, en conclusión fue un análisis mas al granel con alta demanda de tiempo.

NOTA: Para realizar la limpieza de la variable "ciudad" se puede realizar también el uso de lenguajes de programación como Python o R, donde se utilicen funciones que buscan distancia y similitud entre dos palabras y por ende logran realizar una correcta clasificación, o también se puede hacer la limpieza con REGEX en Google Data Studio, lo cual puede resultar un poco tedioso debido a la cantidad de datos, pero funcional. 


Una vez realizado la limpieza de esta variables locativas, se procedió a crear dos variables nuevas en el data set, la primera de ellas correspondiente al salario anual en pesos colombianos de las diferentes personas, y la segunda correspondiente a las compensaciones también en pesos colombianos, los scripts utilizados para la creación de estas variables se presenta a continuación:

![Script salario anual COP](https://user-images.githubusercontent.com/99573718/153792348-d9dba64d-d418-4374-9332-ae3f2fdc9138.png)

![Script compensaciones COP](https://user-images.githubusercontent.com/99573718/153792348-d9dba64d-d418-4374-9332-ae3f2fdc9138.png)

Es importante mencionar que para identificar las diferentes dividas (monedas) presentes en el data set se obtuvieron los valores únicos de este atributo, donde se encontró la siguiente relación:

![TRM - Divisas](https://user-images.githubusercontent.com/99573718/153792725-bdb14e35-9eaa-49be-8849-c0acd0260933.png)

En la tabla anterior se presenta las divisas las divisas de los diferentes países hallados en el data set, de esta manera se tomó su valor equivalente en pesos colombianos a cada una de ellas, la toma de las TRM se realizó el día 12 de Febrero del 2022.

Nota: Al aplicar el filtro "other" en la variable divisa; se observó que en la variable "divisa - otra" habían muchas mas monedas disponibles a parte de las que se relacionaron en la tabla anterior tales como: los dólares australianos, los pesos mexicanos, entre otros; además de que también se observó que esta variable también estaba sin perfilar:

![TRM - Sin perfilar](https://user-images.githubusercontent.com/99573718/153793709-b81a4b6a-2e98-4b0c-a46a-be120a564f23.png)

Por ejemplo, en la imagen anterior se puede apreciar que "dólares americanos" tiene varios valores de tabla que se deben limpiar y unificar, pero en la elaboración de estas dos variables, debido a la limitante de tiempo; solo se tuvo en cuenta las divisas que se relacionaron en la tabla, lo anterior como una entrega parcial. En este orden de ideas para una entrega completa, se debe también perfilar y limpiar la variable divisa (moneda).

Por ultimo se creó una variable la cual contenía la suma tanto del salario anual COP como de las compensaciones COP de cada persona, con esa última variable fue que se presentaron los diferentes gráficos del tablero de control.


## Visualización de los datos

La visualización de los datos se presenta en el tablero de control (dashboard) disponible para su interacción en el siguiente link:

[Dashboard - Perfilamiento, minería y visualización de datos](https://datastudio.google.com/reporting/70f9ad32-8b50-48e8-b2dc-a9efc7ade17c/page/FbklC)



