# GUÍA PRÁCTICA – CREACIÓN DE PÁGINAS WEB CON APACHE2, PHP Y MARIADB

## 1. ENTORNO DE TRABAJO

Partimos de nuestro servidor Ubuntu Server, donde ya tenemos instalado y configurado Apache2, PHP y MariaDB.

| Elemento | Valor |
|---|---|
| Cliente | Linux Mint |
| Servidor | Ubuntu Server |
| Usuario SSH | josep |
| IP del servidor | 192.168.0.35 |
| Dominio | sitio1.local |
| Directorio web | /var/www/sitio1 |
| Base de datos | practica04 |
| Tabla | usuarios |
| Usuario MariaDB | phpuser |

Nos conectamos desde Linux Mint:

```bash
ssh josep@192.168.0.35
```

Los siguientes comandos de creación y configuración se ejecutan en Ubuntu Server mediante SSH.

Para abrir las páginas utilizaremos el navegador de Linux Mint.

---

# 2. PÁGINA WEB NORMAL CON HTML

Una página HTML normal es una página estática que Apache entrega directamente al navegador.

## 2.1. Crear la carpeta

```bash
sudo mkdir -p /var/www/sitio1/normal
```

Crea el directorio donde guardaremos nuestra página.

## 2.2. Crear el archivo index.html

```bash
sudo nano /var/www/sitio1/normal/index.html
```

Contenido:

```html
<!DOCTYPE html>
<html lang="es">

<head>
    <meta charset="UTF-8">
    <title>Mi primera página</title>
</head>

<body>

    <h1>Mi primera página web</h1>

    <p>Esta página funciona mediante Apache2.</p>

</body>

</html>
```

Guardamos con Ctrl + O, Enter y Ctrl + X.

## 2.3. Comprobar la página

Desde Linux Mint abrimos:

```text
http://sitio1.local/normal/
```

Resultado esperado:

Aparece el título «Mi primera página web» y el párrafo.

**¿Qué hemos aprendido?**

HTML permite crear la estructura y el contenido de una página web.

---

# 3. PÁGINA WEB CON HTML, CSS Y JAVASCRIPT

Este tipo de página utiliza tres tecnologías:

- HTML: estructura.
- CSS: diseño y apariencia.
- JavaScript: interactividad.

## 3.1. Crear el directorio

```bash
sudo mkdir -p /var/www/sitio1/webcompleta
```

## 3.2. Crear el archivo HTML

```bash
sudo nano /var/www/sitio1/webcompleta/index.html
```

Contenido:

```html
<!DOCTYPE html>
<html lang="es">

<head>

    <meta charset="UTF-8">
    <title>Web completa</title>

    <link rel="stylesheet" href="estilos.css">

</head>

<body>

    <h1>Mi página web</h1>

    <p>Esta página utiliza HTML, CSS y JavaScript.</p>

    <button onclick="saludar()">Pulsa aquí</button>

    <script src="funciones.js"></script>

</body>

</html>
```

## 3.3. Crear el archivo CSS

```bash
sudo nano /var/www/sitio1/webcompleta/estilos.css
```

Contenido:

```css
body {
    font-family: Arial, sans-serif;
    background-color: lightgray;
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

¿Qué hace?

Cambia la apariencia de la página: colores, tipografía, alineación y márgenes.

## 3.4. Crear el archivo JavaScript

```bash
sudo nano /var/www/sitio1/webcompleta/funciones.js
```

Contenido:

```javascript
function saludar() {
    alert("JavaScript funciona correctamente");
}
```

¿Qué hace?

Crea una función que muestra un mensaje cuando pulsamos el botón.

## 3.5. Comprobar la página

Desde Linux Mint:

```text
http://sitio1.local/webcompleta/
```

Resultado esperado:

- Página con fondo gris.
- Título azul.
- Botón que muestra un mensaje al pulsarlo.

**¿Qué hemos aprendido?**

HTML, CSS y JavaScript trabajan juntos para crear una página web completa e interactiva.

---

# 4. PÁGINA PROTEGIDA CON CONTRASEÑA

Apache permite proteger una carpeta para que solamente puedan acceder los usuarios autorizados.

Utilizaremos autenticación Basic mediante el archivo `.htpasswd`.

## 4.1. Crear el directorio privado

```bash
sudo mkdir -p /var/www/sitio1/privado
```

## 4.2. Crear la página privada

```bash
sudo nano /var/www/sitio1/privado/index.html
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

