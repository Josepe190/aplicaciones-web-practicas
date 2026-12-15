# MANUAL COMPLETO – CREACIÓN DE PÁGINAS WEB CON APACHE2, PHP, PYTHON Y MARIADB

# 1. OBJETIVO

Aprender a crear diferentes tipos de páginas web utilizando Apache2 en Ubuntu Server.

Trabajaremos con páginas estáticas, páginas protegidas mediante contraseña, aplicaciones Python, PHP y aplicaciones conectadas a MariaDB.

Aprenderemos a:

- Crear sitios web desde cero.
- Configurar VirtualHosts.
- Crear alias para diferentes dominios.
- Proteger directorios con contraseñas.
- Crear páginas con HTML, CSS y JavaScript.
- Ejecutar aplicaciones PHP.
- Ejecutar aplicaciones Python con Flask.
- Instalar y administrar MariaDB.
- Conectar PHP con MariaDB.
- Crear formularios que permitan insertar y consultar datos.
- Configurar HTTPS.

# 2. ENTORNO DE TRABAJO

Trabajaremos con dos equipos:

**Linux Mint:** ordenador cliente desde el que abrimos las páginas web y nos conectamos por SSH.

**Ubuntu Server:** servidor donde instalamos Apache2, Python, PHP y MariaDB.

Datos de ejemplo:

| Elemento | Valor |
|---|---|
| Sistema cliente | Linux Mint |
| Sistema servidor | Ubuntu Server |
| Usuario SSH | josep |
| IP del servidor | 192.168.0.35 |
| Dominio principal | webtipos.local |
| Puerto HTTP | 80 |
| Puerto HTTPS | 443 |
| Directorio web | /var/www/webtipos |

Las direcciones IP deben adaptarse a la red utilizada.

## 2.1. Conectarnos por SSH

**Dónde:** terminal LOCAL de Linux Mint.

```bash
ssh josep@192.168.0.35
```

¿Qué hace?

Establece una conexión SSH con Ubuntu Server.

## 2.2. Configurar el archivo hosts de Linux Mint

**Dónde:** terminal LOCAL de Linux Mint, fuera de SSH.

```bash
sudo nano /etc/hosts
```

Añadimos:

```text
192.168.0.35 webtipos.local
192.168.0.35 www.webtipos.local
```

Guardamos con Ctrl + O, Enter y Ctrl + X.

¿Qué hace?

Relaciona los nombres de dominio con la dirección IP del servidor.

## 2.3. Comprobar la resolución del dominio

```bash
getent hosts webtipos.local
```

Resultado esperado:

```text
192.168.0.35 webtipos.local
```

# 3. INSTALAR Y COMPROBAR APACHE2

**Dónde:** Ubuntu Server mediante SSH.

## 3.1. Actualizar los repositorios

```bash
sudo apt update
```

Actualiza la información de los paquetes disponibles.

## 3.2. Instalar Apache2

```bash
sudo apt install apache2 -y
```

Instala el servidor web Apache.

## 3.3. Activar Apache

```bash
sudo systemctl enable --now apache2
```

Configura Apache para iniciarse automáticamente y lo arranca.

## 3.4. Comprobar el servicio

```bash
sudo systemctl status apache2 --no-pager
```

Resultado esperado:

```text
Active: active (running)
```

## 3.5. Comprobar la página predeterminada

Desde Linux Mint abrimos:

```text
http://192.168.0.35
```

Debe aparecer la página predeterminada de Apache2 Ubuntu, siempre que el sitio predeterminado siga habilitado.

# 4. CREAR UNA PÁGINA WEB NORMAL CON HTML

Una página estática utiliza archivos HTML, CSS, JavaScript e imágenes.

Apache entrega esos archivos al navegador sin ejecutar código de servidor.

## 4.1. Crear el directorio web

Dónde: Ubuntu Server.

```bash
sudo mkdir -p /var/www/webtipos
```

Crea la carpeta donde almacenaremos nuestra página.

## 4.2. Crear el archivo principal

```bash
sudo nano /var/www/webtipos/index.html
```

Contenido:

```html
<!DOCTYPE html>
<html lang="es">

<head>
    <meta charset="UTF-8">
    <title>Mi primera web</title>
</head>

<body>

    <h1>Mi primera página web</h1>

    <p>Esta página funciona mediante Apache2.</p>

</body>

</html>
```

