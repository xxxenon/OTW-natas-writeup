Aca nos encontramos con un login. Leyendo el codigo fuente vemos que es uno de los mas simples. En este caso lo bypasseamos con un sqli basico
![[Pasted image 20241017004639.png]]

la query es     `$query = "SELECT * from users where username=\"".$_REQUEST["username"]."\" and password=\"".$_REQUEST["password"]."\"";`

vemos que con el input que metimos nos quedaria de la siguiente forma
    `$query = "SELECT * from users where username=" or 1=1 -- - and password=\"".$_REQUEST["password"]."\"";` ----> esta ultima parte queda como comentario. Esta query se traduce a que traiga toda la info de users cuando el nombre de usuario este vacio o cuando 1=1 (que esto siempre se cumple)



Entonces obtenemos SdqIqBsFcz3yotlNYErZSZwblkm0lrvx

