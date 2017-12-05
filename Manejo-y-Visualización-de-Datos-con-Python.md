# Trabajo Final - Primer Bimestre
***

**TEMA: Manejo y Visualización de Datos con Python**

***

Autores : **Jorge Hurtado - Jonathan Rosero**

## Introducción:

Para el siguiente trabajo basado en la desigualdad entre **Hombres y Mujeres en el Ecuador**, se usaran los datos estadísticos extraídos de [Ecuador en Cifras](http://www.ecuadorencifras.gob.ec/estadisticas/), esto nos otorgara una serie de tablas con las que trabajaremos. Mediante el uso de bibliotecas como: **jupyter, pandas y bokeh**, crearemos gráficas estadísticas sobre dicho tema, de forma que sea mas plausible la desigualdad existente entre ambos sexos, sea en campos como la demografía, economía, política, entre otras. 

## Marco Teórico:
**Python** es un lenguaje de programación dinámico, interpretado y de alto nivel ampliamente utilizado. Su filosofía de diseño enfatiza la legibilidad del código, y su sintaxis permite a los programadores expresar conceptos en menos líneas de código de lo que sería posible en lenguajes como C++ o Java. El lenguaje proporciona construcciones destinadas a permitir programas claros tanto a pequeña como a gran escala.

**Pandas** es una librería destinada para el análisis de datos, permitiendo generar estructuras de datos aptas para representar de forma clara y precisa a los mismos (tablas).

**Bokeh**  es una librería de visualización interactiva para grandes conjuntos de datos, permitiendo mostrar los mismos en gráficos para facilitar su compresión.

**Jupyter** o mejor dicho Jupyter Notebook es una aplicación web que nos permite presentar documentos contenedores de código, ecuaciones, visualizaciones y textos narrativos en vivo, enfocándose en esta ocasión para el modelado estadístico.

* Installing with pip
```
python3 -m pip install --upgrade pip
python3 -m pip install jupyter
python3 -m pip install pandas
python3 -m pip install bokeh
```

Por otro lado también se puede realizar las instalación de las librerías por medio de Anaconda gestor de paquetes enfocado procesamiento de datos a gran escala, análisis predictivo y computación científica para Python, siendo el caso que se deseé realizar la instalación por este medio basta con instalar Anaconda ya que trae instalados los paquetes y librerías requeridos por defecto. 

## Metodología
Para iniciar con el desarrollo se procedió a obtener los datos a utilizar los mismos que serian guardados en formato .csv, para ser leídos por pandas y permitiera adecuarlos para la presentación en bokeh, como bokeh no es capaz de leer una tabla completa como tal es necesario crear grupos de dichos datos para poder generar las gráficas.

Inicialmente importamos la librerías desde la interfaz de jupyter por lo cual trabajaremos en un localhost, iniciando principalmente por pandas, con el uso de "_.read_csv()_" leemos el archivo con lo datos extraídos de Ecuador En Cifras siendo albergados en una variable para poder acceder a ellos en cualquier momento y a la vez poder utilizar los métodos por defecto, cabe explicar que el tipo de dato obtenido es un DataFrame.
> **DataFrame**Estructura tabular bidimensional de datos tabulares potencialmente heterogéneos con ejes etiquetados (filas y columnas).

Al obtener los datos procedemos a adecuarlos por lo que a través de "_.groupby()_" donde agrupamos los datos en base a la columna principal, dejando paso a bokeh, siendo sus apartados mas importantes en este proyecto: "_output_notebook, show ,figure, ColumnDataSource_"
> **output_notebook()** permite mostrar la gráficas realizadas en el mismo cuaderno de jupyter ya que bokeh nos permite mostrar ya sea en un apartado diferente o con un formato en especifico (por ejemplo html).

> **show()** muestra inmediatamente un objeto.

> **figure()** permite crear un objeto tipo figura el cual nos permitirá realizar la gráficas a presentar.

> **ColumnDataSource()** es una estructura de datos fundamental de bokeh, permitiendo enviar los datos del DataFrame a los métodos que nos da "_figure_"

Una al ves creado el objeto figura y al ver obtenido los mapas de los nombres de la tabla procedemos a realizar las gráficas por lo que partimos de las ofrecidas por bokeh.plotting donde se realizo una revisión de la documentación de bokeh para modificar sus atributos para mostrar gráficas adecuadas y modificadas ha nuestra necesidad.

> **Entre los metodos de bokeh tenemos:** annular_wedge(), annulus(), arc(), asterisk(), circle(), hbar(), image(), inverted_triangle(), line(), ray(), triangle(), bar(), wedge(), x()

Finalmente se muestra las gráficas obtenidas:

1. En la primera gráfica tras el uso de barras se puede observar como el analfabetismo conforme a más edad aumenta el número de hombres de la Área Urbana que conforman este grupo.

<p align="center">
<img src="https://github.com/programacion-taw-utpl-001/trabajo-final-primer-bimestre-final-003/blob/master/Anexos/bokeh_plot%20(2).png" width="dimension_X" height="dimension_Y">
</p>

2. En la segunda gráfica al igual de la primera se obtiene un análisis similar a los hombres con la única diferencia que por parte de las mujeres los porcentajes tiende ha ser mayores.

<p align="center">
<img src="https://github.com/programacion-taw-utpl-001/trabajo-final-primer-bimestre-final-003/blob/master/Anexos/bokeh_plot%20(3).png" width="dimension_X" height="dimension_Y">
</p>

3. Por otra parte de la tercera gráfica observamos una comparativa de los los resultados de todos los hombres y mujeres abarcando los resultados obtenidos tanto de la Área Urbana como Rural. 

<p align="center">
<img src="https://github.com/programacion-taw-utpl-001/trabajo-final-primer-bimestre-final-003/blob/master/Anexos/bokeh_plot%20(4).png" 
width="dimension_X" height="dimension_Y">
<img src="https://github.com/programacion-taw-utpl-001/trabajo-final-primer-bimestre-final-003/blob/master/Anexos/bokeh_plot%20(5).png" width="dimension_X" height="dimension_Y">
</p>

4. En la cuarta gráfica se utiliza lineas y uno solo gráfico que nos permita realizar la comparación de forma más intuitiva los datos entre hombre y mujeres en base a la Área Urbana.

<p align="center">
<img src="https://github.com/programacion-taw-utpl-001/trabajo-final-primer-bimestre-final-003/blob/master/Anexos/bokeh_plot%20(6).png" width="dimension_X" height="dimension_Y">
</p>

5. En cambio en la ultima gráfica se muestra los datos en relación a la Área Rural, que muestra dos circunstancias muy similares para hombres como mujeres donde al igual que los demás sectores por parte de las mujeres existen meyores indices de analfabetismo.
<p align="center">
<img src="https://github.com/programacion-taw-utpl-001/trabajo-final-primer-bimestre-final-003/blob/master/Anexos/bokeh_plot%20(7).png" 
width="dimension_X" height="dimension_Y">
<img src="https://github.com/programacion-taw-utpl-001/trabajo-final-primer-bimestre-final-003/blob/master/Anexos/bokeh_plot%20(8).png" width="dimension_X" height="dimension_Y">
</p>

## Resultados
* Por la parte de los datos obtenidos se comprobó que en ciertos apartados los datos oficiales del Ecuador son muy des-actualizados.
* En base a los datos relacionados los indices mayores del Analfabetismo se encuentre de los 65 años a más tanto para mujeres como hombres, pero en relación con los hombres la mujeres muestra indices mayores, pero cabe recalcar que la media de dicha diferencia esta por el 2.82 %.

## Conclusión
* Bokeh es una librería que nos permite la presentación de gráficas novedosas y estéticamente hermosas, pero tras la des-continuación de bokeh.charts, se perdió un gran potencial por su parte para presentar diferentes tipos de gráficas, por lo que requiere un control mas profundo de el y otras librerías para obtener el mismo resultado.  

## Bibliografía

* Bokeh.pydata.org. (2017). Welcome to Bokeh — Bokeh 0.12.11 documentation. [online] Available at: https://bokeh.pydata.org/en/latest/index.html.

* Pandas.pydata.org. (2017). pandas: powerful Python data analysis toolkit — pandas 0.21.0 documentation. [online] Available at: http://pandas.pydata.org/pandas-docs/stable/index.html.

* Jupyter.org. (2017). Project Jupyter. [online] Available at: http://jupyter.org/.

## Anexos
* Recursos (png): 
   * https://github.com/programacion-taw-utpl-001/trabajo-final-primer-bimestre-final-003/tree/master/Anexos

