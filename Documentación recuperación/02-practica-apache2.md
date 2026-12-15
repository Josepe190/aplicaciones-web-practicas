# PRÁCTICA 02 – INSTALACIÓN Y CONFIGURACIÓN DE APACHE2

## 1. Objetivo de la práctica

Instalar, configurar y administrar un servidor web Apache2 en Ubuntu Server, accediendo a él desde Linux Mint.

Durante esta práctica aprenderemos a:

- Instalar y comprobar Apache2.
- Conocer la estructura de directorios de Apache.
- Crear y configurar VirtualHosts.
- Alojar diferentes páginas web en un mismo servidor.
- Configurar medidas básicas de seguridad.
- Proteger directorios mediante usuario y contraseña.
- Instalar y configurar PHP.
- Crear páginas web con JavaScript.
- Gestionar módulos de Apache.
- Configurar HTTPS mediante un certificado autofirmado.

## 2. Identificar dónde ejecutamos los comandos

En esta práctica trabajamos con dos máquinas.

**Linux Mint:** es nuestro ordenador cliente. Desde aquí utilizamos el navegador, comprobamos las páginas y establecemos conexiones SSH.

**Ubuntu Server:** es nuestro servidor. Aquí instalamos Apache2, configuramos los sitios virtuales, gestionamos la seguridad y creamos los certificados.

### Conectarnos desde Linux Mint

Abrimos la terminal de Linux Mint.

Comando:

```bash
ssh josep@192.168.0.35
```

**¿Qué hace?**

Establece una conexión SSH desde Linux Mint hacia Ubuntu Server.

Una vez conectados veremos algo parecido a:

```text
josep@ubuntuserverpracticarexamen:~$
```

A partir de ese momento, los comandos que ejecutemos se realizarán en Ubuntu Server.

Para cerrar la conexión utilizamos:

```bash
exit
```

**¿Qué hace?**

Cierra la sesión SSH y devuelve el control a la terminal local de Linux Mint.

---

# APARTADO 1. FUNDAMENTOS Y COMPROBACIONES DNS

## 3. Comprobar la resolución DNS

La resolución DNS permite traducir nombres de dominio en direcciones IP.

En nuestra práctica intentamos realizar una consulta externa:

Dónde: Ubuntu Server.

Comando:

```bash
nslookup example.com 1.1.1.1
```

**¿Qué hace?**

Consulta al servidor DNS de Cloudflare (1.1.1.1) para obtener la dirección IP correspondiente a `example.com`.

**Incidencia encontrada:**

El resultado fue:

```text
server can't find example.com: REFUSED
```

También realizamos la consulta desde Windows y obtuvimos `Query refused`.

La incidencia quedó pendiente porque el servidor DNS rechazaba las consultas. Esto no impidió continuar con la configuración local de Apache.

---

# APARTADO 2. INSTALACIÓN DEL SERVIDOR APACHE2

## 4. Instalar Apache2

Dónde: terminal SSH de Ubuntu Server.

Comando:

```bash
sudo apt update
```

**¿Qué hace?**

Actualiza la lista de paquetes disponibles en los repositorios configurados del sistema.

Comando:

```bash
sudo apt install apache2 -y
```

**¿Qué hace?**

Instala Apache2, el servidor web que permite publicar páginas y atender peticiones HTTP.

El parámetro `-y` acepta automáticamente las confirmaciones.

## 5. Activar Apache2

Comando:

```bash
sudo systemctl enable --now apache2
```

**¿Qué hace?**

Activa el inicio automático de Apache2 y arranca el servicio inmediatamente.

## 6. Comprobar el estado de Apache2

Comando:

```bash
sudo systemctl status apache2
```

**¿Qué hace?**

Muestra información sobre el estado del servicio.

Resultado esperado:

```text
Active: active (running)
```

Esto significa que Apache2 está funcionando correctamente.

Para salir de la pantalla pulsamos `q`.

## 7. Comprobar Apache desde Linux Mint

Abrimos el navegador de Linux Mint y escribimos:

```text
http://192.168.0.35
```

**¿Qué comprobamos?**

Verificamos que el servidor web responde desde otro equipo de la red.

Resultado esperado:

Aparece la página predeterminada de Apache2 Ubuntu.

---

# APARTADO 3. ESTRUCTURA Y COMANDOS DE GESTIÓN

## 8. Conocer los directorios principales de Apache

Apache guarda sus configuraciones, páginas web y registros en diferentes directorios.

Las rutas principales son:

| Directorio o archivo | Función |
|---|---|
| `/etc/apache2/apache2.conf` | Configuración principal |
| `/etc/apache2/sites-available/` | Sitios virtuales disponibles |
| `/etc/apache2/sites-enabled/` | Sitios virtuales habilitados |
| `/etc/apache2/mods-available/` | Módulos disponibles |
| `/etc/apache2/mods-enabled/` | Módulos habilitados |
| `/var/www/html/` | Directorio web predeterminado |
| `/var/log/apache2/` | Registros de Apache |

## 9. Comprobar que existen los directorios

Comando:

```bash
ls -ld /etc/apache2/apache2.conf /etc/apache2/sites-available /etc/apache2/sites-enabled /etc/apache2/mods-available /etc/apache2/mods-enabled /var/www/html /var/log/apache2
```

**¿Qué hace?**

Comprueba que existen los principales archivos y directorios de Apache y muestra sus permisos y propietarios.

## 10. Validar la configuración

Comando:

```bash
sudo apachectl configtest
```

**¿Qué hace?**

Comprueba que los archivos de configuración de Apache no contienen errores de sintaxis.

Resultado esperado:

```text
Syntax OK
```

## 11. Recargar Apache

Comando:

```bash
sudo systemctl reload apache2
```

**¿Qué hace?**

Recarga la configuración de Apache sin detener completamente el servicio.

## 12. Consultar los módulos cargados

Comando:

```bash
sudo apache2ctl -M
```

**¿Qué hace?**

Muestra los módulos que Apache tiene cargados actualmente.

