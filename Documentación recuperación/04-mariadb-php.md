# PRÁCTICA 04 – INSTALACIÓN Y CONFIGURACIÓN DE MARIADB Y PHP

## 1. Objetivo de la práctica

Instalar y configurar MariaDB en Ubuntu Server y conectarlo con PHP para crear una aplicación web capaz de almacenar, consultar e insertar información.

Durante esta práctica aprenderemos a:

- Instalar y administrar MariaDB.
- Crear bases de datos y tablas.
- Insertar, consultar, modificar y eliminar registros.
- Crear usuarios de MariaDB.
- Asignar permisos sobre una base de datos.
- Conectar PHP con MariaDB.
- Crear una página PHP que consulte información.
- Crear un formulario web para insertar usuarios.
- Comprobar el funcionamiento desde Linux Mint sin permisos de administrador.

---

# 2. ENTORNO DE TRABAJO

## 2.1. Identificar los equipos

Trabajamos con dos máquinas:

**Linux Mint:** ordenador cliente desde el que accedemos al servidor mediante SSH y comprobamos las páginas web.

**Ubuntu Server:** servidor donde instalamos MariaDB, configuramos la base de datos y ejecutamos Apache y PHP.

Datos de nuestra práctica:

| Elemento | Valor |
|---|---|
| Sistema cliente | Linux Mint |
| Sistema servidor | Ubuntu Server |
| Usuario del servidor | josep |
| Dirección IP | 192.168.0.35 |
| Base de datos | practica04 |
| Tabla | usuarios |
| Usuario MariaDB | phpuser |
| Primer sitio web | sitio1.local |

Importante: la dirección IP puede cambiar dependiendo de la red.

## 2.2. Conectarnos mediante SSH

**Dónde:** terminal LOCAL de Linux Mint.

Comando:

```bash
ssh josep@192.168.0.35
```

¿Qué hace?

Establece una conexión SSH desde Linux Mint hacia Ubuntu Server.

Una vez conectados veremos:

```text
josep@ubuntuserverpracticarexamen:~$
```

A partir de ese momento podemos administrar Ubuntu Server.

**Importante:** en nuestro ordenador del instituto no tenemos permisos de administrador en Linux Mint. Los comandos `sudo` de esta práctica se ejecutan en Ubuntu Server mediante SSH, no en Linux Mint.

---

# 3. INSTALACIÓN DE MARIADB

## 3.1. Actualizar los repositorios

**Dónde:** Ubuntu Server mediante SSH.

Comando:

```bash
sudo apt update
```

¿Qué hace?

Actualiza la lista de paquetes disponibles en los repositorios configurados de Ubuntu.

## 3.2. Instalar MariaDB Server

Comando:

```bash
sudo apt install mariadb-server -y
```

¿Qué hace?

Instala MariaDB Server, un sistema gestor de bases de datos relacional que permite almacenar, organizar y consultar información.

Explicación:

- `sudo`: ejecuta el comando con permisos de administrador.
- `apt install`: instala paquetes.
- `mariadb-server`: indica el paquete que queremos instalar.
- `-y`: acepta automáticamente la confirmación.

## 3.3. Comprobar el estado de MariaDB

Comando:

```bash
sudo systemctl status mariadb --no-pager
```

¿Qué hace?

Muestra el estado del servicio MariaDB.

Resultado esperado:

```text
Active: active (running)
```

Esto significa que MariaDB está instalado y funcionando correctamente.

## 3.4. Entrar en MariaDB

Comando:

```bash
sudo mariadb
```

¿Qué hace?

Abre la consola de administración de MariaDB utilizando los permisos administrativos del sistema.

Resultado esperado:

```text
MariaDB [(none)]>
```

A partir de aquí ejecutaremos instrucciones SQL.

---

# 4. CREACIÓN DE LA BASE DE DATOS

## 4.1. Consultar las bases de datos existentes

**Dónde:** dentro de MariaDB.

Comando:

```sql
SHOW DATABASES;
```

¿Qué hace?

Muestra todas las bases de datos existentes en MariaDB.

En nuestra práctica encontramos:

```text
information_schema
mysql
performance_schema
sys
```

Son bases de datos internas del sistema.

## 4.2. Crear nuestra base de datos

Comando:

```sql
CREATE DATABASE practica04;
```

¿Qué hace?

Crea una nueva base de datos llamada `practica04`.

Resultado esperado:

```text
Query OK, 1 row affected
```

## 4.3. Comprobar que se ha creado

Comando:

```sql
SHOW DATABASES;
```

¿Qué hace?

Muestra las bases de datos existentes para comprobar que aparece `practica04`.

## 4.4. Seleccionar la base de datos

Comando:

```sql
USE practica04;
```

¿Qué hace?

Selecciona la base de datos en la que queremos trabajar.

Resultado esperado:

```text
Database changed
```

El indicador cambia a:

```text
MariaDB [practica04]>
```

---

# 5. CREACIÓN DE LA TABLA USUARIOS

## 5.1. Crear la tabla

**Dónde:** dentro de MariaDB, con la base de datos `practica04` seleccionada.

Comando:

```sql
CREATE TABLE usuarios (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    correo VARCHAR(100) NOT NULL
);
```

¿Qué hace?

Crea una tabla llamada `usuarios` con tres campos:

| Campo | Función |
|---|---|
| id | Identificador único de cada usuario |
| nombre | Guarda el nombre |
| correo | Guarda el correo electrónico |

Explicación:

- `CREATE TABLE`: crea una tabla.
- `INT`: almacena números enteros.
- `AUTO_INCREMENT`: genera identificadores automáticamente.
- `PRIMARY KEY`: identifica cada registro de forma única.
- `VARCHAR(100)`: almacena texto de hasta 100 caracteres.
- `NOT NULL`: obliga a introducir un valor.

Resultado esperado:

```text
Query OK, 0 rows affected
```

## 5.2. Comprobar que la tabla existe

Comando:

```sql
SHOW TABLES;
```

¿Qué hace?

Muestra todas las tablas de la base de datos seleccionada.

Resultado esperado:

```text
usuarios
```

## 5.3. Consultar la estructura de la tabla

Comando:

```sql
DESCRIBE usuarios;
```

¿Qué hace?

Muestra las columnas, tipos de datos y restricciones de la tabla.

Resultado observado:

| Campo | Tipo | Null | Key | Extra |
|---|---|---|---|---|
| id | int(11) | NO | PRI | auto_increment |
| nombre | varchar(100) | NO | | |
| correo | varchar(100) | NO | | |

Esto confirma que la tabla está creada correctamente.

---

# 6. OPERACIONES CON REGISTROS SQL

## 6.1. Insertar usuarios

**Dónde:** dentro de MariaDB.

Comando:

```sql
INSERT INTO usuarios (nombre, correo)
VALUES
('Ana', 'ana@example.com'),
('Luis', 'luis@example.com');
```

¿Qué hace?

Inserta dos registros dentro de la tabla `usuarios`.

El identificador se genera automáticamente gracias a `AUTO_INCREMENT`.

Resultado esperado:

```text
Query OK, 2 rows affected
```

## 6.2. Consultar los registros

Comando:

```sql
SELECT * FROM usuarios;
```

¿Qué hace?

Muestra todos los registros almacenados en la tabla.

Inicialmente tendremos a Ana y Luis.

## 6.3. Modificar un usuario

Comando:

```sql
UPDATE usuarios
SET correo = 'ana.nuevo@example.com'
WHERE id = 1;
```

¿Qué hace?

Modifica el correo electrónico de Ana.

Explicación:

- `UPDATE`: indica que queremos modificar datos.
- `SET`: establece el nuevo valor.
- `WHERE`: indica qué registro queremos modificar.

Resultado esperado:

```text
Query OK, 1 row affected
```

