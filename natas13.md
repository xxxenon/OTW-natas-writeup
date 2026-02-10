Bueno aca parece que hay alguna validacion de firma de archivo, es decir que revisa que tipo de archivo es antes de subirlo. Aca nos sirve saber que cada archivo tiene una firma para determinar que es. Esto se conoce como magic numbers y generalmente se encuentran al principio del binario
![[Pasted image 20241017003011.png]]
Aca un ejemplo de una imagen jpeg.

Lo que podemos hacer es crearnos un script y modificar la firma del archivo de forma que se detecte como una imagen jpg.
![[Pasted image 20241017004239.png]]

Al subir el archivo no olvidarse de modificar en el codigo fuente la extension del archivo, en este caso de .jpg a .php

Una vez que abramos la imagen obtendremos la password.
z3UYcr4v4uBpeX8f7EZbMHlzK4UR2XtQ