Guardamos con Ctrl + O, Enter y Ctrl + X.

## 4.3. Crear el VirtualHost

```bash
sudo nano /etc/apache2/sites-available/webtipos.conf
```

Contenido:

```apache
<VirtualHost *:80>

    ServerName webtipos.local
    ServerAlias www.webtipos.local

    DocumentRoot /var/www/webtipos

    <Directory /var/www/webtipos>
        Options -Indexes
        AllowOverride None
        Require all granted
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/webtipos_error.log
    CustomLog ${APACHE_LOG_DIR}/webtipos_access.log combined

</VirtualHost>
```

Explicación:

- `VirtualHost`: define el sitio virtual.
- `ServerName`: establece el dominio principal.
- `ServerAlias`: establece nombres alternativos.
- `DocumentRoot`: indica dónde están los archivos.
- `Options -Indexes`: desactiva los listados de directorios.
- `Require all granted`: permite acceder al contenido.
- `ErrorLog`: guarda los errores.
- `CustomLog`: guarda los accesos.

## 4.4. Activar el sitio

```bash
sudo a2ensite webtipos.conf
```

Habilita el VirtualHost.

## 4.5. Validar la configuración

```bash
sudo apachectl configtest
```

Resultado esperado:

```text
Syntax OK
```

## 4.6. Recargar Apache

```bash
sudo systemctl reload apache2
```

## 4.7. Comprobar desde Linux Mint

Abrimos:

```text
http://webtipos.local
```

Resultado esperado:

Mi primera página web.

# 5. PÁGINA CON CSS Y JAVASCRIPT

HTML crea la estructura, CSS define su apariencia y JavaScript permite añadir comportamiento interactivo.

## 5.1. Crear una hoja de estilos CSS

Dónde: Ubuntu Server.

```bash
sudo nano /var/www/webtipos/estilos.css
```

Contenido:

```css
body {
    font-family: Arial, sans-serif;
    background-color: #eeeeee;
    text-align: center;
    padding: 40px;
}

h1 {
    color: blue;
}

p {
    color: black;
}
```

## 5.2. Crear la página HTML

```bash
sudo nano /var/www/webtipos/index.html
```

Contenido:

```html
<!DOCTYPE html>
<html lang="es">

<head>
    <meta charset="UTF-8">
    <title>Web con CSS y JavaScript</title>
    <link rel="stylesheet" href="estilos.css">
</head>

<body>

    <h1>Mi página web</h1>

    <p>Esta web utiliza HTML y CSS.</p>

    <button onclick="saludar()">Pulsa aquí</button>

    <script>
        function saludar() {
            alert("JavaScript funciona correctamente");
        }
    </script>

</body>

</html>
```

## 5.3. Comprobar la página

Desde Linux Mint:

```text
http://webtipos.local
```

¿Qué comprobamos?

- El HTML aparece correctamente.
- El CSS modifica la apariencia.
- El botón ejecuta JavaScript.

Importante:

JavaScript se ejecuta en el navegador del cliente, mientras que PHP y Python se ejecutan en el servidor.

# 6. CREAR UNA PÁGINA PROTEGIDA CON CONTRASEÑA

Utilizaremos autenticación básica de Apache mediante `htpasswd`.

## 6.1. Instalar Apache Utils

Dónde: Ubuntu Server.

```bash
sudo apt install apache2-utils -y
```

Instala herramientas adicionales, entre ellas `htpasswd`.

## 6.2. Crear una carpeta privada

```bash
sudo mkdir -p /var/www/webtipos/privado
```

## 6.3. Crear la página privada

```bash
sudo nano /var/www/webtipos/privado/index.html
```

Contenido:

```html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>Zona privada</title>
</head>

<body>

    <h1>Bienvenido a la zona privada</h1>

    <p>Solo pueden entrar usuarios autorizados.</p>

</body>
</html>
```

## 6.4. Crear un usuario y contraseña

```bash
sudo htpasswd -c /etc/apache2/.htpasswd-webtipos alumno
```

¿Qué hace?

Crea un archivo de contraseñas y añade el usuario `alumno`.

Introducimos una contraseña dos veces.

Importante:

- `-c`: crea el archivo.
- `alumno`: nombre del usuario.
- La contraseña no se muestra mientras la escribimos.