**Importante:** debemos utilizar `WHERE` para modificar únicamente el registro deseado.

## 6.4. Comprobar la modificación

Comando:

```sql
SELECT * FROM usuarios;
```

¿Qué hace?

Muestra los registros para comprobar que el correo de Ana ha cambiado.

## 6.5. Eliminar un usuario

Comando:

```sql
DELETE FROM usuarios
WHERE id = 2;
```

¿Qué hace?

Elimina el registro cuyo identificador es 2, correspondiente a Luis.

Resultado esperado:

```text
Query OK, 1 row affected
```

**Importante:** nunca debemos olvidar `WHERE` cuando queramos eliminar un registro concreto.

## 6.6. Comprobar los registros restantes

Comando:

```sql
SELECT * FROM usuarios;
```

Resultado esperado:

Ana aparece con su nuevo correo electrónico.

---

# 7. CREACIÓN DE UN USUARIO PARA PHP

## 7.1. Crear el usuario phpuser

**Dónde:** dentro de MariaDB como administrador.

Comando:

```sql
CREATE USER 'phpuser'@'localhost' IDENTIFIED BY 'TU_CONTRASEÑA';
```

¿Qué hace?

Crea un usuario llamado `phpuser` que podrá conectarse a MariaDB desde el propio servidor.

Explicación:

- `CREATE USER`: crea un usuario.
- `phpuser`: nombre del usuario.
- `localhost`: limita el acceso a conexiones locales.
- `IDENTIFIED BY`: establece su contraseña.

Sustituimos `TU_CONTRASEÑA` por una contraseña propia.

No debemos compartirla ni publicarla.

## 7.2. Asignar permisos sobre la base de datos

Comando:

```sql
GRANT SELECT, INSERT, UPDATE, DELETE ON practica04.* TO 'phpuser'@'localhost';
```

¿Qué hace?

Permite que el usuario `phpuser` pueda trabajar con los datos de la base de datos `practica04`.

Permisos:

| Permiso | Función |
|---|---|
| SELECT | Consultar datos |
| INSERT | Insertar datos |
| UPDATE | Modificar datos |
| DELETE | Eliminar datos |

La expresión `practica04.*` indica que los permisos se aplican a todas las tablas de esa base de datos.

## 7.3. Comprobar los permisos

Comando:

```sql
SHOW GRANTS FOR 'phpuser'@'localhost';
```

¿Qué hace?

Muestra los permisos asignados al usuario.

Resultado esperado:

```text
GRANT SELECT, INSERT, UPDATE, DELETE ON `practica04`.*
TO `phpuser`@`localhost`
```

También puede aparecer `GRANT USAGE ON *.*`, que indica que el usuario existe, pero no concede permisos generales sobre todas las bases de datos.

## 7.4. Salir de MariaDB

Comando:

```sql
EXIT;
```

¿Qué hace?

Cierra la consola de MariaDB y devuelve el control a la terminal de Ubuntu Server.

---

# 8. COMPROBAR EL ACCESO DEL USUARIO PHP

## 8.1. Conectarnos utilizando phpuser

**Dónde:** Ubuntu Server, fuera de MariaDB.

Comando:

```bash
mariadb -u phpuser -p practica04
```

¿Qué hace?

Intenta entrar en la base de datos utilizando el usuario `phpuser`.

Explicación:

- `mariadb`: inicia el cliente.
- `-u phpuser`: indica el usuario.
- `-p`: solicita la contraseña.
- `practica04`: selecciona la base de datos.

Introducimos la contraseña que hemos establecido.

Resultado esperado:

```text
MariaDB [practica04]>
```

Si aparece un error `ERROR 1045`, debemos comprobar la contraseña y la configuración del usuario.

## 8.2. Consultar los usuarios utilizando phpuser

Comando:

```sql
SELECT * FROM usuarios;
```

¿Qué hace?

Comprueba que el usuario `phpuser` puede consultar los registros almacenados en la tabla.