## 4.3. Crear un usuario y contraseña

Si todavía no existe el archivo de contraseñas:

```bash
sudo htpasswd -c /etc/apache2/.htpasswd alumno
```

¿Qué hace?

Crea un usuario llamado `alumno` y solicita una contraseña.

Si el archivo ya existe y queremos añadir otro usuario:

```bash
sudo htpasswd /etc/apache2/.htpasswd alumno2
```

No utilizamos `-c` al añadir usuarios porque podríamos sobrescribir el archivo existente.

## 4.4. Configurar Apache

Abrimos el archivo:

```bash
sudo nano /etc/apache2/sites-available/sitio1.conf
```

Dentro de `<VirtualHost *:80>` añadimos:

```apache
<Directory /var/www/sitio1/privado>

    AuthType Basic

    AuthName "Zona privada"

    AuthUserFile /etc/apache2/.htpasswd

    Require valid-user

</Directory>
```

Explicación:

- `AuthType Basic`: activa la autenticación básica.
- `AuthName`: identifica la zona protegida.
- `AuthUserFile`: indica el archivo de usuarios.
- `Require valid-user`: exige un usuario autorizado.

## 4.5. Validar y aplicar los cambios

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

## 4.6. Comprobar desde el navegador

Abrimos:

```text
http://sitio1.local/privado/
```

El navegador solicitará usuario y contraseña.

Introducimos:

- Usuario: `alumno`.
- Contraseña: la que hemos creado.

Si son correctos, aparece la página privada.

## 4.7. Comprobar mediante curl

Sin contraseña:

```bash
curl -I http://sitio1.local/privado/
```

Resultado esperado:

```text
HTTP/1.1 401 Unauthorized
```

Con contraseña:

```bash
curl -u alumno -I http://sitio1.local/privado/
```

Resultado esperado:

```text
HTTP/1.1 200 OK
```

Importante: la autenticación Basic debe utilizarse mediante HTTPS para proteger las credenciales durante el transporte.

---

# 5. PÁGINA DINÁMICA CON PHP

PHP permite crear páginas cuyo contenido se genera en el servidor.

Apache ejecuta el código PHP y envía el resultado al navegador.

## 5.1. Crear el directorio PHP

```bash
sudo mkdir -p /var/www/sitio1/php
```

## 5.2. Crear una página PHP

```bash
sudo nano /var/www/sitio1/php/hola.php
```

Contenido:

```php
<?php

echo "<h1>PHP funciona correctamente</h1>";

echo "<p>Esta página se ejecuta en el servidor.</p>";

echo "<p>Fecha: " . date("d/m/Y H:i:s") . "</p>";

?>
```

Explicación:

- `<?php`: inicia el código PHP.
- `echo`: muestra información.
- `date()`: obtiene la fecha y hora del servidor.
- `?>`: cierra el bloque PHP.

## 5.3. Comprobar la sintaxis

```bash
php -l /var/www/sitio1/php/hola.php
```

Resultado esperado:

```text
No syntax errors detected
```

## 5.4. Abrir la página

Desde Linux Mint:

```text
http://sitio1.local/php/hola.php
```

Resultado esperado:

Aparecen el mensaje y la fecha generados por PHP.

**¿Qué hemos aprendido?**

PHP se ejecuta en el servidor, no en el navegador. El navegador recibe el resultado generado por el código.

---

# 6. PÁGINA PHP CONECTADA A MARIADB

Este es el tipo de página que hemos trabajado en nuestra práctica 04.

Utilizaremos:

- PHP para ejecutar el código.
- MariaDB para almacenar los datos.
- MySQLi para conectar PHP con la base de datos.

Datos que ya tenemos:

| Elemento | Valor |
|---|---|
| Base de datos | practica04 |
| Tabla | usuarios |
| Usuario | phpuser |
| Columnas | id, nombre, correo |