---

# APARTADO 4. CREACIÓN DEL PRIMER VIRTUALHOST

## 13. ¿Qué es un VirtualHost?

Un VirtualHost permite alojar diferentes sitios web en un mismo servidor.

Cada sitio puede tener su propio nombre y directorio de documentos.

En nuestra práctica crearemos:

```text
sitio1.local
sitio2.local
```

Ambos utilizarán la misma dirección IP, pero mostrarán páginas diferentes.

## 14. Crear el archivo de configuración del primer sitio

Dónde: Ubuntu Server.

Comando:

```bash
sudo cp /etc/apache2/sites-available/000-default.conf /etc/apache2/sites-available/sitio1.conf
```

**¿Qué hace?**

Copia la configuración predeterminada de Apache y crea un nuevo archivo llamado `sitio1.conf`.

## 15. Crear el directorio web

Comando:

```bash
sudo mkdir -p /var/www/sitio1
```

**¿Qué hace?**

Crea el directorio donde almacenaremos los archivos de nuestra primera página web.

## 16. Crear la página principal

Comando:

```bash
echo '<h1>sitio1.local</h1>' | sudo tee /var/www/sitio1/index.html
```

**¿Qué hace?**

Crea el archivo `index.html` con un título que identifica nuestra primera página web.

Resultado esperado:

```html
<h1>sitio1.local</h1>
```

## 17. Configurar el primer VirtualHost

Comando:

```bash
sudo nano /etc/apache2/sites-available/sitio1.conf
```

**¿Qué hace?**

Abre el archivo de configuración utilizando el editor Nano.

Configuración que debemos establecer:

```apache
<VirtualHost *:80>
    ServerName sitio1.local
    DocumentRoot /var/www/sitio1

    ErrorLog ${APACHE_LOG_DIR}/sitio1_error.log
    CustomLog ${APACHE_LOG_DIR}/sitio1_access.log combined

</VirtualHost>
```

Explicación:

- `VirtualHost *:80`: configura el sitio para escuchar en el puerto HTTP 80.
- `ServerName`: establece el nombre del sitio web.
- `DocumentRoot`: indica dónde están los archivos de la página.
- `ErrorLog`: guarda los errores del sitio.
- `CustomLog`: guarda los accesos al sitio.

Para guardar en Nano:

1. Ctrl + O.
2. Enter.
3. Ctrl + X.

## 18. Activar el primer sitio

Comando:

```bash
sudo a2ensite sitio1.conf
```

**¿Qué hace?**

Habilita el sitio virtual creando su enlace dentro del directorio `sites-enabled`.

## 19. Desactivar el sitio predeterminado

Comando:

```bash
sudo a2dissite 000-default.conf
```

**¿Qué hace?**

Deshabilita la página predeterminada de Apache.

## 20. Validar y aplicar los cambios

Comando:

```bash
sudo apachectl configtest
```

**¿Qué hace?**

Comprueba que la configuración sea válida.

Resultado esperado:

```text
Syntax OK
```

Comando:

```bash
sudo systemctl reload apache2
```

**¿Qué hace?**

Aplica la nueva configuración sin detener completamente Apache.

## 21. Comprobar el primer VirtualHost

Comando:

```bash
curl -H "Host: sitio1.local" http://localhost
```

**¿Qué hace?**

Realiza una petición local indicando a Apache que queremos acceder al sitio `sitio1.local`.

Resultado esperado:

```html
<h1>sitio1.local</h1>
```

---

# APARTADO 5. CREACIÓN DEL SEGUNDO VIRTUALHOST

## 22. Crear el directorio del segundo sitio

Comando:

```bash
sudo mkdir -p /var/www/sitio2
```

**¿Qué hace?**

Crea la carpeta donde almacenaremos los archivos de la segunda página web.

## 23. Crear la página principal

Comando:

```bash
echo '<h1>sitio2.local</h1>' | sudo tee /var/www/sitio2/index.html
```

**¿Qué hace?**

Crea el archivo principal de la segunda página.

Resultado esperado:

```html
<h1>sitio2.local</h1>
```

## 24. Copiar la configuración del primer sitio

Comando:

```bash
sudo cp /etc/apache2/sites-available/sitio1.conf /etc/apache2/sites-available/sitio2.conf
```

**¿Qué hace?**

Crea una copia de la configuración del primer VirtualHost para utilizarla como base del segundo.

## 25. Configurar el segundo VirtualHost

Comando:

```bash
sudo nano /etc/apache2/sites-available/sitio2.conf
```

**¿Qué hace?**

Abre la configuración del segundo sitio para modificar sus datos.

Configuración:

```apache
<VirtualHost *:80>
    ServerName sitio2.local
    DocumentRoot /var/www/sitio2

    ErrorLog ${APACHE_LOG_DIR}/sitio2_error.log
    CustomLog ${APACHE_LOG_DIR}/sitio2_access.log combined

</VirtualHost>
```

Es importante cambiar tanto `ServerName` como `DocumentRoot` y los nombres de los registros.

Guardamos con Ctrl + O, Enter y Ctrl + X.

## 26. Activar el segundo sitio

Comando:

```bash
sudo a2ensite sitio2.conf
```

**¿Qué hace?**

Habilita el segundo VirtualHost.

## 27. Validar y recargar Apache

Comando:

```bash
sudo apachectl configtest
```

**¿Qué hace?**

Comprueba la sintaxis de las configuraciones.

Comando:

```bash
sudo systemctl reload apache2
```

**¿Qué hace?**

Aplica los cambios realizados.

## 28. Comprobar ambos sitios desde Ubuntu

Primera página:

```bash
curl -H "Host: sitio1.local" http://localhost
```

Resultado esperado:

```html
<h1>sitio1.local</h1>
```

Segunda página:

```bash
curl -H "Host: sitio2.local" http://localhost
```

Resultado esperado:

```html
<h1>sitio2.local</h1>
```

## 29. Configurar los nombres en Linux Mint

