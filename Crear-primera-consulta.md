Para crear una consulta simple, sería con el siguiente código.

`$conex = new BData;`<br>
`$conex ->conexFile("NombreConexion.php"); // Nombre del archivo de conexión`<br>
`$conex ->tableBD("NombreTabla"); // Nombre de la tabla que vas a consultar`<br>
`$conex ->consultaBD("SELECT"); // Tipo de consulta`<br>
<br>
`echo $conex ->conSQL; // Te muestra el SQL de la consulta que estás haciendo.`<br>
`echo $conex ->resultError; // Te muestra los errores de la consulta ejecutada, sí no hay aparece vacío.`<br>
<br>
`$conex ->result; // array que contiene el resultado de la consulta.`<br>

Donde:

`echo $conex ->result[0][0]; // sería el título de la primer columna.`