Para crear una consulta simple, sería con el siguiente código.

`$conex = new BData;`
`$conex ->conexFile("NombreConexion.php"); // Nombre del archivo de conexión`
`$conex ->tableBD("NombreTabla"); // Nombre de la tabla que vas a consultar`
`$conex ->consultaBD("SELECT"); // Tipo de consulta`

`echo $conex ->conSQL; // Te muestra el SQL de la consulta que estás haciendo.`
`echo $conex ->resultError; // Te muestra los errores de la consulta ejecutada, sí no hay aparece vacío.`

`$conex ->result; // array que contiene el resultado de la consulta.`

Donde:

`echo $conex ->result[0][0]; // sería el título de la primer columna.`