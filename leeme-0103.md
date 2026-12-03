# Santiago Medrano NC 0103
En visión artificial, antes de que un algoritmo detecte rostros, placas vehiculares o defectos en una línea de producción, necesitamos limpiar el ruido de la imagen. Para lograrlo, aplicamos filtros espaciales (suavizado o desenfoque). En esta práctica verás cómo las matemáticas de matrices (convolución) transforman una fotografía en tiempo real, todo de forma lineal y secuencial (sin crear funciones propias).
# Imagen Original
![alt text](image-5.png)
# Desenfoque Gaussiano: Utiliza una campana de Gauss: los píxeles del centro tienen mayor peso que los bordes.
![alt text](image-1.png)
# Convolucion: Desliza una matriz matemática (kernel) sobre cada píxel de la imagen para promediar vecinos.
![alt text](image-2.png)
# Desenfoque Caja: Calcula el promedio aritmético simple de todos los píxeles dentro de una caja (ventana). 
![alt text](image-3.png)
# Desenfoque Mediana: Ordena los valores de los píxeles vecinos y elige el valor central (la mediana estadística).
![alt text](image-4.png)
# CIERRE Y LIMPIEZA DE MEMORIA
![alt text](image.png)