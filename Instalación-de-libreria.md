Para instalar la librería eDBase y usarla en tu proyecto PHP, hay que colocar la carpeta eDBase en la raiz del directorio web.

Hay que incluir el archivo header en la pagina php donde se va a usar.

`// incluimos la clase de las Bases de Datos.`<br>
`$DIRroot = str_replace("\\","/",realpath(dirname(__FILE__)."/../../..").'/');`<br>
`require_once($DIRroot."/eDBase/plugins/class/header.class.php");`<br>