Para acceder mediante los nombres de dominio locales tenemos que modificar el archivo `hosts` del ordenador cliente.

Dónde: terminal local de Linux Mint.

Comando:

```bash
sudo nano /etc/hosts
```

**¿Qué hace?**

Abre el archivo que relaciona nombres de equipos y dominios con direcciones IP.

Al final añadimos:

```text
192.168.0.35 sitio1.local
192.168.0.35 sitio2.local
```

Sustituimos `192.168.0.35` si nuestro servidor tiene otra dirección IP.

Guardamos con Ctrl + O, Enter y Ctrl + X.

## 30. Comprobar la resolución de los nombres

Dónde: terminal de Linux Mint.

Comando:

```bash
getent hosts sitio1.local
```

**¿Qué hace?**

Comprueba si Linux Mint puede resolver el nombre del primer sitio utilizando sus fuentes de resolución de nombres.

Resultado esperado:

```text
192.168.0.35 sitio1.local
```

Para el segundo sitio:

```bash
getent hosts sitio2.local
```

Resultado esperado:

```text
192.168.0.35 sitio2.local
```

## 31. Comprobar desde el navegador de Linux Mint

Abrimos el navegador y visitamos:

```text
http://sitio1.local
```

Debe aparecer:

```text
sitio1.local
```

Después visitamos:

```text
http://sitio2.local
```

Debe aparecer:

```text
sitio2.local
```

Con esto comprobamos que Apache diferencia correctamente las dos páginas.

---

# APARTADO 6. CONFIGURACIÓN DE SEGURIDAD

## 32. Ocultar información de Apache

Comando:

```bash
sudo nano /etc/apache2/conf-available/security.conf
```

**¿Qué hace?**

Abre el archivo de configuración de seguridad de Apache.

Buscamos estas directivas y las dejamos así:

```apache
ServerTokens Prod
ServerSignature Off
TraceEnable Off
```

Explicación:

- `ServerTokens Prod`: reduce la información de identificación del servidor que se muestra en las cabeceras HTTP.
- `ServerSignature Off`: evita mostrar la firma de Apache en determinadas páginas generadas por el servidor.
- `TraceEnable Off`: desactiva el método HTTP TRACE.

Guardamos con Ctrl + O, Enter y Ctrl + X.

## 33. Validar y recargar la configuración

Comando:

```bash
sudo apachectl configtest
```

**¿Qué hace?**

Comprueba que no hay errores de sintaxis.

Comando:

```bash
sudo systemctl reload apache2
```

**¿Qué hace?**

Aplica los cambios de seguridad.

## 34. Cambiar los propietarios de los directorios web

Comando:

```bash
sudo chown -R www-data:www-data /var/www/sitio1 /var/www/sitio2
```

**¿Qué hace?**

Asigna al usuario y grupo `www-data` la propiedad de las dos carpetas web y de su contenido.

`www-data` es el usuario que utiliza Apache para servir las páginas.

## 35. Configurar los permisos de los directorios

Comando:

```bash
sudo find /var/www/sitio1 -type d -exec chmod 755 {} \;
```

**¿Qué hace?**

Busca los directorios de `sitio1` y les asigna permisos 755.

Los permisos 755 permiten al propietario leer, escribir y acceder al directorio, mientras que los demás usuarios pueden leer y acceder.

Para el segundo sitio:

```bash
sudo find /var/www/sitio2 -type d -exec chmod 755 {} \;
```

## 36. Configurar los permisos de los archivos

Comando:

```bash
sudo find /var/www/sitio1 -type f -exec chmod 644 {} \;
```

**¿Qué hace?**

Busca los archivos de `sitio1` y les asigna permisos 644.

Los permisos 644 permiten al propietario leer y escribir, mientras que los demás usuarios solo pueden leer.

Para el segundo sitio:

```bash
sudo find /var/www/sitio2 -type f -exec chmod 644 {} \;
```

## 37. Desactivar el listado de directorios

Esta directiva se escribe dentro de la configuración de cada VirtualHost. No se ejecuta directamente en la terminal.

Abrimos el primer sitio:

```bash
sudo nano /etc/apache2/sites-available/sitio1.conf
```

Añadimos dentro de `<VirtualHost *:80>`:

```apache
Options -Indexes
```

Repetimos con el segundo:

```bash
sudo nano /etc/apache2/sites-available/sitio2.conf
```

Añadimos:

```apache
Options -Indexes
```

**¿Qué hace?**

Evita que Apache muestre automáticamente el contenido de un directorio cuando no existe un archivo de inicio y está habilitado el módulo de listado.

## 38. Validar y comprobar el servicio

Comando:

```bash
sudo apachectl configtest
```

Resultado esperado:

```text
Syntax OK
```

Comando:

```bash
sudo systemctl reload apache2
```

Comando:

```bash
sudo systemctl is-active apache2
```

Resultado esperado:

```text
active
```

## 39. Comprobar que no se muestra la versión

Comando:

```bash
curl -I http://localhost
```

**¿Qué hace?**

Muestra las cabeceras HTTP que devuelve Apache.

Resultado observado:

```text
HTTP/1.1 200 OK
Server: Apache
```

La cabecera no muestra el número de versión del servidor.

---

# APARTADO 7. AUTENTICACIÓN DE USUARIOS

## 40. Crear la carpeta privada

Comando:

```bash
sudo mkdir -p /var/www/sitio1/privado
```

**¿Qué hace?**

Crea un directorio privado dentro del primer sitio web.

## 41. Crear su página principal

Comando:

```bash
echo 'zona privada' | sudo tee /var/www/sitio1/privado/index.html
```

**¿Qué hace?**

Crea una página sencilla para comprobar que la autenticación funciona.

Resultado esperado:

```text
zona privada
```

## 42. Instalar las herramientas de autenticación

Comando:

```bash
sudo apt install apache2-utils -y
```

**¿Qué hace?**

Instala herramientas adicionales de Apache, entre ellas `htpasswd`, que permite crear usuarios y guardar sus contraseñas mediante hashes.

