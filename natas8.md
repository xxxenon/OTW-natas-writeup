Aca vemos el siguiente codigo 
`<?      $encodedSecret = "3d3d516343746d4d6d6c315669563362";      function encodeSecret($secret) {       return bin2hex(strrev(base64_encode($secret)));   }      if(array_key_exists("submit", $_POST)) {       if(encodeSecret($_POST['secret']) == $encodedSecret) {       print "Access granted. The password for natas9 is <censored>";       } else {       print "Wrong secret";       }   }   ?>`

Alli vemos la forma en la que se encodea el secret para obtener la password, asi que lo hacemos a la inversa para obtener el secret
Pasamos el encoded secret con hex2bin, luego lo damos vuelta (por el strrev) y por ultimo lo desencodeamos en base 64 y obtenemos oubWYf2kBq.

Pasando este secret obtenemos ZE1ck82lmdGIoErlhQgWND6j2Wzz6b6t