Para añadir otro usuario no debemos utilizar `-c`:

```bash
sudo htpasswd /etc/apache2/.htpasswd-webtipos alumno2
```

## 6.5. Configurar la autenticación

Abrimos:

```bash
sudo nano /etc/apache2/sites-available/webtipos.conf
```

Dentro de `<VirtualHost *:80>` añadimos:

```apache
<Directory /var/www/webtipos/privado>

    AuthType Basic
    AuthName "Zona privada"

    AuthUserFile /etc/apache2/.htpasswd-webtipos

    Require valid-user

</Directory>
```

Explicación:

- `AuthType Basic`: activa la autenticación básica.
- `AuthName`: define el nombre de la zona protegida.
- `AuthUserFile`: indica el archivo de usuarios.
- `Require valid-user`: permite entrar a usuarios válidos.

## 6.6. Validar y recargar

```bash
sudo apachectl configtest
```

Resultado esperado:

```text
Syntax OK
```

Después:

```bash
sudo systemctl reload apache2
```

## 6.7. Probar desde el navegador

En Linux Mint abrimos:

```text
http://webtipos.local/privado/
```

Debe solicitar usuario y contraseña.

Introducimos el usuario `alumno` y la contraseña elegida.

## 6.8. Comprobar sin contraseña

```bash
curl -I http://webtipos.local/privado/
```

Resultado esperado:

```text
HTTP/1.1 401 Unauthorized
```

## 6.9. Comprobar con contraseña

```bash
curl -u alumno -I http://webtipos.local/privado/
```

Introducimos la contraseña.

Resultado esperado:

```text
HTTP/1.1 200 OK
```

Importante: Basic Auth no cifra las credenciales por sí solo. Debemos utilizar HTTPS para protegerlas durante el transporte.

# 7. CREAR UNA PÁGINA PHP

PHP permite generar páginas dinámicas en el servidor.

## 7.1. Instalar PHP y el módulo de Apache

Dónde: Ubuntu Server.

```bash
sudo apt install php libapache2-mod-php -y
```

Instala PHP y el módulo necesario para ejecutarlo desde Apache.

## 7.2. Comprobar PHP

```bash
php -v
```

Muestra la versión instalada.

## 7.3. Crear el directorio PHP

```bash
sudo mkdir -p /var/www/webtipos/php
```

## 7.4. Crear una página PHP

```bash
sudo nano /var/www/webtipos/php/hola.php
```

Contenido:

```php
<?php

echo "<h1>PHP funciona correctamente</h1>";

echo "<p>Esta página se ejecuta en el servidor.</p>";

echo "<p>Fecha: " . date("d/m/Y H:i:s") . "</p>";

?>
```

## 7.5. Comprobar la sintaxis

```bash
php -l /var/www/webtipos/php/hola.php
```

Resultado esperado:

```text
No syntax errors detected
```

## 7.6. Reiniciar Apache

```bash
sudo systemctl restart apache2
```

## 7.7. Probar desde el navegador

```text
http://webtipos.local/php/hola.php
```

Debe aparecer el mensaje PHP y la fecha generada por el servidor.

# 8. CREAR UNA APLICACIÓN WEB CON PYTHON Y FLASK

Python permite crear aplicaciones web dinámicas.

Apache no ejecuta directamente cualquier archivo `.py`. Utilizaremos Flask y `mod_wsgi` para integrar la aplicación Python en Apache.

## 8.1. Instalar Python, Flask y mod_wsgi

Dónde: Ubuntu Server.

```bash
sudo apt update
```

Después:

```bash
sudo apt install python3 python3-flask libapache2-mod-wsgi-py3 -y
```

¿Qué instala?

- `python3`: intérprete de Python.
- `python3-flask`: framework de desarrollo web.
- `libapache2-mod-wsgi-py3`: módulo que permite ejecutar aplicaciones Python WSGI desde Apache.

El paquete de Ubuntu habilita automáticamente el módulo WSGI. También podemos comprobarlo con `a2enmod`.

```bash
sudo a2enmod wsgi
```

## 8.2. Crear el directorio de la aplicación

```bash
sudo mkdir -p /var/www/webtipos/flaskapp
```

## 8.3. Crear la aplicación Python

```bash
sudo nano /var/www/webtipos/flaskapp/app.py
```