## 43. Comprobar si existe el archivo de contraseñas

Comando:

```bash
sudo test -f /etc/apache2/.htpasswd && echo "EXISTE" || echo "NO EXISTE"
```

**¿Qué hace?**

Comprueba si existe el archivo donde Apache guardará los usuarios y sus hashes de contraseña.

Si muestra `NO EXISTE`, tendremos que crearlo.

## 44. Crear el usuario alumno

Comando:

```bash
sudo htpasswd -c /etc/apache2/.htpasswd alumno
```

**¿Qué hace?**

Crea el archivo `.htpasswd` y añade el usuario `alumno`.

El comando solicita introducir la contraseña dos veces.

Importante:

- No se muestran los caracteres mientras escribimos la contraseña.
- El parámetro `-c` crea el archivo.
- No debemos utilizar `-c` al añadir más usuarios a un archivo existente porque podría sobrescribirlo.

Resultado esperado:

```text
Adding password for user alumno
```

## 45. Configurar la autenticación en sitio1.conf

Comando:

```bash
sudo nano /etc/apache2/sites-available/sitio1.conf
```

**¿Qué hace?**

Abre el archivo de configuración del primer VirtualHost.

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
- `AuthName`: define el nombre de la zona protegida.
- `AuthUserFile`: indica dónde están guardados los usuarios.
- `Require valid-user`: exige que el visitante se identifique con un usuario válido.

Guardamos con Ctrl + O, Enter y Ctrl + X.

## 46. Comprobar la configuración y recargar Apache

Comando:

```bash
sudo apachectl configtest
```

Resultado esperado:

```text
Syntax OK
```

Comando:

```bash
sudo systemctl reload apache2
```

**¿Qué hace?**

Aplica los cambios de autenticación.

## 47. Probar el acceso a la zona privada

Desde el navegador de Linux Mint visitamos:

```text
http://sitio1.local/privado/
```

Debe aparecer una solicitud de usuario y contraseña.

Introducimos:

```text
Usuario: alumno
Contraseña: la creada con htpasswd
```

Si los datos son correctos, aparece:

```text
zona privada
```

## 48. Comprobar el rechazo de usuarios sin autenticar

Dónde: terminal de Linux Mint.

Comando:

```bash
curl -I http://sitio1.local/privado/
```

**¿Qué hace?**

Realiza una petición a la carpeta privada sin proporcionar credenciales.

Resultado esperado:

```text
HTTP/1.1 401 Unauthorized
```

Esto demuestra que Apache impide el acceso cuando el visitante no se identifica.

Nota de seguridad: la autenticación Basic sobre HTTP no cifra las credenciales durante el transporte. Para utilizar esta autenticación de forma segura debemos acceder mediante HTTPS.

---

# APARTADO 8. PHP Y JAVASCRIPT

## 49. Comprobar si PHP está instalado

Dónde: Ubuntu Server.

Comando:

```bash
php -v
```

**¿Qué hace?**

Muestra la versión de PHP instalada.

En nuestra práctica obtuvimos:

```text
PHP 8.3.6
```

## 50. Comprobar si Apache tiene cargado el módulo PHP

Comando:

```bash
apache2ctl -M | grep -i php
```

**¿Qué hace?**

Busca el módulo PHP dentro de los módulos cargados por Apache.

Resultado observado:

```text
php_module (shared)
```

Esto confirma que Apache reconoce el módulo PHP.

## 51. Instalar PHP si no está disponible

Si PHP no está instalado, ejecutamos:

```bash
sudo apt update
```

**¿Qué hace?**

Actualiza la información de los repositorios.

Después:

```bash
sudo apt install php libapache2-mod-php -y
```

**¿Qué hace?**

Instala PHP y el módulo que permite a Apache procesar archivos PHP.

## 52. Recargar Apache

Comando:

```bash
sudo systemctl reload apache2
```

**¿Qué hace?**

Aplica los cambios después de instalar el módulo.

## 53. Crear la página fecha.php

Comando:

```bash
sudo nano /var/www/sitio1/fecha.php
```

**¿Qué hace?**

Crea y abre una página PHP dentro de nuestro primer sitio web.

Contenido:

```php
<?php
echo "<h1>Fecha y hora del servidor</h1>";
echo "<p>" . date("d/m/Y H:i:s") . "</p>";
?>
```

Explicación:

- `<?php`: inicia el código PHP.
- `echo`: muestra información en la página.
- `date()`: obtiene la fecha y hora del servidor.
- `?>`: cierra el bloque PHP.

Guardamos con Ctrl + O, Enter y Ctrl + X.

## 54. Comprobar PHP desde Linux Mint

Abrimos el navegador y visitamos:

```text
http://sitio1.local/fecha.php
```

Resultado esperado:

Aparece un título con la fecha y hora generadas por PHP.

Esto demuestra que PHP se ejecuta en el servidor y no directamente en el navegador.

## 55. Crear una página con JavaScript

Comando:

```bash
sudo nano /var/www/sitio1/reloj.html
```

**¿Qué hace?**

Crea un archivo HTML que contendrá código JavaScript.

Contenido:

```html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>Reloj JavaScript</title>
</head>
<body>
    <h1>Fecha y hora del navegador</h1>
    <p id="reloj"></p>

    <script>
        function actualizarReloj() {
            document.getElementById("reloj").textContent =
                new Date().toLocaleString("es-ES");
        }

        actualizarReloj();
        setInterval(actualizarReloj, 1000);
    </script>
</body>
</html>
```

Explicación:

- `document.getElementById`: busca el elemento HTML con el identificador `reloj`.
- `new Date()`: obtiene la fecha y hora actual del dispositivo donde se ejecuta el navegador.
- `toLocaleString("es-ES")`: muestra la fecha en formato español.
- `setInterval()`: ejecuta una función repetidamente.
- `1000`: representa 1000 milisegundos, es decir, un segundo.

## 56. Comprobar JavaScript

Desde Linux Mint abrimos:

```text
http://sitio1.local/reloj.html
```

Resultado esperado:

La fecha y hora aparecen en pantalla y se actualizan automáticamente cada segundo.

**Diferencia entre PHP y JavaScript:**

- PHP se ejecuta en el servidor.
- JavaScript se ejecuta en el navegador del cliente.

---

# APARTADO 9. GESTIÓN DE MÓDULOS DE APACHE

## 57. Consultar los módulos cargados

Dónde: Ubuntu Server.

Comando:

```bash
sudo apache2ctl -M
```

**¿Qué hace?**

Muestra todos los módulos cargados por Apache.

Algunos módulos importantes:

| Módulo | Función |
|---|---|
| auth_basic | Autenticación básica |
| authn_file | Autenticación mediante archivos |
| autoindex | Listado de directorios |
| deflate | Compresión de respuestas |
| php | Procesamiento de PHP |
| ssl | Conexiones HTTPS |
| rewrite | Reescritura de direcciones URL |

## 58. Activar el módulo mod_rewrite

Comando:

```bash
sudo a2enmod rewrite
```

**¿Qué hace?**

Habilita mod_rewrite, que permite modificar y redirigir direcciones URL mediante reglas de Apache.

## 59. Comprobar que mod_rewrite está cargado

Comando:

```bash
sudo apache2ctl -M | grep rewrite
```

Resultado esperado:

```text
rewrite_module (shared)
```

## 60. Activar el módulo SSL

Comando:

```bash
sudo a2enmod ssl
```

**¿Qué hace?**

Habilita el módulo SSL de Apache para poder utilizar conexiones HTTPS.

## 61. Validar y recargar Apache

Comando:

```bash
sudo apachectl configtest
```

**¿Qué hace?**

Comprueba que la configuración es válida.

Comando:

```bash
sudo systemctl reload apache2
```

**¿Qué hace?**

Aplica los cambios de los módulos habilitados.

## 62. Comprobar los módulos SSL y rewrite

Comando:

```bash
sudo apache2ctl -M | grep -E 'ssl|rewrite'
```

**¿Qué hace?**

Filtra la lista de módulos para mostrar únicamente los relacionados con SSL y rewrite.

Debemos encontrar:

```text
rewrite_module (shared)
ssl_module (shared)
```

---

# APARTADO 10. CONFIGURACIÓN HTTPS

## 63. ¿Qué es HTTPS?

HTTPS es la versión segura de HTTP.

Utiliza TLS para cifrar la comunicación entre el navegador y el servidor.

En nuestra práctica configuramos HTTPS mediante un certificado autofirmado para `sitio1.local`.

## 64. Crear el certificado autofirmado

Dónde: Ubuntu Server.

Comando:

```bash
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/ssl/private/sitio1.local.key -out /etc/ssl/certs/sitio1.local.crt -subj "/CN=sitio1.local" -addext "subjectAltName=DNS:sitio1.local"
```

**¿Qué hace?**

Crea un certificado autofirmado y su clave privada.

Explicación de los parámetros:

- `openssl`: herramienta criptográfica.
- `req`: permite generar solicitudes y certificados.
- `-x509`: genera directamente un certificado X.509.
- `-nodes`: crea la clave privada sin cifrarla mediante contraseña.
- `-days 365`: establece una validez de 365 días.
- `-newkey rsa:2048`: crea una nueva clave RSA de 2048 bits.
- `-keyout`: indica dónde guardar la clave privada.
- `-out`: indica dónde guardar el certificado.
- `-subj`: establece el nombre del certificado.
- `subjectAltName`: identifica el nombre DNS del sitio.

Se generan dos archivos:

```text
/etc/ssl/private/sitio1.local.key
/etc/ssl/certs/sitio1.local.crt
```

## 65. Proteger la clave privada

Comando:

```bash
sudo chmod 600 /etc/ssl/private/sitio1.local.key
```

**¿Qué hace?**

Limita los permisos de la clave privada para que solamente su propietario pueda leerla y modificarla.

La clave privada nunca debe publicarse en GitHub.

## 66. Comprobar que existen los archivos

Comando:

```bash
sudo ls -l /etc/ssl/certs/sitio1.local.crt /etc/ssl/private/sitio1.local.key
```

**¿Qué hace?**

Comprueba que se han creado el certificado y su clave privada.

## 67. Crear la configuración HTTPS

Comando:

```bash
sudo nano /etc/apache2/sites-available/sitio1-ssl.conf
```

**¿Qué hace?**

Crea y abre el archivo de configuración del VirtualHost HTTPS.

Contenido:

```apache
<VirtualHost *:443>
    ServerName sitio1.local
    DocumentRoot /var/www/sitio1

    SSLEngine on
    SSLCertificateFile /etc/ssl/certs/sitio1.local.crt
    SSLCertificateKeyFile /etc/ssl/private/sitio1.local.key

    ErrorLog ${APACHE_LOG_DIR}/sitio1_ssl_error.log
    CustomLog ${APACHE_LOG_DIR}/sitio1_ssl_access.log combined

    Options -Indexes

    <Directory /var/www/sitio1/privado>
        AuthType Basic
        AuthName "Zona privada"
        AuthUserFile /etc/apache2/.htpasswd
        Require valid-user
    </Directory>
</VirtualHost>
```

Explicación:

- `<VirtualHost *:443>`: configura el sitio para HTTPS.
- `ServerName`: identifica el dominio.
- `DocumentRoot`: indica la carpeta de la página.
- `SSLEngine on`: activa SSL/TLS en el sitio.
- `SSLCertificateFile`: indica la ubicación del certificado.
- `SSLCertificateKeyFile`: indica la ubicación de la clave privada.
- `ErrorLog`: guarda los errores del sitio seguro.
- `CustomLog`: guarda los accesos al sitio seguro.
- `Options -Indexes`: evita mostrar listados de directorios.
- `<Directory>`: mantiene protegida la carpeta privada también mediante HTTPS.

Guardamos con Ctrl + O, Enter y Ctrl + X.