## 8.3. Salir de MariaDB

Comando:

```sql
EXIT;
```

¿Qué hace?

Cierra la sesión del usuario `phpuser`.

---

# 9. PREPARAR PHP PARA CONECTARSE A MARIADB

## 9.1. Comprobar la versión de PHP

**Dónde:** Ubuntu Server.

Comando:

```bash
php -v
```

¿Qué hace?

Muestra la versión de PHP instalada.

En nuestra práctica obtuvimos:

```text
PHP 8.3.6
```

## 9.2. Comprobar los módulos de conexión

Comando:

```bash
php -m | grep -E 'mysqli|pdo_mysql'
```

¿Qué hace?

Busca los módulos de PHP que permiten conectarse a bases de datos MySQL y MariaDB.

Los módulos son:

- `mysqli`: permite conectar PHP con MariaDB.
- `pdo_mysql`: permite utilizar PDO.

Si no aparece ninguno, debemos instalar el conector.

## 9.3. Instalar el conector PHP para MariaDB

Comando:

```bash
sudo apt install php-mysql -y
```

¿Qué hace?

Instala la extensión PHP que proporciona los conectores `mysqli` y `pdo_mysql`.

## 9.4. Reiniciar Apache

Comando:

```bash
sudo systemctl restart apache2
```

¿Qué hace?

Reinicia Apache para que cargue los módulos PHP instalados.

## 9.5. Comprobar los conectores

Comando:

```bash
php -m | grep -E 'mysqli|pdo_mysql'
```

Resultado esperado:

```text
mysqli
pdo_mysql
```

---

# 10. CREAR UNA PÁGINA PHP DE CONEXIÓN

## 10.1. Crear el archivo prueba_db.php

**Dónde:** Ubuntu Server.

Comando:

```bash
sudo nano /var/www/sitio1/prueba_db.php
```

¿Qué hace?

Crea una página PHP dentro del primer sitio web.

## 10.2. Introducir el código PHP

Contenido:

```php
<?php

$conexion = new mysqli(
    "localhost",
    "phpuser",
    "TU_CONTRASEÑA",
    "practica04"
);

if ($conexion->connect_error) {
    die("Error de conexión: " . $conexion->connect_error);
}

echo "<h1>Conexión con MariaDB correcta</h1>";

$resultado = $conexion->query("SELECT * FROM usuarios");

while ($fila = $resultado->fetch_assoc()) {
    echo "<p>";
    echo $fila["nombre"] . " - " . $fila["correo"];
    echo "</p>";
}

$conexion->close();

?>
```

Sustituimos `TU_CONTRASEÑA` por la contraseña elegida para `phpuser`.

¿Qué hace el código?

- `new mysqli()`: establece la conexión con MariaDB.
- `localhost`: indica que la base de datos está en el propio servidor.
- `phpuser`: usuario de conexión.
- `practica04`: base de datos que utilizaremos.
- `connect_error`: comprueba si ha ocurrido algún error.
- `query()`: ejecuta una consulta SQL.
- `SELECT * FROM usuarios`: consulta todos los registros.
- `fetch_assoc()`: recupera cada registro como un array asociativo.
- `close()`: cierra la conexión.

## 10.3. Guardar el archivo

En Nano pulsamos:

1. Ctrl + O.
2. Enter.
3. Ctrl + X.

## 10.4. Comprobar la conexión desde el navegador

En nuestra práctica original utilizamos Windows con el nombre `sitio1.local`.

Para Linux Mint, al no tener permisos de administrador para modificar `/etc/hosts`, podemos utilizar la IP directamente si `sitio1.local` continúa siendo el VirtualHost predeterminado del puerto 80.

Dirección:

```text
http://192.168.0.35/prueba_db.php
```

También podemos comprobarlo desde la terminal LOCAL de Linux Mint:

```bash
curl -H "Host: sitio1.local" http://192.168.0.35/prueba_db.php
```

Resultado esperado:

```html
<h1>Conexión con MariaDB correcta</h1>
<p>Ana - ana.nuevo@example.com</p>
```

Después de insertar Carlos, también aparecerá su registro.

Esto demuestra que PHP se conecta correctamente con MariaDB y recupera sus datos.

---

# 11. CREAR UN FORMULARIO PARA INSERTAR USUARIOS

## 11.1. Crear el archivo insertar.php

**Dónde:** Ubuntu Server.

Comando:

```bash
sudo nano /var/www/sitio1/insertar.php
```

¿Qué hace?

Crea un archivo PHP que utilizaremos para introducir nuevos usuarios mediante un formulario web.

## 11.2. Introducir el código PHP

Contenido:

```php
<?php

$conexion = new mysqli(
    "localhost",
    "phpuser",
    "TU_CONTRASEÑA",
    "practica04"
);

if ($conexion->connect_error) {
    die("Error de conexión con MariaDB");
}

$conexion->set_charset("utf8mb4");

$mensaje = "";

if ($_SERVER["REQUEST_METHOD"] == "POST") {

    $nombre = trim($_POST["nombre"] ?? "");
    $correo = trim($_POST["correo"] ?? "");

    if ($nombre == "" || $correo == "") {
        $mensaje = "Debes completar todos los campos.";

    } elseif (!filter_var($correo, FILTER_VALIDATE_EMAIL)) {
        $mensaje = "El correo electrónico no es válido.";

    } else {

        $consulta = $conexion->prepare(
            "INSERT INTO usuarios (nombre, correo) VALUES (?, ?)"
        );

        $consulta->bind_param("ss", $nombre, $correo);

        if ($consulta->execute()) {
            $mensaje = "Usuario insertado correctamente.";
        } else {
            $mensaje = "No se pudo insertar el usuario.";
        }

        $consulta->close();
    }
}

?>

<!DOCTYPE html>
<html lang="es">

<head>
    <meta charset="UTF-8">
    <title>Registrar usuarios</title>
</head>

<body>

    <h1>Registro de usuarios</h1>

    <p>
        <?= htmlspecialchars($mensaje, ENT_QUOTES, "UTF-8") ?>
    </p>

    <form method="POST">

        <label>Nombre:</label>
        <input type="text" name="nombre" maxlength="100" required>

        <br><br>

        <label>Correo electrónico:</label>
        <input type="email" name="correo" maxlength="100" required>

        <br><br>

        <button type="submit">Guardar usuario</button>

    </form>

</body>
</html>

<?php
$conexion->close();
?>
```

Sustituimos `TU_CONTRASEÑA` por la contraseña que elegimos para `phpuser`.

¿Qué hace el código?

- Se conecta a MariaDB.
- Selecciona la base de datos `practica04`.
- Recibe los datos enviados mediante el formulario.
- Comprueba que los campos estén completos.
- Valida el formato del correo electrónico.
- Utiliza consultas preparadas para insertar los datos.
- Muestra un mensaje cuando termina la operación.

### Consultas preparadas

Las instrucciones:

```php
$consulta = $conexion->prepare(
    "INSERT INTO usuarios (nombre, correo) VALUES (?, ?)"
);
```

Preparan la consulta SQL.

La instrucción:

```php
$consulta->bind_param("ss", $nombre, $correo);
```

Asocia los datos introducidos en el formulario a los dos parámetros.

El tipo `s` significa texto (string).

Este procedimiento ayuda a evitar inyecciones SQL.

## 11.3. Guardar el archivo

En Nano pulsamos:

1. Ctrl + O.
2. Enter.
3. Ctrl + X.

---

# 12. COMPROBAR EL FORMULARIO WEB

## 12.1. Abrir el formulario

**Dónde:** navegador de Linux Mint.

Si `sitio1.local` continúa siendo el VirtualHost predeterminado del puerto 80, podemos utilizar:

```text
http://192.168.0.35/insertar.php
```

¿Qué comprobamos?