Contenido:

```python
from flask import Flask

app = Flask(__name__)

@app.route("/")
def inicio():
    return """
    <h1>Aplicación Python funcionando</h1>
    <p>Apache está ejecutando Flask correctamente.</p>
    """

@app.route("/hola")
def hola():
    return "<h1>Hola desde Python</h1>"
```

## 8.4. Crear el archivo WSGI

```bash
sudo nano /var/www/webtipos/flaskapp/app.wsgi
```

Contenido:

```python
import sys

sys.path.insert(0, '/var/www/webtipos/flaskapp')

from app import app as application
```

¿Qué hace?

Permite que Apache cargue la aplicación Flask a través de WSGI.

El nombre `application` identifica la aplicación WSGI que Apache debe ejecutar.

## 8.5. Configurar los permisos de lectura

```bash
sudo chown -R root:www-data /var/www/webtipos/flaskapp
```

Después:

```bash
sudo find /var/www/webtipos/flaskapp -type d -exec chmod 755 {} \;
```

Y:

```bash
sudo find /var/www/webtipos/flaskapp -type f -exec chmod 644 {} \;
```

¿Qué hacen?

Permiten que Apache pueda leer los archivos de la aplicación.

## 8.6. Configurar Apache para Python

Abrimos el VirtualHost:

```bash
sudo nano /etc/apache2/sites-available/webtipos.conf
```

Dentro de `<VirtualHost *:80>` añadimos:

```apache
WSGIDaemonProcess webtipos-flask processes=2 threads=5 python-path=/var/www/webtipos/flaskapp

WSGIProcessGroup webtipos-flask

WSGIScriptAlias /python /var/www/webtipos/flaskapp/app.wsgi

<Directory /var/www/webtipos/flaskapp>
    Require all granted
</Directory>
```

¿Qué hacen?

- `WSGIDaemonProcess`: crea el proceso que ejecutará la aplicación.
- `WSGIProcessGroup`: asocia la aplicación con ese proceso.
- `WSGIScriptAlias`: relaciona una URL con el archivo WSGI.
- `Directory`: permite que Apache acceda al directorio.

## 8.7. Validar y reiniciar Apache

```bash
sudo apachectl configtest
```

Resultado esperado:

```text
Syntax OK
```

Después:

```bash
sudo systemctl restart apache2
```

Utilizamos `restart` para aplicar correctamente el cambio del módulo y la configuración WSGI.

## 8.8. Comprobar desde el navegador

Abrimos:

```text
http://webtipos.local/python/
```

Resultado esperado:

```text
Aplicación Python funcionando
Apache está ejecutando Flask correctamente.
```

También probamos:

```text
http://webtipos.local/python/hola
```

Resultado esperado:

```text
Hola desde Python
```

# 9. INSTALAR Y CONFIGURAR MARIADB

MariaDB es un sistema gestor de bases de datos relacional.

Permite almacenar la información de nuestras aplicaciones web.

## 9.1. Instalar MariaDB

Dónde: Ubuntu Server.

```bash
sudo apt update
```

Después:

```bash
sudo apt install mariadb-server -y
```

## 9.2. Activar el servicio

```bash
sudo systemctl enable --now mariadb
```

## 9.3. Comprobar que funciona

```bash
sudo systemctl status mariadb --no-pager
```

Resultado esperado:

```text
Active: active (running)
```

## 9.4. Entrar en MariaDB

```bash
sudo mariadb
```

Resultado esperado:

```text
MariaDB [(none)]>
```

## 9.5. Crear una base de datos

Dentro de MariaDB:

```sql
CREATE DATABASE webtipos_db
CHARACTER SET utf8mb4
COLLATE utf8mb4_unicode_ci;
```

¿Qué hace?

Crea una base de datos llamada `webtipos_db`.

## 9.6. Seleccionar la base de datos

```sql
USE webtipos_db;
```

## 9.7. Crear una tabla