## 68. Habilitar el sitio HTTPS

Comando:

```bash
sudo a2ensite sitio1-ssl.conf
```

**¿Qué hace?**

Habilita el VirtualHost SSL para que Apache pueda servir nuestro sitio por HTTPS.

## 69. Validar la configuración

Comando:

```bash
sudo apachectl configtest
```

Resultado esperado:

```text
Syntax OK
```

## 70. Recargar Apache

Comando:

```bash
sudo systemctl reload apache2
```

**¿Qué hace?**

Aplica la nueva configuración HTTPS sin detener completamente Apache.

## 71. Comprobar HTTPS desde Ubuntu Server

Comando:

```bash
curl -k -I --resolve sitio1.local:443:127.0.0.1 https://sitio1.local/
```

**¿Qué hace?**

Realiza una petición HTTPS al servidor local utilizando el nombre `sitio1.local`.

Explicación:

- `curl`: realiza una petición HTTP o HTTPS.
- `-k`: permite aceptar el certificado autofirmado sin verificar su confianza.
- `-I`: muestra las cabeceras de respuesta.
- `--resolve`: fuerza la resolución del dominio hacia la IP indicada para esta petición.

Resultado obtenido:

```text
HTTP/1.1 200 OK
Server: Apache
```

Esto confirma que el VirtualHost HTTPS funciona.

## 72. Comprobar HTTPS desde Linux Mint

Dónde: terminal local de Linux Mint.

Comando:

```bash
curl -k -I https://sitio1.local/
```

**¿Qué hace?**

Comprueba que el cliente Linux Mint puede acceder al sitio mediante HTTPS.

Es necesario tener configurado `sitio1.local` en el archivo `/etc/hosts`.

## 73. Abrir la web mediante HTTPS

Desde el navegador de Linux Mint visitamos:

```text
https://sitio1.local
```

Como utilizamos un certificado autofirmado, el navegador muestra un aviso de privacidad.

Esto sucede porque el certificado no ha sido emitido por una autoridad certificadora reconocida.

En nuestra práctica de laboratorio comprobamos que la página podía abrirse.

Importante: saltarse el aviso no convierte el certificado en uno de confianza. Para un entorno real debemos utilizar un certificado emitido por una autoridad reconocida o instalar y confiar correctamente en nuestra propia CA.

## 74. Comprobar que la carpeta privada sigue protegida mediante HTTPS

Dónde: terminal local de Linux Mint.

Comando:

```bash
curl -k -I https://sitio1.local/privado/
```

**¿Qué hace?**

Realiza una petición a la carpeta privada mediante HTTPS sin proporcionar credenciales.

Resultado esperado:

```text
HTTP/1.1 401 Unauthorized
```

Esto demuestra que Apache sigue exigiendo autenticación.

Para comprobar el acceso autenticado:

```bash
curl -k -u alumno -I https://sitio1.local/privado/
```

El comando solicitará la contraseña del usuario `alumno`.

Resultado esperado después de autenticar correctamente:

```text
HTTP/1.1 200 OK
```

---

# 11. ERRORES HABITUALES Y SOLUCIONES

## Error 1. Apache no arranca

Comando para comprobar el servicio:

```bash
sudo systemctl status apache2
```

Si está detenido, revisamos la configuración:

```bash
sudo apachectl configtest
```

Después de corregir los errores, podemos iniciar el servicio:

```bash
sudo systemctl start apache2
```

## Error 2. Error de sintaxis en Apache

Comando:

```bash
sudo apachectl configtest
```

¿Qué hace?

Busca errores en los archivos de configuración.

El resultado correcto es:

```text
Syntax OK
```

No debemos recargar Apache hasta resolver los errores de configuración.

## Error 3. Un sitio muestra la página equivocada

Comprobar los sitios habilitados:

```bash
ls -l /etc/apache2/sites-enabled/
```

¿Qué hace?

Muestra los VirtualHosts que Apache tiene habilitados.

Comprobar la respuesta de cada sitio:

```bash
curl -H "Host: sitio1.local" http://localhost
```

```bash
curl -H "Host: sitio2.local" http://localhost
```

Esto permite comprobar si Apache selecciona el sitio correcto según el encabezado Host.

## Error 4. Linux Mint no reconoce los dominios locales

Abrir el archivo:

```bash
sudo nano /etc/hosts
```

Comprobar que contiene:

```text
192.168.0.35 sitio1.local
192.168.0.35 sitio2.local
```

Comprobar la resolución:

```bash
getent hosts sitio1.local
```

Si la IP no coincide, comprobar la dirección actual del servidor con:

```bash
ip a
```

## Error 5. Error 403 Forbidden

Comprobar los permisos:

```bash
ls -ld /var/www/sitio1
```

Comprobar también la configuración de los directorios y las reglas de acceso de Apache.

Un error 403 puede aparecer cuando el servidor no tiene permiso para acceder a un directorio o cuando una regla deniega el acceso.

## Error 6. Error 401 Unauthorized

Este resultado aparece cuando intentamos entrar en una carpeta protegida sin proporcionar credenciales válidas.

Comprobar:

- Que el usuario existe en `.htpasswd`.
- Que el archivo de contraseñas está correctamente indicado.
- Que el bloque `<Directory>` está en el VirtualHost correspondiente.

## Error 7. El navegador muestra un aviso de privacidad

En esta práctica utilizamos un certificado autofirmado.

El navegador no reconoce automáticamente la autoridad que lo ha emitido.

Esto no significa necesariamente que el servicio HTTPS esté roto.

Para comprobar la conexión podemos utilizar:

```bash
curl -k -I https://sitio1.local/
```

## Error 8. Apache muestra el aviso AH00558

Puede aparecer:

```text
AH00558: apache2: Could not reliably determine the server's fully qualified domain name
```

Es un aviso relacionado con la falta de una directiva ServerName global.

No significa que Apache tenga un error de sintaxis.

Si `apachectl configtest` devuelve `Syntax OK`, la configuración ha superado la comprobación de sintaxis.