Que Apache encuentra el archivo, PHP ejecuta el código y aparece el formulario de registro.

Deben aparecer:

- Campo Nombre.
- Campo Correo electrónico.
- Botón Guardar usuario.

También podemos solicitar la página desde la terminal LOCAL de Linux Mint:

```bash
curl -H "Host: sitio1.local" http://192.168.0.35/insertar.php
```

Esto permite comprobar el contenido HTML sin modificar `/etc/hosts`.

## 12.2. Insertar un usuario desde el formulario

En nuestra práctica utilizamos los siguientes datos de prueba:

```text
Nombre: Carlos
Correo: carlos@example.com
```

Pulsamos el botón:

```text
Guardar usuario
```

Resultado obtenido:

```text
Usuario insertado correctamente.
```

Esto confirma que el formulario ha enviado los datos y que PHP ha ejecutado la inserción.

---

# 13. COMPROBAR LOS DATOS INSERTADOS

## 13.1. Consultar los registros desde MariaDB

**Dónde:** Ubuntu Server.

Comando:

```bash
mariadb -u phpuser -p practica04 -e "SELECT * FROM usuarios;"
```

¿Qué hace?

Inicia sesión con `phpuser`, selecciona `practica04` y muestra todos los registros de la tabla.

Resultado observado:

Aparecen Ana y Carlos con sus respectivos correos electrónicos.

## 13.2. Mostrar los registros desde PHP

Abrimos desde el navegador:

```text
http://192.168.0.35/prueba_db.php
```

Resultado obtenido:

```text
Conexión con MariaDB correcta

Ana - ana.nuevo@example.com

Carlos - carlos@example.com
```

Esto demuestra que PHP puede recuperar los datos que previamente se han insertado mediante el formulario.

## 13.3. Comprobar la sintaxis de los archivos PHP

**Dónde:** Ubuntu Server.

Comando:

```bash
php -l /var/www/sitio1/prueba_db.php && php -l /var/www/sitio1/insertar.php
```

¿Qué hace?

Comprueba que los dos archivos PHP no contienen errores de sintaxis.

Resultado obtenido:

```text
No syntax errors detected in /var/www/sitio1/prueba_db.php
No syntax errors detected in /var/www/sitio1/insertar.php
```

Esto confirma que ambos archivos tienen una sintaxis correcta.

---

# 14. ERRORES HABITUALES Y SOLUCIONES

## Error 1. MariaDB no está funcionando

Comando:

```bash
sudo systemctl status mariadb --no-pager
```

¿Qué hace?

Comprueba el estado del servicio.

Si está detenido, podemos iniciarlo:

```bash
sudo systemctl start mariadb
```

## Error 2. Access denied for user

Puede aparecer:

```text
ERROR 1045 (28000): Access denied
```

¿Qué significa?

MariaDB ha rechazado el acceso del usuario.

Debemos comprobar:

- Que el nombre del usuario es correcto.
- Que la contraseña es correcta.
- Que el usuario está autorizado a conectarse desde localhost.
- Que los permisos están asignados correctamente.

Podemos consultar los permisos mediante:

```sql
SHOW GRANTS FOR 'phpuser'@'localhost';
```

Si necesitamos restablecer la contraseña y tenemos acceso administrativo:

```bash
sudo mariadb
```

Dentro de MariaDB:

```sql
ALTER USER 'phpuser'@'localhost' IDENTIFIED BY 'TU_NUEVA_CONTRASEÑA';
```

Sustituimos el texto por una nueva contraseña privada.

## Error 3. PHP no puede conectarse a MariaDB

Comprobamos los módulos:

```bash
php -m | grep -E 'mysqli|pdo_mysql'
```

Si no aparecen, instalamos:

```bash
sudo apt install php-mysql -y
```

Después reiniciamos Apache:

```bash
sudo systemctl restart apache2
```

## Error 4. Error 404 Not Found

¿Qué significa?

El servidor no encuentra el archivo solicitado en la ruta o el sitio seleccionado.

