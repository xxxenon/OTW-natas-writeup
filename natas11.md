Este nos muestran el siguiente codigo php
![[Pasted image 20241015214216.png]]
En si nos muestra una operacion XOR con la data almacenada de una cookie, por defecto la data se encuentra alli arriba, nosotros podemos modificar unicamente como input al bgcolor. El tema esta en que la operacion XOR es reversible.
A xor B = C
A xor C = B
B xor C = A

Con esto en mente vamos a correr el codigo php para poder buscar la key ya que tenemos tanto la data de la cookie encodeada como la default data.
![[Pasted image 20241015214500.png]]
Vemos alli la key, aunque se encuentra repetida debido a la operacion XOR, esta compara caracter por caracter entre la key y lo que le pongamos, devuelve 0 si coinciden y 1 si no. Luego pasa el binario a ASCII.

Entonces nuestra clave es "eDWo"

Con la clave ahora simplemente buscamos el valor de la cookie para la que showpassword => yes
![[Pasted image 20241015215219.png]]
Seteamos la cookie y obtenemos la password yZdkjAYZRd3R7tq7T5kXMjMJlOIkzDeB