## 6.1. Crear el directorio

```bash
sudo mkdir -p /var/www/sitio1/basedatos
```

## 6.2. Crear la página de consulta

```bash
sudo nano /var/www/sitio1/basedatos/consultar.php
```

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
    die("Error de conexión con MariaDB.");
}

$conexion->set_charset("utf8mb4");

$resultado = $conexion->query(
    "SELECT * FROM usuarios"
);

?>

<!DOCTYPE html>
<html lang="es">

<head>
    <meta charset="UTF-8">
    <title>Usuarios registrados</title>
</head>

<body>

    <h1>Usuarios registrados</h1>

    <?php while ($fila = $resultado->fetch_assoc()): ?>

        <p>
            <?= htmlspecialchars($fila["nombre"], ENT_QUOTES, "UTF-8") ?>
            -
            <?= htmlspecialchars($fila["correo"], ENT_QUOTES, "UTF-8") ?>
        </p>

    <?php endwhile; ?>

</body>

</html>

<?php

$conexion->close();

?>
```

Sustituimos `TU_CONTRASEÑA` por la contraseña elegida para `phpuser`.

Explicación:

- `new mysqli()`: establece la conexión.
- `localhost`: indica dónde está MariaDB.
- `phpuser`: usuario de conexión.
- `practica04`: base de datos.
- `query()`: ejecuta una consulta SQL.
- `SELECT * FROM usuarios`: consulta todos los registros.
- `fetch_assoc()`: recupera los registros.
- `htmlspecialchars()`: evita interpretar como HTML los datos mostrados.
- `close()`: cierra la conexión.

## 6.3. Comprobar la sintaxis

```bash
php -l /var/www/sitio1/basedatos/consultar.php
```

Resultado esperado:

```text
No syntax errors detected
```

## 6.4. Comprobar desde el navegador

```text
http://sitio1.local/basedatos/consultar.php
```

Resultado esperado:

Aparecen los usuarios almacenados en la tabla `usuarios`.

---

# 7. FORMULARIO PHP PARA INSERTAR USUARIOS EN MARIADB

Este tipo de página permite añadir registros a la base de datos utilizando un formulario web.

## 7.1. Crear el archivo insertar.php

```bash
sudo nano /var/www/sitio1/basedatos/insertar.php
```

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
    die("Error de conexión con MariaDB.");
}

$conexion->set_charset("utf8mb4");

$mensaje = "";

if ($_SERVER["REQUEST_METHOD"] === "POST") {

    $nombre = trim($_POST["nombre"] ?? "");
    $correo = trim($_POST["correo"] ?? "");

    if ($nombre === "" || $correo === "") {

        $mensaje = "Debes completar todos los campos.";

    } elseif (
        !filter_var($correo, FILTER_VALIDATE_EMAIL)
        || strlen($nombre) > 100
        || strlen($correo) > 100
    ) {

        $mensaje = "Los datos introducidos no son válidos.";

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
    <title>Registro de usuarios</title>
</head>

<body>

    <h1>Registro de usuarios</h1>

    <p>
        <?= htmlspecialchars($mensaje, ENT_QUOTES, "UTF-8") ?>
    </p>

    <form method="POST">

        <label>Nombre:</label>

        <input type="text"
               name="nombre"
               maxlength="100"
               required>

        <br><br>

        <label>Correo electrónico:</label>

        <input type="email"
               name="correo"
               maxlength="100"
               required>

        <br><br>

        <button type="submit">Guardar usuario</button>

    </form>

</body>
</html>

<?php

$conexion->close();

?>
```

Sustituimos `TU_CONTRASEÑA` por la contraseña de `phpuser`.

## 7.2. ¿Qué hace este formulario?

- Muestra dos campos.
- Recibe el nombre y el correo.
- Comprueba que los campos estén completos.
- Valida el correo.
- Prepara una consulta SQL.
- Inserta los datos en MariaDB.
- Muestra un mensaje de confirmación.

Las consultas preparadas utilizan `prepare()` y `bind_param()` para asociar los datos a la instrucción SQL.

## 7.3. Comprobar la sintaxis

