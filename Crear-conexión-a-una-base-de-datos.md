Para crear una conexión a una base de datos se requiere crear un archivo _php_ en la carpeta _bdata_ dentro de la carpeta _eDBase_. El archivo se puede guardar con cualquier nombre, sólo que haga referencia a la base de datos que se va a conectar.

Dentro del archivo se deben crear las siguientes variables:

`<?`<br>
`$BD_Obj->SysVars=array();`<br>
`$BD_Obj->SysVars["typeConnect"]="MySQL"; // Tipo de Base de Datos. ODBC,SyBase,MsSQL,MySQL,ORA(Oracle),PG(PostGres).`<br>
`$BD_Obj->SysVars["bdata"]="NombreBD"; // Nombre de la Base de Datos.`<br>
`$BD_Obj->SysVars["server"]="IPoRED"; // IP o nombre de red del Servidor.`<br>
`$BD_Obj->SysVars["user"]="usuario_bd"; // Usuario para autentificar`<br>
`$BD_Obj->SysVars["password"]="********"; // Password`<br>
`$BD_Obj->SysVars["log"]="1"; // Para activar o desactivar logs, se guardaran en carpeta _conSQL_ dentro de _eDBase_. _0(desactivado), 1(activado)_`<br>
`$BD_Obj->SysVars["NoMonth"]="4"; // Numero de meses a guardar.`<br>
`$BD_Obj->SysVars["NoFiles"]="100"; // Número máximo de archivos a guardar.`<br>
`$BD_Obj->SysVars["encrypt"]="0"; // Si se encrypta la contraseña o no, más adelante se explica como activarla`<br>
`?>`<br>