```sql
CREATE TABLE mensajes (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    correo VARCHAR(120) NOT NULL,
    creado_en TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

Explicación:

- `id`: identificador único.
- `AUTO_INCREMENT`: genera identificadores automáticamente.
- `PRIMARY KEY`: define la clave primaria.
- `nombre`: almacena el nombre.
- `correo`: almacena el correo electrónico.
- `TIMESTAMP`: almacena la fecha y hora de creación.

## 9.8. Crear un usuario para la aplicación

```sql
CREATE USER 'webapp'@'localhost'
IDENTIFIED BY 'CAMBIA_ESTA_CONTRASENA';
```

Sustituimos el texto por una contraseña elegida para el laboratorio.

## 9.9. Asignar permisos

```sql
GRANT SELECT, INSERT ON webtipos_db.*
TO 'webapp'@'localhost';
```

¿Qué hace?

Permite que el usuario de la aplicación pueda consultar e insertar datos en todas las tablas de `webtipos_db`.

Solo recibe los permisos que necesita.

## 9.10. Comprobar los permisos

```sql
SHOW GRANTS FOR 'webapp'@'localhost';
```

Resultado esperado:

Debe aparecer una concesión que incluya SELECT e INSERT sobre `webtipos_db`.

## 9.11. Insertar datos de prueba

```sql
INSERT INTO mensajes (nombre, correo)
VALUES ('Ana', 'ana@example.com');
```

## 9.12. Consultar los registros

```sql
SELECT * FROM mensajes;
```

Debe aparecer Ana.

## 9.13. Salir de MariaDB

```sql
EXIT;
```

# 10. CONECTAR PHP CON MARIADB

En este apartado crearemos una aplicación web que utilice una base de datos real.

Necesitamos el conector `mysqli`.

## 10.1. Instalar el conector PHP

Dónde: Ubuntu Server.

```bash
sudo apt install php-mysql -y
```

## 10.2. Comprobar los módulos

```bash
php -m | grep -E 'mysqli|pdo_mysql'
```

Resultado esperado:

```text
mysqli
pdo_mysql
```

## 10.3. Reiniciar Apache

```bash
sudo systemctl restart apache2
```

## 10.4. Guardar las credenciales fuera del directorio web

Creamos un directorio para almacenar la configuración:

```bash
sudo mkdir -p /etc/webtipos
```

Asignamos propietario y grupo:

```bash
sudo chown root:www-data /etc/webtipos
```

Configuramos permisos:

```bash
sudo chmod 750 /etc/webtipos
```

Creamos el archivo:

```bash
sudo nano /etc/webtipos/db.php
```

Contenido:

```php
<?php

return [
    'host' => 'localhost',
    'database' => 'webtipos_db',
    'username' => 'webapp',
    'password' => 'CAMBIA_ESTA_CONTRASENA'
];
```

Sustituimos la contraseña por la que hemos elegido para `webapp`.

Guardamos el archivo.

Asignamos los permisos:

```bash
sudo chown root:www-data /etc/webtipos/db.php
sudo chmod 640 /etc/webtipos/db.php
```

¿Qué conseguimos?

Las credenciales quedan fuera de `/var/www`, por lo que no forman parte del contenido público de la web.

Apache puede leerlas porque pertenece al grupo `www-data`.

## 10.5. Crear el directorio de la aplicación

```bash
sudo mkdir -p /var/www/webtipos/db
```

## 10.6. Crear la página PHP conectada a MariaDB

```bash
sudo nano /var/www/webtipos/db/contactos.php
```

Contenido:

```php
<?php

mysqli_report(MYSQLI_REPORT_ERROR | MYSQLI_REPORT_STRICT);

$config = require '/etc/webtipos/db.php';

try {

    $conexion = new mysqli(
        $config['host'],
        $config['username'],
        $config['password'],
        $config['database']
    );

    $conexion->set_charset('utf8mb4');

} catch (Throwable $e) {

    error_log($e->getMessage());

    http_response_code(500);

    exit("No se pudo conectar con la base de datos.");

}

$mensaje = "";

if ($_SERVER["REQUEST_METHOD"] === "POST") {

    $nombre = trim($_POST["nombre"] ?? "");
    $correo = trim($_POST["correo"] ?? "");

    if ($nombre === "" || strlen($nombre) > 100) {

        $mensaje = "El nombre no es válido.";

    } elseif (!filter_var($correo, FILTER_VALIDATE_EMAIL)
        || strlen($correo) > 120) {

        $mensaje = "El correo no es válido.";

    } else {

        $consulta = $conexion->prepare(
            "INSERT INTO mensajes (nombre, correo) VALUES (?, ?)"
        );

        $consulta->bind_param("ss", $nombre, $correo);

        $consulta->execute();

        header("Location: contactos.php?ok=1");

        exit;

    }
}

