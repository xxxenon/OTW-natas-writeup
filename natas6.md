Viendo el codigo fuente que nos proporciona vemos que al proporcionar el secret correcto nos devuelve la password del siguiente user. 
`   include "includes/secret.inc";          if(array_key_exists("submit", $_POST)) {           if($secret == $_POST['secret']) {           print "Access granted. The password for natas7 is <censored>";       } else {           print "Wrong secret";       }       }   ?>`

Este secret vemos que se encuentra dentro del directorio /includes/secret.inc en su codigo fuente. Proporcionando este secret encontrado nos da la contraseña
bmg8SvU1LizuWjx3y7xkNERkHxGre0GS