Comprobamos que el archivo existe:

```bash
ls -l /var/www/sitio1/insertar.php
```

También comprobamos directamente el servidor:

```bash
curl -i -H "Host: sitio1.local" http://localhost/insertar.php
```

Si devuelve `HTTP/1.1 200 OK`, Apache encuentra el archivo al recibir esa petición.

## Error 5. Error 500 Internal Server Error

Puede producirse por un error de PHP o de configuración.

Comprobamos la sintaxis:

```bash
php -l /var/www/sitio1/prueba_db.php
```

Podemos consultar el registro de errores de Apache:

```bash
sudo tail -n 50 /var/log/apache2/error.log
```

## Error 6. Linux Mint no reconoce los dominios locales

En el ordenador del instituto no tenemos permisos de administrador para modificar `/etc/hosts`.

Por tanto, realizamos las pruebas con:

```bash
curl -H "Host: sitio1.local" http://192.168.0.35/
```

Para la página de conexión:

```bash
curl -H "Host: sitio1.local" http://192.168.0.35/prueba_db.php
```

Y para el formulario:

```bash
curl -H "Host: sitio1.local" http://192.168.0.35/insertar.php
```

También podemos utilizar directamente la IP en el navegador cuando el primer VirtualHost sea el predeterminado:

```text
http://192.168.0.35/insertar.php
```

---

# 15. SEGURIDAD Y PROTECCIÓN DE CONTRASEÑAS

Durante esta práctica hemos utilizado una contraseña para el usuario `phpuser`.

Los archivos PHP de prueba contienen las credenciales de conexión a MariaDB.

Por eso debemos recordar:

- No publicar contraseñas en GitHub.
- No subir archivos PHP que contengan credenciales reales a repositorios públicos.
- No compartir archivos con contraseñas.
- No utilizar credenciales reales en ejercicios públicos.
- Mantener la cuenta PHP con los permisos mínimos necesarios.

Para un proyecto real es preferible almacenar las credenciales fuera del directorio público de la web o utilizar variables de entorno.

En esta práctica utilizamos contraseñas de laboratorio para aprender el funcionamiento de PHP y MariaDB.

---

# 16. COMPROBACIÓN FINAL DE LA PRÁCTICA

Antes de dar por terminada la práctica debemos comprobar:

- [ ] MariaDB está instalado y funcionando.
- [ ] Hemos creado la base de datos `practica04`.
- [ ] Hemos creado la tabla `usuarios`.
- [ ] Hemos comprobado su estructura.
- [ ] Hemos insertado registros mediante SQL.
- [ ] Hemos modificado un registro.
- [ ] Hemos eliminado un registro.
- [ ] Hemos creado el usuario `phpuser`.
- [ ] Hemos asignado los permisos necesarios.
- [ ] Hemos comprobado el acceso de `phpuser`.
- [ ] PHP tiene instalado el conector `php-mysql`.
- [ ] Hemos creado `prueba_db.php`.
- [ ] PHP se conecta correctamente con MariaDB.
- [ ] Hemos creado `insertar.php`.
- [ ] El formulario permite introducir usuarios.
- [ ] Carlos se ha guardado correctamente.
- [ ] PHP muestra Ana y Carlos.
- [ ] Los archivos PHP no tienen errores de sintaxis.
- [ ] Podemos realizar las comprobaciones desde Linux Mint sin modificar `/etc/hosts`.

---

# 17. ¿CÓMO COMPROBAMOS QUE TODO FUNCIONA?

## 17.1. Comprobar MariaDB

Dónde: Ubuntu Server.

```bash
sudo systemctl is-active mariadb
```

Resultado esperado:

```text
active
```

## 17.2. Comprobar la base de datos y la tabla

Dentro de MariaDB:

```sql
USE practica04;
SHOW TABLES;
DESCRIBE usuarios;
```

Debe aparecer la tabla `usuarios` con los campos `id`, `nombre` y `correo`.