---

# 12. RESUMEN DE COMANDOS IMPORTANTES PARA EL EXAMEN

| Comando | Función |
|---|---|
| `sudo apt update` | Actualiza los repositorios |
| `sudo apt install apache2 -y` | Instala Apache |
| `sudo systemctl start apache2` | Inicia Apache |
| `sudo systemctl stop apache2` | Detiene Apache |
| `sudo systemctl restart apache2` | Reinicia Apache |
| `sudo systemctl reload apache2` | Recarga su configuración |
| `sudo systemctl status apache2` | Consulta su estado |
| `sudo apachectl configtest` | Valida la configuración |
| `sudo apache2ctl -M` | Muestra los módulos |
| `sudo a2ensite sitio1.conf` | Habilita un sitio |
| `sudo a2dissite sitio1.conf` | Deshabilita un sitio |
| `sudo a2enmod rewrite` | Habilita un módulo |
| `sudo a2enmod ssl` | Habilita SSL |
| `sudo mkdir -p` | Crea directorios |
| `sudo nano` | Edita archivos |
| `sudo chown` | Cambia propietarios |
| `sudo chmod` | Cambia permisos |
| `curl -I` | Consulta cabeceras HTTP |
| `curl -k -I` | Consulta cabeceras HTTPS aceptando certificados no confiables |
| `sudo htpasswd` | Gestiona usuarios de autenticación |

---

# 13. COMPROBACIÓN FINAL DE LA PRÁCTICA

Antes de dar por terminada la práctica debemos comprobar:

- [ ] Apache2 está instalado y funcionando.
- [ ] La página predeterminada se ha comprobado.
- [ ] Los directorios principales de Apache existen.
- [ ] La configuración devuelve Syntax OK.
- [ ] El primer VirtualHost funciona.
- [ ] El segundo VirtualHost funciona.
- [ ] Linux Mint resuelve los nombres de ambos sitios.
- [ ] Las medidas de seguridad están configuradas.
- [ ] La carpeta privada solicita autenticación.
- [ ] PHP funciona correctamente.
- [ ] JavaScript actualiza la hora del navegador.
- [ ] Los módulos necesarios están habilitados.
- [ ] HTTPS responde correctamente.
- [ ] La carpeta privada sigue protegida mediante HTTPS.

# 14. ¿CÓMO LO COMPROBAMOS?

En este apartado tenemos los comandos y pruebas que debemos realizar para verificar que cada parte de la práctica funciona correctamente.

Importante:
- Los comandos de administración se ejecutan en Ubuntu Server, desde la conexión SSH iniciada en Linux Mint.
- Las pruebas de navegación y resolución de nombres se realizan desde Linux Mint.

## 14.1. Comprobar que Apache2 está instalado y funcionando

**Dónde:** Ubuntu Server (terminal SSH).

Comando 1:

```bash
apache2 -v
```

¿Qué hace?

Muestra la versión de Apache2 instalada en el servidor.

Comando 2:

```bash
sudo systemctl is-active apache2
```

¿Qué hace?

Comprueba si el servicio Apache2 está funcionando.

Resultado esperado:

```text
active
```

## 14.2. Comprobar la página predeterminada de Apache

**Dónde:** navegador de Linux Mint.

Abrimos:

```text
http://192.168.0.35
```

¿Qué comprobamos?

Que el servidor responde a las peticiones HTTP y muestra la página predeterminada de Apache2 Ubuntu.

Importante: esta comprobación se realiza antes de desactivar el sitio predeterminado `000-default.conf`.

## 14.3. Comprobar que existen los directorios principales

**Dónde:** Ubuntu Server.

Comando:

```bash
ls -ld /etc/apache2/apache2.conf /etc/apache2/sites-available /etc/apache2/sites-enabled /etc/apache2/mods-available /etc/apache2/mods-enabled /var/www/html /var/log/apache2
```

¿Qué hace?

Comprueba que existen los archivos y directorios principales utilizados por Apache.

Resultado esperado:

Aparecen las rutas con sus permisos y propietarios, sin errores de archivo o directorio inexistente.

## 14.4. Comprobar que la configuración devuelve Syntax OK

**Dónde:** Ubuntu Server.

Comando:

```bash
sudo apachectl configtest
```

¿Qué hace?

Comprueba que los archivos de configuración de Apache no contienen errores de sintaxis.

Resultado esperado:

```text
Syntax OK
```

## 14.5. Comprobar que funciona el primer VirtualHost

**Dónde:** Ubuntu Server.

Comando:

```bash
curl -H "Host: sitio1.local" http://localhost
```

¿Qué hace?

Envía una petición HTTP indicando que queremos acceder al primer sitio virtual.

Resultado esperado:

```html
<h1>sitio1.local</h1>
```

## 14.6. Comprobar que funciona el segundo VirtualHost

**Dónde:** Ubuntu Server.

Comando:

```bash
curl -H "Host: sitio2.local" http://localhost
```

¿Qué hace?

Envía una petición HTTP indicando que queremos acceder al segundo sitio virtual.

Resultado esperado:

```html
<h1>sitio2.local</h1>
```

## 14.7. Comprobar que Linux Mint reconoce los dos nombres

**Dónde:** Linux Mint (terminal local).

Comando 1:

```bash
getent hosts sitio1.local
```

¿Qué hace?

Comprueba que Linux Mint puede resolver el nombre del primer sitio.

Resultado esperado:

```text
192.168.0.35 sitio1.local
```

Comando 2:

```bash
getent hosts sitio2.local
```

¿Qué hace?

Comprueba que Linux Mint puede resolver el nombre del segundo sitio.

Resultado esperado:

```text
192.168.0.35 sitio2.local
```

## 14.8. Comprobar las medidas de seguridad de Apache

**Dónde:** Ubuntu Server.

Comando 1:

```bash
sudo grep -E '^(ServerTokens|ServerSignature|TraceEnable)' /etc/apache2/conf-available/security.conf
```