$resultado = $conexion->query(
    "SELECT id, nombre, correo, creado_en
     FROM mensajes
     ORDER BY id DESC"
);

?>

<!DOCTYPE html>
<html lang="es">

<head>

    <meta charset="UTF-8">

    <title>Gestión de contactos</title>

</head>

<body>

    <h1>Registro de contactos</h1>

    <?php if (isset($_GET["ok"])): ?>

        <p>Usuario insertado correctamente.</p>

    <?php endif; ?>

    <p>
        <?= htmlspecialchars($mensaje, ENT_QUOTES, 'UTF-8') ?>
    </p>

    <h2>Nuevo contacto</h2>

    <form method="POST">

        <label>Nombre:</label>

        <input type="text"
               name="nombre"
               maxlength="100"
               required>

        <br><br>

        <label>Correo:</label>

        <input type="email"
               name="correo"
               maxlength="120"
               required>

        <br><br>

        <button type="submit">Guardar</button>

    </form>

    <h2>Contactos registrados</h2>

    <ul>

        <?php while ($fila = $resultado->fetch_assoc()): ?>

            <li>

                <?= htmlspecialchars($fila["nombre"], ENT_QUOTES, 'UTF-8') ?>

                -

                <?= htmlspecialchars($fila["correo"], ENT_QUOTES, 'UTF-8') ?>

            </li>

        <?php endwhile; ?>

    </ul>

</body>

</html>

<?php

$conexion->close();

?>
```

¿Qué hace?

- Carga las credenciales de MariaDB.
- Se conecta mediante `mysqli`.
- Recibe los datos del formulario.
- Comprueba que el nombre y el correo son válidos.
- Inserta los registros con consultas preparadas.
- Consulta los registros de la tabla.
- Muestra los datos en la página web.

Las consultas preparadas permiten asociar los datos mediante parámetros en vez de concatenarlos directamente en SQL.

## 10.7. Comprobar la sintaxis

```bash
php -l /var/www/webtipos/db/contactos.php
```

Resultado esperado:

```text
No syntax errors detected
```

## 10.8. Probar la aplicación

Desde Linux Mint abrimos:

```text
http://webtipos.local/db/contactos.php
```

Aparecerá un formulario para introducir nombre y correo.

Introducimos datos de prueba:

```text
Nombre: Carlos
Correo: carlos@example.com
```

Pulsamos Guardar.

Resultado esperado:

```text
Usuario insertado correctamente.
```

La página mostrará también los contactos almacenados en MariaDB.

Esto demuestra que PHP está conectado correctamente con la base de datos.

---

# 11. CONFIGURAR HTTPS

HTTPS cifra la comunicación entre el cliente y el servidor utilizando TLS.

En esta práctica utilizaremos un certificado autofirmado.

## 11.1. Habilitar SSL

Dónde: Ubuntu Server.

```bash
sudo a2enmod ssl
```

## 11.2. Crear el certificado

```bash
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/ssl/private/webtipos.local.key -out /etc/ssl/certs/webtipos.local.crt -subj "/CN=webtipos.local" -addext "subjectAltName=DNS:webtipos.local,DNS:www.webtipos.local"
```

¿Qué hace?

Genera un certificado autofirmado y su clave privada.

## 11.3. Proteger la clave privada

```bash
sudo chmod 600 /etc/ssl/private/webtipos.local.key
```

## 11.4. Crear el VirtualHost HTTPS

```bash
sudo nano /etc/apache2/sites-available/webtipos-ssl.conf
```

Contenido:

```apache
<VirtualHost *:443>

    ServerName webtipos.local
    ServerAlias www.webtipos.local

    DocumentRoot /var/www/webtipos

    SSLEngine on

    SSLCertificateFile /etc/ssl/certs/webtipos.local.crt

    SSLCertificateKeyFile /etc/ssl/private/webtipos.local.key

    <Directory /var/www/webtipos>
        Options -Indexes
        Require all granted
    </Directory>

    <Directory /var/www/webtipos/privado>

        AuthType Basic
        AuthName "Zona privada"

        AuthUserFile /etc/apache2/.htpasswd-webtipos

        Require valid-user

    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/webtipos_ssl_error.log

    CustomLog ${APACHE_LOG_DIR}/webtipos_ssl_access.log combined

