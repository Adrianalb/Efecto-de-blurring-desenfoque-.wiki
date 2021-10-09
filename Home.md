Desarrollar un programa que realice el efecto de desenfoque sobre una imagen de gran pixelaje (mayor a 2000 pixeles ya sea en alto o ancho de la imagen). Determine la dimensión mínima de la mascara para observar el efecto de desenfoque y el número de threads óptimo para desarrollar este proceso en el menor tiempo posible. 

### Imagen 1

Dimensiones: 400 x 250

Tiempo: 0.051s

![](https://github.com/Adrianalb/Efecto-de-blurring-desenfoque-/blob/main/sample.bmp)
![](https://github.com/Adrianalb/Efecto-de-blurring-desenfoque-/blob/main/imagen1_blur.bmp)
### Imagen 2

Dimensiones: 512 x 512

Tiempo: 0.096s

![](https://github.com/Adrianalb/Efecto-de-blurring-desenfoque-/blob/main/au1.bmp)
![](https://github.com/Adrianalb/Efecto-de-blurring-desenfoque-/blob/main/imagen2_blur.bmp)
### Imagen 3

Dimensiones: 293 x 363

Tiempo: 0.082s

![](https://github.com/Adrianalb/Efecto-de-blurring-desenfoque-/blob/main/linux1.bmp)
![](https://github.com/Adrianalb/Efecto-de-blurring-desenfoque-/blob/main/imagen3_blur.bmp)

### Imagen 4

Dimensiones: 600 x 600

Tiempo: 0.123s

![](https://github.com/Adrianalb/Efecto-de-blurring-desenfoque-/blob/main/champ1.bmp)
![](https://github.com/Adrianalb/Efecto-de-blurring-desenfoque-/blob/main/imagen4_blur.bmp)

### Errores
Se intentó procesar la sigiente imagemn con dimensiones de 3840 x 2160

![](https://github.com/Adrianalb/Efecto-de-blurring-desenfoque-/blob/main/sample2.bmp)

Desafortunadamente las características de la computadora no permitieron trabajar con imágenes muy grandes, aparecían las imágenes dañadas
Evidencia:

![](https://github.com/Adrianalb/Efecto-de-blurring-desenfoque-/blob/main/Error.JPG)


O en algunos casos este error:

![](https://github.com/Adrianalb/Efecto-de-blurring-desenfoque-/blob/main/Permision%20denied.JPG)

## General
La dimensión para obtener el blurring en estas imágenes fue de **9 x 9 = 81**
### Número de threads
Se obtuvo la siguiente grafica en Excel:

![](https://github.com/Adrianalb/Efecto-de-blurring-desenfoque-/blob/main/Grafica%20threads.JPG)

Por lo tanto se concluye que el número optimo de threads para mi computadora es **2**