¿Qué hace?

Comprueba los valores configurados para reducir la información del servidor y desactivar el método TRACE.

Resultado esperado:

```apache
ServerTokens Prod
ServerSignature Off
TraceEnable Off
```

Comando 2:

```bash
grep -n 'Options -Indexes' /etc/apache2/sites-available/sitio1.conf /etc/apache2/sites-available/sitio2.conf
```

¿Qué hace?

Comprueba que ambos VirtualHosts tienen configurada la directiva que desactiva los listados automáticos de directorios.

Comprobación adicional desde Linux Mint:

```bash
curl -I http://sitio1.local
```

Debemos encontrar una respuesta similar a:

```text
HTTP/1.1 200 OK
Server: Apache
```

La cabecera no debe mostrar el número de versión de Apache.

## 14.9. Comprobar que la carpeta privada solicita autenticación

**Dónde:** Linux Mint (terminal local).

Comando:

```bash
curl -I http://sitio1.local/privado/
```

¿Qué hace?

Intenta acceder a la carpeta privada sin proporcionar credenciales.

Resultado esperado:

```text
HTTP/1.1 401 Unauthorized
```

Esto demuestra que Apache exige autenticación.

Para comprobar el acceso con el usuario:

```bash
curl -u alumno -I http://sitio1.local/privado/
```

¿Qué hace?

Solicita la contraseña del usuario `alumno` y comprueba el acceso autenticado.

Resultado esperado:

```text
HTTP/1.1 200 OK
```

## 14.10. Comprobar que PHP funciona correctamente

**Dónde:** navegador de Linux Mint.

Abrimos:

```text
http://sitio1.local/fecha.php
```

¿Qué comprobamos?

Que aparece la fecha y hora generadas por PHP en el servidor.

La página debe mostrar el resultado del código PHP y no su código fuente.

Comprobación adicional desde Ubuntu Server:

```bash
php -v
```

¿Qué hace?

Muestra la versión de PHP instalada.

## 14.11. Comprobar que JavaScript actualiza la hora

**Dónde:** navegador de Linux Mint.

Abrimos:

```text
http://sitio1.local/reloj.html
```

¿Qué comprobamos?

Que aparece la fecha y hora del navegador y que se actualiza automáticamente cada segundo.

Esto demuestra que JavaScript se está ejecutando correctamente en el navegador.

## 14.12. Comprobar que los módulos necesarios están habilitados

**Dónde:** Ubuntu Server.

Comando:

```bash
sudo apache2ctl -M | grep -E 'php|rewrite|ssl'
```

¿Qué hace?

Busca los módulos de PHP, reescritura de direcciones y SSL entre los módulos cargados por Apache.

Resultados esperados:

```text
php_module (shared)
rewrite_module (shared)
ssl_module (shared)
```

## 14.13. Comprobar que HTTPS responde correctamente

**Dónde:** Linux Mint (terminal local).

Comando:

```bash
curl -k -I https://sitio1.local/
```

¿Qué hace?

Realiza una petición HTTPS y muestra las cabeceras de respuesta.

El parámetro `-k` permite realizar la prueba con nuestro certificado autofirmado sin verificar si es de confianza.

Resultado esperado:

```text
HTTP/1.1 200 OK
Server: Apache
```

## 14.14. Comprobar que la carpeta privada sigue protegida mediante HTTPS

**Dónde:** Linux Mint (terminal local).

Comando 1:

```bash
curl -k -I https://sitio1.local/privado/
```

¿Qué hace?

Intenta acceder a la carpeta privada mediante HTTPS sin proporcionar credenciales.

Resultado esperado:

```text
HTTP/1.1 401 Unauthorized
```

Comando 2:

```bash
curl -k -u alumno -I https://sitio1.local/privado/
```

¿Qué hace?

Solicita la contraseña del usuario `alumno` y comprueba que puede acceder a la carpeta privada mediante HTTPS.

Resultado esperado:

```text
HTTP/1.1 200 OK
```

También podemos comprobarlo desde el navegador:

```text
https://sitio1.local/privado/
```

Al introducir correctamente las credenciales de `alumno`, debe aparecer el contenido de la zona privada.

---

## 15. Tabla de comprobaciones rápidas para el examen

| Qué queremos comprobar | Comando o prueba | Resultado esperado |
|---|---|---|
| Apache funciona | `sudo systemctl is-active apache2` | `active` |
| Versión de Apache | `apache2 -v` | Información de versión |
| Configuración correcta | `sudo apachectl configtest` | `Syntax OK` |
| Primer VirtualHost | `curl -H "Host: sitio1.local" http://localhost` | Página sitio1 |
| Segundo VirtualHost | `curl -H "Host: sitio2.local" http://localhost` | Página sitio2 |
| Resolución DNS local | `getent hosts sitio1.local` | IP del servidor |
| PHP | `http://sitio1.local/fecha.php` | Fecha del servidor |
| JavaScript | `http://sitio1.local/reloj.html` | Hora actualizada |
| Autenticación | `curl -I http://sitio1.local/privado/` | `401 Unauthorized` |
| HTTPS | `curl -k -I https://sitio1.local/` | `200 OK` |
| Privado mediante HTTPS | `curl -k -I https://sitio1.local/privado/` | `401 Unauthorized` |

**Importante:** los resultados esperados son los que debemos obtener al repetir las pruebas. Si aparece algo diferente, debemos investigar antes de considerar la comprobación superada.





# 16. CONCLUSIÓN

En esta práctica hemos instalado y configurado Apache2 en Ubuntu Server y hemos aprendido a administrarlo desde Linux Mint.

Hemos creado dos sitios virtuales independientes, configurado medidas básicas de seguridad y protegido una carpeta mediante autenticación.

También hemos instalado PHP, creado páginas con PHP y JavaScript, gestionado módulos y configurado HTTPS mediante un certificado autofirmado.

Con esta práctica hemos aprendido a administrar un servidor web Linux y a comprobar su funcionamiento desde otro equipo de la red.
