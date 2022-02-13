## Extracción de datos 
Inicialmente para el perfilamiento de los datos, se extrajo la base de datos “Ask A Manager Salary Survey 2021” de AskAManager.org" de de AskAManager.org disponible en el siguiente link: 

[Ask A Manager Salary Survey 2021](https://docs.google.com/spreadsheets/d/1IPS5dBSGtwYVbjsfbaMCYIWnOuRmJcbequohNxCyGVw/edit?resourcekey#gid=1625408792))

Una vez descargada, este data set fue cargada en una hoja de google sheets con el fin de conocer y analizar los datos que se estaban trabajando para posteriormente ser importados a Google Data Studio. Uno de los objetivos principales fue limpiar las variables "city" y "country" con el fin de homogenizar los nombres de los lugares geográficos que serían presentados en el dashboard; para lograr esto; se crearon dos columnas adicionales en el dataset para conocer los valores únicos e irrepetibles por cada uno de estos campos tal como se muestra a continuación:

![Paises únicos](https://user-images.githubusercontent.com/99573718/153739441-177da99d-7389-4033-98f1-d18987328d8f.png)

![Ciudades únicas](https://user-images.githubusercontent.com/99573718/153739477-8c20c84f-3d7d-4e06-959c-56050b3ca331.png)

De las imágenes anteriores se puede apreciar que para países hay un total de 310 valores únicos para para ciudad un total 3863 valores, en este orden de ideas estas listas fueron almacenadas en una "hoja 2" del data set con el fin de ser organizadas ascendentemente y lograr así identificar de manera ordenada los posibles valores a cada ciudad y país.

NOTA: es importante mencionar que se identificaron líneas en blanco en el data set, lo cual impedía una óptima manipulación de los datos, estas líneas fueron eliminadas de manera manual.

## Limpieza de los datos 
Al importar el data set a "Google Data Studio" desde Google Sheets y después de haber identificado en la extracción de los datos que el nombre de las variables estaba en inglés tal como se muestra a continuación, se decidió cambiar el nombre de las variables:

![Variables data set](https://user-images.githubusercontent.com/99573718/153739724-6a08bad3-bb20-4d8b-ac73-2148bbac0fe8.png)

De la imagen anterior se puede apreciar que las variables son tipo numéricas y texto, para este caso; se realizó el cambio de las variables "ciudad" y "país" a variables geográficas, ya que son estas ciudades las que se presentan en el mapa. Por otro lado las variables tiene información relevante de los diferentes trabajadores tales como su edad, profesión, industria en la que se desempeña, título profesional y por último un grupo particular de variables que relacionan los devengos de cada trabajador con su respectiva moneda, la cual será una variable a utilizar para minar el data set mas adelante de este informe.

Se procedió entonces a realizar el cambio de nombre de las variables a español, esto con el fin de trabajar cómodamente con la data, a continuación se presenta cada una de las variables con su nuevo nombre:

![Variables en español](https://user-images.githubusercontent.com/99573718/153739989-bfa09be1-f7d4-4e0e-aed3-fea4e1acdcec.png)

Una ves realizado el cambio de nombre de variables, se procedió a realizar la limpieza en primera instancia del campo "País", para esto se implementó el siguiente script que se muestra a continuación, donde a pesar que los datos que se están trabajando son estáticos, estas líneas de código serán de gran utilidad mas adelante donde el data set se vuelva dinámico:




Es importante mencionar que la cantidad de valores únicos que habían registrados en el data set para la variable "país" era en cierto modo trabajable, pero teniendo en cuenta la limitante del tiempo para la entrega de esta actividad y debido a la cantidad de valores únicos para la variable "ciudad", se decide realizar una entrega parcial donde solo se limpiaron algunas ciudades de la data dando de esta manera protagonismo a los países, ya que serán los presentados en el mapa geográfico. El script utilizado para limpiar algunas ciudades se presenta a continuación:



NOTA: Para realizar la limpieza de la variable "ciudad" se puede realizar también el usos de lenguajes de programación como Python o R, donde se utilicen funciones que buscan similitud entre dos palabras y por ende logran realizar una correcta clasificación, o también se puede hacer la limpieza con REGEX en Google Data Studio, lo cual puede resultar un poco tedioso, pero funcional. 