</VirtualHost>
```

## 11.5. Activar el sitio HTTPS

```bash
sudo a2ensite webtipos-ssl.conf
```

## 11.6. Validar la configuración

```bash
sudo apachectl configtest
```

Resultado esperado:

```text
Syntax OK
```

## 11.7. Recargar Apache

```bash
sudo systemctl reload apache2
```

## 11.8. Probar HTTPS

Desde Linux Mint:

```text
https://webtipos.local
```

El navegador puede mostrar una advertencia porque utilizamos un certificado autofirmado.

Esto es normal en el laboratorio: el certificado no está emitido por una autoridad certificadora reconocida.

Para comprobar HTTPS desde la terminal:

```bash
curl -k -I https://webtipos.local
```

El parámetro `-k` permite aceptar el certificado autofirmado durante esta prueba.

---

# 12. TIPOS DE PÁGINAS Y DIFERENCIAS

| Tipo de página | Tecnología | Dónde se ejecuta |
|---|---|---|
| Página normal | HTML | Navegador |
| Diseño web | CSS | Navegador |
| Interactividad | JavaScript | Navegador |
| Página protegida | Apache Basic Auth | Servidor |
| Página dinámica | PHP | Servidor |
| Aplicación Python | Flask + WSGI | Servidor |
| Página con base de datos | PHP + MariaDB | Servidor |
| Página cifrada | HTTPS/TLS | Comunicación cliente-servidor |

**Importante:**

- Apache sirve páginas HTML.
- Apache utiliza módulos para ejecutar PHP.
- Apache puede integrar aplicaciones Python mediante WSGI.
- MariaDB almacena los datos.
- PHP y Python pueden conectarse con MariaDB mediante sus respectivos conectores.
- HTTPS protege las comunicaciones.

# 13. ERRORES HABITUALES Y SOLUCIONES

## 13.1. Apache no funciona

Comando:

```bash
sudo systemctl status apache2 --no-pager
```

Comprueba el estado del servicio.

Si está detenido:

```bash
sudo systemctl start apache2
```

## 13.2. Error de sintaxis en Apache

Comando:

```bash
sudo apachectl configtest
```

Busca errores de configuración.

Resultado correcto:

```text
Syntax OK
```

## 13.3. Error 404 Not Found

Significa que no se encuentra el archivo solicitado en la ruta o el sitio seleccionado.

Comprobamos:

```bash
ls -l /var/www/webtipos/
```

Y probamos directamente:

```bash
curl -i -H "Host: webtipos.local" http://localhost/
```

## 13.4. Error 403 Forbidden

Significa que Apache no tiene permiso para acceder al recurso o que una regla deniega el acceso.

Comprobamos:

```bash
namei -l /var/www/webtipos/index.html
```

También revisamos el propietario, permisos y directivas `<Directory>`.

## 13.5. Error 401 Unauthorized

Significa que la zona está protegida y necesitamos identificarnos.

Comprobamos que exista el archivo:

```bash
sudo ls -l /etc/apache2/.htpasswd-webtipos
```

Podemos restablecer la contraseña de un usuario:

```bash
sudo htpasswd /etc/apache2/.htpasswd-webtipos alumno
```

## 13.6. PHP no funciona

Comprobamos la versión:

```bash
php -v
```

Comprobamos los módulos:

```bash
php -m
```

Comprobamos la sintaxis:

```bash
php -l /var/www/webtipos/php/hola.php
```

Reiniciamos Apache:

```bash
sudo systemctl restart apache2
```

## 13.7. Error de Python o Flask

Comprobamos los paquetes:

```bash
dpkg -l | grep -E 'flask|mod-wsgi'
```

Comprobamos si WSGI está cargado:

```bash
sudo apache2ctl -M | grep wsgi
```

Consultamos el registro de Apache:

```bash
sudo tail -n 50 /var/log/apache2/error.log
```

## 13.8. Error de conexión con MariaDB

Comprobamos el servicio:

```bash
sudo systemctl status mariadb --no-pager
```

Comprobamos el usuario:

```bash
sudo mariadb
```

Dentro de MariaDB:

```sql
SHOW GRANTS FOR 'webapp'@'localhost';
```

Comprobamos el conector PHP:

```bash
php -m | grep mysqli
```

## 13.9. Error 500 Internal Server Error

Puede producirse por un problema en PHP, Python o la configuración de Apache.

Consultamos:

```bash
sudo tail -n 50 /var/log/apache2/error.log
```

Revisamos también la sintaxis de PHP:

```bash
php -l /var/www/webtipos/db/contactos.php
```

## 13.10. Error de certificado HTTPS

El navegador puede mostrar una advertencia debido al certificado autofirmado.

Comprobamos la conexión:

```bash
curl -k -I https://webtipos.local
```

Para un sitio público necesitamos un certificado emitido por una autoridad certificadora de confianza.

---

# 14. COMPROBACIÓN FINAL

Antes de dar por terminada la práctica debemos comprobar:

- [ ] Apache2 está instalado y funcionando.
- [ ] El dominio webtipos.local resuelve correctamente en Linux Mint.
- [ ] La página HTML normal funciona.
- [ ] El CSS modifica la apariencia.
- [ ] JavaScript ejecuta las funciones.
- [ ] El VirtualHost está habilitado.
- [ ] El alias www.webtipos.local funciona.
- [ ] La zona privada solicita contraseña.
- [ ] La página PHP funciona.
- [ ] Python y Flask están instalados.
- [ ] Apache ejecuta la aplicación Flask mediante WSGI.
- [ ] MariaDB está activo.
- [ ] La base de datos está creada.
- [ ] La tabla mensajes existe.
- [ ] El usuario de aplicación tiene los permisos necesarios.
- [ ] PHP se conecta con MariaDB.
- [ ] El formulario inserta registros.
- [ ] Los registros aparecen en la página.
- [ ] HTTPS funciona con el certificado de laboratorio.

---

# 15. RESUMEN DE COMANDOS IMPORTANTES

| Comando | Función |
|---|---|
| `sudo apt update` | Actualiza los repositorios |
| `sudo apt install apache2 -y` | Instala Apache |
| `sudo systemctl status apache2` | Comprueba Apache |
| `sudo mkdir -p` | Crea directorios |
| `sudo nano archivo` | Edita archivos |
| `sudo a2ensite` | Habilita VirtualHosts |
| `sudo a2dissite` | Deshabilita VirtualHosts |
| `sudo a2enmod` | Habilita módulos |
| `sudo apachectl configtest` | Valida Apache |
| `sudo systemctl reload apache2` | Recarga Apache |
| `sudo htpasswd` | Crea usuarios para zonas privadas |
| `php -v` | Muestra la versión de PHP |
| `php -m` | Muestra los módulos PHP |
| `php -l archivo.php` | Comprueba la sintaxis PHP |
| `python3 --version` | Muestra la versión de Python |
| `sudo apt install python3-flask` | Instala Flask |
| `sudo apt install libapache2-mod-wsgi-py3` | Instala WSGI |
| `sudo apt install mariadb-server` | Instala MariaDB |
| `sudo mariadb` | Entra como administrador |
| `SHOW DATABASES;` | Muestra bases de datos |
| `CREATE DATABASE` | Crea una base de datos |
| `CREATE TABLE` | Crea una tabla |
| `INSERT INTO` | Inserta registros |
| `SELECT` | Consulta registros |
| `UPDATE` | Modifica registros |
| `DELETE` | Elimina registros |
| `GRANT` | Asigna permisos |
| `SHOW GRANTS` | Muestra permisos |
| `curl -I` | Consulta cabeceras HTTP |
| `curl -H "Host:..."` | Prueba un VirtualHost |

---

# 16. CONCLUSIÓN

En este manual hemos aprendido a crear diferentes tipos de páginas web utilizando Apache2.

Hemos trabajado con páginas HTML, CSS y JavaScript, directorios protegidos mediante autenticación, aplicaciones PHP y aplicaciones Python desarrolladas con Flask.

También hemos aprendido a instalar y administrar MariaDB, crear bases de datos y usuarios, asignar permisos y conectar nuestras aplicaciones PHP con el sistema gestor de bases de datos.

Finalmente, hemos configurado HTTPS mediante un certificado autofirmado y realizado las comprobaciones necesarias para verificar que cada aplicación funciona correctamente.

Con este manual disponemos de una guía para construir diferentes tipos de aplicaciones web en Ubuntu Server utilizando Apache2.