```bash
php -l /var/www/sitio1/basedatos/insertar.php
```

Resultado esperado:

```text
No syntax errors detected
```

## 7.4. Abrir el formulario

Desde Linux Mint:

```text
http://sitio1.local/basedatos/insertar.php
```

Introducimos un nombre y un correo y pulsamos Guardar usuario.

Resultado esperado:

```text
Usuario insertado correctamente.
```

## 7.5. Comprobar que se ha guardado

Dónde: Ubuntu Server.

```bash
mariadb -u phpuser -p practica04
```

Introducimos la contraseña.

Dentro de MariaDB:

```sql
SELECT * FROM usuarios;
```

El usuario recién creado debe aparecer en la tabla.

---

# 8. RESUMEN DE LOS TIPOS DE PÁGINAS

| Tipo de página | Tecnología | Qué permite hacer |
|---|---|---|
| Página normal | HTML | Mostrar contenido |
| Página con diseño | HTML + CSS | Modificar la apariencia |
| Página interactiva | JavaScript | Ejecutar acciones en el navegador |
| Página protegida | Apache Basic Auth | Solicitar usuario y contraseña |
| Página dinámica | PHP | Generar contenido desde el servidor |
| Página con base de datos | PHP + MariaDB | Consultar información |
| Formulario web | PHP + MariaDB | Insertar información |

# 9. ERRORES HABITUALES Y SOLUCIONES

## 9.1. Error 404 Not Found

Significa que Apache no encuentra el archivo solicitado.

Comprobamos:

```bash
ls -l /var/www/sitio1/
```

Podemos realizar una prueba:

```bash
curl -i -H "Host: sitio1.local" http://localhost/ruta/
```

## 9.2. Error 403 Forbidden

Significa que Apache no tiene permiso para acceder al recurso o que una regla de acceso lo impide.

Comprobamos:

```bash
namei -l /var/www/sitio1/
```

## 9.3. Error 401 Unauthorized

Significa que intentamos entrar en una carpeta protegida sin credenciales válidas.

Podemos comprobar el usuario:

```bash
sudo htpasswd -v /etc/apache2/.htpasswd alumno
```

## 9.4. Error 500 Internal Server Error

Puede producirse por un problema en PHP o en la configuración de Apache.

Consultamos:

```bash
sudo tail -n 50 /var/log/apache2/error.log
```

Comprobamos también la sintaxis PHP:

```bash
php -l /var/www/sitio1/basedatos/consultar.php
```

## 9.5. PHP no puede conectarse a MariaDB

Comprobamos el conector:

```bash
php -m | grep mysqli
```

Comprobamos los permisos del usuario:

Dentro de MariaDB:

```sql
SHOW GRANTS FOR 'phpuser'@'localhost';
```

## 9.6. Linux Mint no reconoce sitio1.local

Comprobamos:

```bash
getent hosts sitio1.local
```

Si no aparece la IP esperada, revisamos:

```bash
sudo nano /etc/hosts
```

Debe existir:

```text
192.168.0.35 sitio1.local
```

# 10. COMPROBACIÓN FINAL

- [ ] Página HTML normal creada.
- [ ] Página con CSS y JavaScript funcionando.
- [ ] VirtualHost y alias funcionando.
- [ ] Página protegida con contraseña.
- [ ] Página PHP ejecutándose.
- [ ] Página PHP consultando MariaDB.
- [ ] Formulario PHP insertando registros.
- [ ] Registros comprobados en MariaDB.
- [ ] Archivos PHP sin errores de sintaxis.

# 11. CONCLUSIÓN

En esta guía hemos aprendido a crear los diferentes tipos de páginas web que hemos trabajado en nuestras prácticas con Apache2.

Hemos creado páginas estáticas con HTML, páginas con CSS y JavaScript, zonas protegidas con contraseña, páginas dinámicas con PHP y aplicaciones conectadas a MariaDB.

También hemos aprendido a organizar los archivos dentro del directorio web, utilizar las configuraciones existentes de Apache y comprobar el funcionamiento desde Linux Mint.

Esta guía nos permite repetir los procedimientos de creación de páginas web utilizando las tecnologías que hemos estudiado.