## 17.3. Comprobar los permisos del usuario

Dentro de MariaDB:

```sql
SHOW GRANTS FOR 'phpuser'@'localhost';
```

Deben aparecer los permisos SELECT, INSERT, UPDATE y DELETE sobre `practica04`.

## 17.4. Comprobar PHP y MariaDB

Desde la terminal LOCAL de Linux Mint:

```bash
curl -H "Host: sitio1.local" http://192.168.0.35/prueba_db.php
```

Resultado esperado:

```text
Conexión con MariaDB correcta
Ana - ana.nuevo@example.com
Carlos - carlos@example.com
```

## 17.5. Comprobar el formulario

Desde el navegador de Linux Mint, si sitio1 es el VirtualHost predeterminado:

```text
http://192.168.0.35/insertar.php
```

Debe aparecer el formulario de registro.

## 17.6. Comprobar los datos desde MariaDB

Desde Ubuntu Server:

```bash
mariadb -u phpuser -p practica04 -e "SELECT * FROM usuarios;"
```

Deben aparecer los registros almacenados.

## 17.7. Comprobar la sintaxis PHP

Desde Ubuntu Server:

```bash
php -l /var/www/sitio1/prueba_db.php && php -l /var/www/sitio1/insertar.php
```

Resultado esperado:

```text
No syntax errors detected in /var/www/sitio1/prueba_db.php
No syntax errors detected in /var/www/sitio1/insertar.php
```

---

# 18. RESUMEN DE COMANDOS IMPORTANTES PARA EL EXAMEN

| Comando | Función |
|---|---|
| `sudo apt update` | Actualiza los repositorios |
| `sudo apt install mariadb-server -y` | Instala MariaDB |
| `sudo systemctl status mariadb` | Comprueba el servicio |
| `sudo mariadb` | Entra como administrador |
| `SHOW DATABASES;` | Muestra las bases de datos |
| `CREATE DATABASE practica04;` | Crea una base de datos |
| `USE practica04;` | Selecciona una base de datos |
| `CREATE TABLE usuarios (...)` | Crea una tabla |
| `SHOW TABLES;` | Muestra las tablas |
| `DESCRIBE usuarios;` | Muestra su estructura |
| `INSERT INTO` | Inserta registros |
| `SELECT * FROM usuarios;` | Consulta registros |
| `UPDATE` | Modifica registros |
| `DELETE FROM` | Elimina registros |
| `CREATE USER` | Crea un usuario |
| `GRANT` | Asigna permisos |
| `SHOW GRANTS` | Consulta los permisos |
| `mariadb -u phpuser -p practica04` | Conecta como phpuser |
| `sudo apt install php-mysql -y` | Instala el conector PHP |
| `php -m` | Muestra los módulos PHP |
| `new mysqli()` | Establece una conexión PHP con MariaDB |
| `prepare()` | Prepara una consulta SQL |
| `bind_param()` | Asocia los valores a los parámetros |
| `execute()` | Ejecuta la consulta preparada |
| `php -l archivo.php` | Comprueba la sintaxis PHP |

---

# 19. CONCLUSIÓN

En esta práctica hemos instalado MariaDB en Ubuntu Server y hemos aprendido a administrar bases de datos y tablas mediante SQL.

Hemos creado una base de datos llamada `practica04`, una tabla de usuarios y un usuario específico para la aplicación PHP, asignándole permisos únicamente sobre nuestra base de datos.

También hemos instalado el conector PHP para MariaDB y hemos creado dos páginas web:

- `prueba_db.php`: permite conectarse a la base de datos, consultar los registros y mostrarlos en pantalla.
- `insertar.php`: permite introducir nuevos usuarios desde un formulario web.

Finalmente, hemos comprobado que los datos introducidos mediante el formulario se guardan en MariaDB y que PHP puede recuperarlos posteriormente.

Con esta práctica hemos aprendido a conectar un servidor web Apache con una base de datos MariaDB utilizando PHP.
