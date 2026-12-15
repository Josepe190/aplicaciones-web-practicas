# PRÁCTICA 02 – INSTALACIÓN Y CONFIGURACIÓN DE APACHE2

## 1. Objetivo de la práctica

Instalar, configurar y administrar un servidor web Apache2 en Ubuntu Server, utilizando Linux Mint como ordenador cliente.

Durante esta práctica aprenderemos a:

- Instalar y administrar Apache2.
- Conocer su estructura de directorios.
- Crear y configurar VirtualHosts.
- Alojar diferentes páginas web en un mismo servidor.
- Configurar medidas de seguridad.
- Proteger directorios mediante usuario y contraseña.
- Instalar y configurar PHP.
- Crear páginas web con JavaScript.
- Gestionar módulos de Apache.
- Configurar HTTPS mediante un certificado autofirmado.
- Comprobar el funcionamiento del servidor desde Linux Mint sin permisos de administrador.

---

# 2. ENTORNO DE TRABAJO

## 2.1. Identificar los equipos

En esta práctica utilizamos dos máquinas:

**Linux Mint:** ordenador cliente desde el que iniciamos la conexión SSH, realizamos las pruebas y accedemos a las páginas web.

**Ubuntu Server:** máquina que actúa como servidor web. Aquí instalamos Apache2, configuramos los VirtualHosts y administramos los servicios.

Datos utilizados en nuestra práctica:

| Elemento | Valor |
|---|---|
| Sistema cliente | Linux Mint |
| Sistema servidor | Ubuntu Server |
| Usuario del servidor | josep |
| IP del servidor | 192.168.0.35 |
| Primer sitio | sitio1.local |
| Segundo sitio | sitio2.local |
| Puerto HTTP | 80 |
| Puerto HTTPS | 443 |

Importante: la dirección IP puede cambiar dependiendo de la red.

## 2.2. Conectarnos desde Linux Mint mediante SSH

**Dónde:** terminal LOCAL de Linux Mint.

Abrimos la terminal con `Ctrl + Alt + T`.

Comando:

```bash
ssh josep@192.168.0.35
```

**¿Qué hace?**

Establece una conexión SSH desde Linux Mint hacia Ubuntu Server.

- `ssh`: inicia la conexión segura.
- `josep`: usuario de Ubuntu Server.
- `192.168.0.35`: dirección IP del servidor.

Introducimos la contraseña cuando la solicite.

Resultado esperado:

```text
josep@ubuntuserverpracticarexamen:~$
```

A partir de este momento estamos dentro de Ubuntu Server.

**Importante:** aunque escribamos desde Linux Mint, los comandos que ejecutemos dentro de esta sesión SSH se realizan en Ubuntu Server.

Para cerrar la conexión:

```bash
exit
```

**¿Qué hace?**

Cierra la sesión SSH y devuelve el control a la terminal local de Linux Mint.

## 2.3. Diferencia entre los permisos de ambos equipos

En nuestro entorno del instituto no tenemos permisos de administrador en Linux Mint.

Por tanto:

- No podemos modificar `/etc/hosts` de Linux Mint.
- No debemos ejecutar comandos `sudo` en Linux Mint.
- Sí podemos ejecutar comandos `sudo` en Ubuntu Server mediante SSH, siempre que nuestro usuario tenga autorización.
- Podemos utilizar `curl` desde Linux Mint para comprobar los VirtualHosts sin modificar archivos del sistema.

---

# 3. INSTALACIÓN DE APACHE2

## 3.1. Actualizar los repositorios

**Dónde:** Ubuntu Server mediante SSH.

Comando:

```bash
sudo apt update
```

**¿Qué hace?**

Actualiza la lista de paquetes disponibles en los repositorios configurados de Ubuntu.

No instala actualizaciones todavía, solamente actualiza la información de los paquetes.

## 3.2. Instalar Apache2

Comando:

```bash
sudo apt install apache2 -y
```

**¿Qué hace?**

Instala Apache2, el servidor web que permite publicar páginas y atender peticiones HTTP.

El parámetro `-y` acepta automáticamente las confirmaciones.

## 3.3. Activar Apache2

Comando:

```bash
sudo systemctl enable --now apache2
```

**¿Qué hace?**

Activa el inicio automático de Apache2 y arranca el servicio inmediatamente.

## 3.4. Comprobar el estado de Apache2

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

## 3.5. Comprobar la versión de Apache2

Comando:

```bash
apache2 -v
```

**¿Qué hace?**

Muestra la versión de Apache2 instalada en Ubuntu Server.

## 3.6. Comprobar la página predeterminada

**Dónde:** navegador de Linux Mint.

Antes de desactivar el sitio predeterminado, abrimos:

```text
http://192.168.0.35
```

**¿Qué comprobamos?**

Que Apache responde a las peticiones HTTP y muestra la página predeterminada de Apache2 Ubuntu.

---

# 4. ESTRUCTURA Y COMANDOS DE GESTIÓN DE APACHE

## 4.1. Conocer los directorios principales

Apache almacena sus configuraciones, páginas web y registros en diferentes directorios.

| Directorio o archivo | Función |
|---|---|
| `/etc/apache2/apache2.conf` | Configuración principal |
| `/etc/apache2/sites-available/` | Sitios virtuales disponibles |
| `/etc/apache2/sites-enabled/` | Sitios virtuales habilitados |
| `/etc/apache2/mods-available/` | Módulos disponibles |
| `/etc/apache2/mods-enabled/` | Módulos habilitados |
| `/var/www/html/` | Directorio web predeterminado |
| `/var/log/apache2/` | Registros de Apache |

## 4.2. Comprobar los directorios principales

**Dónde:** Ubuntu Server.

Comando:

```bash
ls -ld /etc/apache2/apache2.conf /etc/apache2/sites-available /etc/apache2/sites-enabled /etc/apache2/mods-available /etc/apache2/mods-enabled /var/www/html /var/log/apache2
```

**¿Qué hace?**

Comprueba que existen los principales archivos y directorios de Apache y muestra sus permisos y propietarios.

## 4.3. Consultar los VirtualHosts

Comando:

```bash
sudo apache2ctl -S
```

**¿Qué hace?**

Muestra los VirtualHosts configurados, sus nombres, puertos y archivos asociados.

## 4.4. Validar la configuración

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

## 4.5. Recargar Apache

Comando:

```bash
sudo systemctl reload apache2
```

**¿Qué hace?**

Aplica los cambios de configuración sin detener completamente el servicio.

## 4.6. Consultar los módulos cargados

Comando:

```bash
sudo apache2ctl -M
```

**¿Qué hace?**

Muestra los módulos que Apache tiene cargados actualmente.

---

# 5. CREACIÓN DEL PRIMER VIRTUALHOST

## 5.1. ¿Qué es un VirtualHost?

Un VirtualHost permite alojar diferentes sitios web en un mismo servidor.

Cada sitio puede tener su propio nombre y directorio de documentos.

En nuestra práctica crearemos:

```text
sitio1.local
sitio2.local
```

Los dos sitios utilizarán la misma dirección IP, pero mostrarán páginas diferentes.

## 5.2. Copiar la configuración predeterminada

**Dónde:** Ubuntu Server.

Comando:

```bash
sudo cp /etc/apache2/sites-available/000-default.conf /etc/apache2/sites-available/sitio1.conf
```

**¿Qué hace?**

Copia la configuración predeterminada de Apache para crear el archivo `sitio1.conf`.

## 5.3. Crear el directorio web

Comando:

```bash
sudo mkdir -p /var/www/sitio1
```

**¿Qué hace?**

Crea el directorio donde almacenaremos los archivos de nuestra primera página web.

## 5.4. Crear la página principal

Comando:

```bash
echo '<h1>sitio1.local</h1>' | sudo tee /var/www/sitio1/index.html
```

**¿Qué hace?**

Crea el archivo `index.html` con un título que identifica nuestra primera página web.

Contenido esperado:

```html
<h1>sitio1.local</h1>
```

## 5.5. Configurar el primer VirtualHost

Comando:

```bash
sudo nano /etc/apache2/sites-available/sitio1.conf
```

**¿Qué hace?**

Abre el archivo de configuración del primer sitio mediante el editor Nano.

Configuración:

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

1. `Ctrl + O`.
2. `Enter`.
3. `Ctrl + X`.

## 5.6. Activar el primer sitio

Comando:

```bash
sudo a2ensite sitio1.conf
```

**¿Qué hace?**

Habilita el sitio virtual creando su enlace dentro del directorio `sites-enabled`.

## 5.7. Desactivar el sitio predeterminado

Comando:

```bash
sudo a2dissite 000-default.conf
```

**¿Qué hace?**

Deshabilita la página predeterminada de Apache.

## 5.8. Validar y aplicar los cambios

Comando:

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

**¿Qué hace?**

Aplica la nueva configuración del primer VirtualHost.

---

# 6. CREACIÓN DEL SEGUNDO VIRTUALHOST

## 6.1. Crear el directorio del segundo sitio

Comando:

```bash
sudo mkdir -p /var/www/sitio2
```

**¿Qué hace?**

Crea la carpeta donde almacenaremos los archivos de la segunda página web.

## 6.2. Crear la página principal

Comando:

```bash
echo '<h1>sitio2.local</h1>' | sudo tee /var/www/sitio2/index.html
```

**¿Qué hace?**

Crea el archivo principal de la segunda página.

Contenido esperado:

```html
<h1>sitio2.local</h1>
```

## 6.3. Copiar la configuración del primer sitio

Comando:

```bash
sudo cp /etc/apache2/sites-available/sitio1.conf /etc/apache2/sites-available/sitio2.conf
```

**¿Qué hace?**

Crea una copia de la configuración del primer VirtualHost para utilizarla como base del segundo.

## 6.4. Configurar el segundo VirtualHost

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

Es importante cambiar:

- `ServerName` por `sitio2.local`.
- `DocumentRoot` por `/var/www/sitio2`.
- Los nombres de los registros de errores y accesos.

Guardamos con `Ctrl + O`, `Enter` y `Ctrl + X`.

## 6.5. Activar el segundo sitio

Comando:

```bash
sudo a2ensite sitio2.conf
```

**¿Qué hace?**

Habilita el segundo VirtualHost.

## 6.6. Validar y recargar Apache

Comando:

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

**¿Qué hace?**

Aplica los cambios realizados.

---

# 7. COMPROBAR LOS VIRTUALHOSTS DESDE LINUX MINT SIN ACCESO A /etc/hosts

## 7.1. ¿Por qué no modificamos /etc/hosts?

En el ordenador del instituto utilizamos Linux Mint sin permisos de administrador.

Por tanto, no podemos modificar directamente el archivo:

```text
/etc/hosts
```

Esto significa que Linux Mint puede no reconocer automáticamente los nombres:

```text
sitio1.local
sitio2.local
```

Para realizar las pruebas sin permisos de administrador utilizaremos `curl`.

## 7.2. Comprobar el primer VirtualHost desde Ubuntu Server

**Dónde:** Ubuntu Server mediante SSH.

Comando:

```bash
curl -H "Host: sitio1.local" http://localhost
```

**¿Qué hace?**

Envía una petición HTTP indicando que queremos visitar `sitio1.local`.

Resultado esperado:

```html
<h1>sitio1.local</h1>
```

## 7.3. Comprobar el segundo VirtualHost desde Ubuntu Server

Comando:

```bash
curl -H "Host: sitio2.local" http://localhost
```

**¿Qué hace?**

Envía una petición HTTP indicando que queremos visitar `sitio2.local`.

Resultado esperado:

```html
<h1>sitio2.local</h1>
```

## 7.4. Comprobar el primer sitio desde Linux Mint sin modificar hosts

**Dónde:** terminal LOCAL de Linux Mint, fuera de SSH.

Comando:

```bash
curl -H "Host: sitio1.local" http://192.168.0.35
```

**¿Qué hace?**

Envía una petición HTTP directamente a la dirección IP del servidor, indicando mediante la cabecera Host que queremos acceder a `sitio1.local`.

Resultado esperado:

```html
<h1>sitio1.local</h1>
```

No necesitamos permisos de administrador.

## 7.5. Comprobar el segundo sitio desde Linux Mint

Comando:

```bash
curl -H "Host: sitio2.local" http://192.168.0.35
```

**¿Qué hace?**

Envía una petición HTTP al servidor indicando que queremos acceder a `sitio2.local`.

Resultado esperado:

```html
<h1>sitio2.local</h1>
```

## 7.6. Otra forma de comprobar los VirtualHosts

Comando desde Linux Mint:

```bash
curl --resolve sitio1.local:80:192.168.0.35 http://sitio1.local
```

**¿Qué hace?**

Fuerza a curl a utilizar la IP del servidor para el dominio indicado, únicamente durante esa petición.

No modifica el archivo hosts ni la configuración de red de Linux Mint.

Para el segundo sitio:

```bash
curl --resolve sitio2.local:80:192.168.0.35 http://sitio2.local
```

**Importante:** estas pruebas funcionan desde la terminal. Para abrir directamente los nombres en el navegador necesitamos que los dominios se resuelvan mediante DNS o mediante un archivo hosts que podamos modificar. No podremos conseguirlo modificando `/etc/hosts` sin permisos.

---

# 8. CONFIGURACIÓN DE SEGURIDAD

## 8.1. Ocultar información de Apache

Dónde: Ubuntu Server mediante SSH.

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

Guardamos con `Ctrl + O`, `Enter` y `Ctrl + X`.

## 8.2. Validar y recargar la configuración

Comando:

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

**¿Qué hace?**

Aplica los cambios de seguridad.

## 8.3. Cambiar los propietarios de los directorios web

Comando:

```bash
sudo chown -R www-data:www-data /var/www/sitio1 /var/www/sitio2
```

**¿Qué hace?**

Asigna al usuario y grupo `www-data` la propiedad de las dos carpetas web y de su contenido.

`www-data` es el usuario que utiliza Apache para servir las páginas.

## 8.4. Configurar los permisos de los directorios

Comando:

```bash
sudo find /var/www/sitio1 -type d -exec chmod 755 {} \;
```

**¿Qué hace?**

Busca los directorios de `sitio1` y les asigna permisos 755.

Para el segundo sitio:

```bash
sudo find /var/www/sitio2 -type d -exec chmod 755 {} \;
```

Los permisos 755 permiten al propietario leer, escribir y acceder al directorio, mientras que los demás usuarios pueden leer y acceder.

## 8.5. Configurar los permisos de los archivos

Comando:

```bash
sudo find /var/www/sitio1 -type f -exec chmod 644 {} \;
```

**¿Qué hace?**

Busca los archivos de `sitio1` y les asigna permisos 644.

Para el segundo sitio:

```bash
sudo find /var/www/sitio2 -type f -exec chmod 644 {} \;
```

Los permisos 644 permiten al propietario leer y escribir, mientras que los demás usuarios solamente pueden leer.

## 8.6. Desactivar el listado de directorios

Esta directiva se escribe dentro de la configuración de cada VirtualHost. No se ejecuta directamente en la terminal.

Abrimos el primer sitio:

```bash
sudo nano /etc/apache2/sites-available/sitio1.conf
```

Dentro de `<VirtualHost *:80>` añadimos:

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

## 8.7. Validar y comprobar el servicio

Comando:

```bash
sudo apachectl configtest
```

Resultado esperado:

```text
Syntax OK
```

Recargamos Apache:

```bash
sudo systemctl reload apache2
```

Comprobamos el estado:

```bash
sudo systemctl is-active apache2
```

Resultado esperado:

```text
active
```

## 8.8. Comprobar que Apache oculta su versión

**Dónde:** Ubuntu Server.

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

# 9. AUTENTICACIÓN DE USUARIOS

## 9.1. Crear la carpeta privada

Dónde: Ubuntu Server.

Comando:

```bash
sudo mkdir -p /var/www/sitio1/privado
```

**¿Qué hace?**

Crea un directorio privado dentro del primer sitio web.

## 9.2. Crear su página principal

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

## 9.3. Instalar las herramientas de autenticación

Comando:

```bash
sudo apt install apache2-utils -y
```

**¿Qué hace?**

Instala herramientas adicionales de Apache, entre ellas `htpasswd`, que permite crear usuarios y guardar sus contraseñas mediante hashes.

## 9.4. Comprobar si existe el archivo de contraseñas

Comando:

```bash
sudo test -f /etc/apache2/.htpasswd && echo "EXISTE" || echo "NO EXISTE"
```

**¿Qué hace?**

Comprueba si existe el archivo donde Apache guardará los usuarios y sus hashes de contraseña.

Si muestra `NO EXISTE`, tendremos que crearlo.

## 9.5. Crear el usuario alumno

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

No debemos compartir el archivo `.htpasswd` ni sus contraseñas.

## 9.6. Configurar la autenticación en sitio1.conf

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

Guardamos con `Ctrl + O`, `Enter` y `Ctrl + X`.

## 9.7. Validar la configuración y recargar Apache

Comando:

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

**¿Qué hace?**

Aplica los cambios de autenticación.

## 9.8. Probar el acceso sin credenciales desde Linux Mint

**Dónde:** terminal LOCAL de Linux Mint.

Comando:

```bash
curl -I -H "Host: sitio1.local" http://192.168.0.35/privado/
```

**¿Qué hace?**

Intenta acceder a la carpeta privada sin proporcionar credenciales.

Resultado esperado:

```text
HTTP/1.1 401 Unauthorized
```

Esto demuestra que Apache exige autenticación.

## 9.9. Comprobar el acceso con usuario y contraseña

Comando:

```bash
curl -u alumno -I -H "Host: sitio1.local" http://192.168.0.35/privado/
```

**¿Qué hace?**

Solicita la contraseña del usuario `alumno` y comprueba el acceso autenticado.

Resultado esperado:

```text
HTTP/1.1 200 OK
```

Importante: la autenticación Basic sobre HTTP no cifra las credenciales durante el transporte. Para utilizarla de forma segura debemos acceder mediante HTTPS.

---

# 10. PHP Y JAVASCRIPT

## 10.1. Comprobar si PHP está instalado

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

## 10.2. Comprobar el módulo PHP de Apache

Comando:

```bash
apache2ctl -M | grep -i php
```

**¿Qué hace?**

Busca el módulo PHP entre los módulos cargados por Apache.

Resultado observado:

```text
php_module (shared)
```

Esto confirma que Apache reconoce el módulo PHP.

## 10.3. Instalar PHP si no está disponible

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

## 10.4. Crear la página fecha.php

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

Guardamos con `Ctrl + O`, `Enter` y `Ctrl + X`.

## 10.5. Comprobar PHP desde Linux Mint

**Dónde:** terminal LOCAL de Linux Mint.

Comando:

```bash
curl -H "Host: sitio1.local" http://192.168.0.35/fecha.php
```

**¿Qué hace?**

Solicita la página PHP al servidor e indica a Apache que queremos acceder al primer VirtualHost.

Resultado esperado:

Aparece el título y la fecha y hora generadas por PHP.

Esto demuestra que PHP se ejecuta en el servidor.

## 10.6. Crear una página con JavaScript

Dónde: Ubuntu Server.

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

## 10.7. Comprobar JavaScript

Desde la terminal LOCAL de Linux Mint ejecutamos:

```bash
curl -H "Host: sitio1.local" http://192.168.0.35/reloj.html
```

**¿Qué hace?**

Comprueba que el servidor entrega correctamente el archivo HTML.

Para comprobar que JavaScript se ejecuta realmente debemos abrir la página en un navegador.

Como no tenemos permisos para configurar `/etc/hosts`, podemos utilizar la IP del servidor si el primer VirtualHost es el predeterminado:

```text
http://192.168.0.35/reloj.html
```

En nuestra configuración, `sitio1.local` era el VirtualHost predeterminado del puerto 80.

Resultado esperado:

La fecha y hora aparecen en pantalla y se actualizan automáticamente cada segundo.

**Diferencia entre PHP y JavaScript:**

- PHP se ejecuta en el servidor.
- JavaScript se ejecuta en el navegador del cliente.

---

# 11. GESTIÓN DE MÓDULOS DE APACHE

## 11.1. Consultar los módulos cargados

Dónde: Ubuntu Server.

Comando:

```bash
sudo apache2ctl -M
```

**¿Qué hace?**

Muestra los módulos cargados actualmente por Apache.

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

## 11.2. Activar el módulo mod_rewrite

Comando:

```bash
sudo a2enmod rewrite
```

**¿Qué hace?**

Habilita mod_rewrite, que permite modificar y redirigir direcciones URL mediante reglas de Apache.

## 11.3. Comprobar que mod_rewrite está cargado

Comando:

```bash
sudo apache2ctl -M | grep rewrite
```

Resultado esperado:

```text
rewrite_module (shared)
```

## 11.4. Activar el módulo SSL

Comando:

```bash
sudo a2enmod ssl
```

**¿Qué hace?**

Habilita el módulo SSL de Apache para poder utilizar conexiones HTTPS.

## 11.5. Validar y recargar Apache

Comando:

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

**¿Qué hace?**

Aplica los cambios de configuración.

## 11.6. Comprobar los módulos SSL y rewrite

Comando:

```bash
sudo apache2ctl -M | grep -E 'ssl|rewrite'
```

Resultado esperado:

```text
rewrite_module (shared)
ssl_module (shared)
```

---

# 12. CONFIGURACIÓN HTTPS

## 12.1. ¿Qué es HTTPS?

HTTPS es la versión segura de HTTP.

Utiliza TLS para cifrar la comunicación entre el navegador y el servidor.

En nuestra práctica configuramos HTTPS mediante un certificado autofirmado para `sitio1.local`.

## 12.2. Crear el certificado autofirmado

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

## 12.3. Proteger la clave privada

Comando:

```bash
sudo chmod 600 /etc/ssl/private/sitio1.local.key
```

**¿Qué hace?**

Limita los permisos de la clave privada para que solamente su propietario pueda leerla y modificarla.

La clave privada nunca debe publicarse en GitHub.

## 12.4. Comprobar que existen los archivos

Comando:

```bash
sudo ls -l /etc/ssl/certs/sitio1.local.crt /etc/ssl/private/sitio1.local.key
```

**¿Qué hace?**

Comprueba que se han creado el certificado y su clave privada.

## 12.5. Crear la configuración HTTPS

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

Guardamos con `Ctrl + O`, `Enter` y `Ctrl + X`.

## 12.6. Habilitar el sitio HTTPS

Comando:

```bash
sudo a2ensite sitio1-ssl.conf
```

**¿Qué hace?**

Habilita el VirtualHost SSL para que Apache pueda servir nuestro sitio por HTTPS.

## 12.7. Validar la configuración

Comando:

```bash
sudo apachectl configtest
```

Resultado esperado:

```text
Syntax OK
```

## 12.8. Recargar Apache

Comando:

```bash
sudo systemctl reload apache2
```

**¿Qué hace?**

Aplica la nueva configuración HTTPS sin detener completamente Apache.

## 12.9. Comprobar HTTPS desde Ubuntu Server

Comando:

```bash
curl -k -I --resolve sitio1.local:443:127.0.0.1 https://sitio1.local/
```

**¿Qué hace?**

Realiza una petición HTTPS al servidor local utilizando el nombre `sitio1.local`.

- `curl`: realiza una petición HTTP o HTTPS.
- `-k`: permite aceptar el certificado autofirmado sin verificar su confianza.
- `-I`: muestra las cabeceras de respuesta.
- `--resolve`: fuerza la resolución del dominio hacia la IP indicada para esta petición.

Resultado obtenido:

```text
HTTP/1.1 200 OK
Server: Apache
```

Esto confirma que el VirtualHost HTTPS funciona localmente.

## 12.10. Comprobar HTTPS desde Linux Mint sin modificar hosts

**Dónde:** terminal LOCAL de Linux Mint.

Comando:

```bash
curl -k -I --resolve sitio1.local:443:192.168.0.35 https://sitio1.local/
```

**¿Qué hace?**

Realiza una petición HTTPS desde Linux Mint utilizando el nombre del sitio, pero obligando a curl a conectarse a la IP del servidor.

No modifica `/etc/hosts`.

Resultado esperado:

```text
HTTP/1.1 200 OK
Server: Apache
```

## 12.11. Comprobar la autenticación privada mediante HTTPS

Sin proporcionar credenciales:

```bash
curl -k -I --resolve sitio1.local:443:192.168.0.35 https://sitio1.local/privado/
```

**¿Qué hace?**

Intenta entrar en la carpeta privada sin identificarse.

Resultado esperado:

```text
HTTP/1.1 401 Unauthorized
```

Para probar el acceso autenticado:

```bash
curl -k -I -u alumno --resolve sitio1.local:443:192.168.0.35 https://sitio1.local/privado/
```

**¿Qué hace?**

Solicita la contraseña del usuario `alumno` y comprueba que puede acceder a la carpeta privada mediante HTTPS.

Resultado esperado:

```text
HTTP/1.1 200 OK
```

## 12.12. Comprobar desde el navegador

Si el DNS de la red del instituto no resuelve `sitio1.local`, el navegador no podrá localizarlo directamente por ese nombre.

Para abrirlo por su nombre necesitamos una resolución DNS configurada por el administrador de la red o permisos para modificar el archivo hosts.

Podemos seguir comprobando el funcionamiento mediante los comandos `curl --resolve` anteriores.

Importante: con un certificado autofirmado el navegador puede mostrar un aviso de privacidad. Es normal en este laboratorio, porque el certificado no está emitido por una autoridad certificadora reconocida.

---

# 13. ERRORES HABITUALES Y SOLUCIONES

## Error 1. Apache no arranca

Comando:

```bash
sudo systemctl status apache2
```

**¿Qué hace?**

Comprueba el estado del servicio.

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

**¿Qué hace?**

Busca errores en los archivos de configuración.

El resultado correcto es:

```text
Syntax OK
```

No debemos recargar Apache hasta resolver los errores.

## Error 3. Un sitio muestra la página equivocada

Comprobar los sitios habilitados:

```bash
ls -l /etc/apache2/sites-enabled/
```

**¿Qué hace?**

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

Si no tenemos permisos de administrador, no podremos modificar `/etc/hosts`.

En lugar de hacerlo, utilizamos:

```bash
curl -H "Host: sitio1.local" http://192.168.0.35
```

**¿Qué hace?**

Envía una petición al servidor indicando el nombre de VirtualHost que queremos probar.

También podemos utilizar:

```bash
curl --resolve sitio1.local:80:192.168.0.35 http://sitio1.local/
```

Esto fuerza la resolución del nombre solamente para esa petición.

## Error 5. Error 403 Forbidden

Comprobar los permisos:

```bash
ls -ld /var/www/sitio1
```

Comprobar también las reglas de acceso y la configuración de los directorios de Apache.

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
curl -k -I --resolve sitio1.local:443:192.168.0.35 https://sitio1.local/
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

# 14. COMPROBACIÓN FINAL DE LA PRÁCTICA

Antes de dar por terminada la práctica debemos comprobar:

- [ ] Apache2 está instalado y funcionando.
- [ ] La página predeterminada se ha comprobado.
- [ ] Los directorios principales de Apache existen.
- [ ] La configuración devuelve Syntax OK.
- [ ] El primer VirtualHost funciona.
- [ ] El segundo VirtualHost funciona.
- [ ] Linux Mint puede probar ambos sitios sin modificar `/etc/hosts`.
- [ ] Las medidas de seguridad están configuradas.
- [ ] La carpeta privada solicita autenticación.
- [ ] PHP funciona correctamente.
- [ ] JavaScript actualiza la hora del navegador.
- [ ] Los módulos necesarios están habilitados.
- [ ] HTTPS responde correctamente.
- [ ] La carpeta privada sigue protegida mediante HTTPS.

---

# 15. ¿CÓMO COMPROBAMOS QUE TODO FUNCIONA?

En este apartado tenemos los comandos y pruebas que debemos realizar para verificar cada parte de la práctica.

## 15.1. Comprobar que Apache funciona

**Dónde:** Ubuntu Server.

Comando:

```bash
sudo systemctl is-active apache2
```

Resultado esperado:

```text
active
```

## 15.2. Comprobar la página predeterminada

**Dónde:** navegador de Linux Mint.

Dirección:

```text
http://192.168.0.35
```

Debe mostrarse la página predeterminada de Apache antes de desactivar el sitio `000-default.conf`.

## 15.3. Comprobar la sintaxis

**Dónde:** Ubuntu Server.

Comando:

```bash
sudo apachectl configtest
```

Resultado esperado:

```text
Syntax OK
```

## 15.4. Comprobar el primer VirtualHost

**Dónde:** terminal local de Linux Mint.

Comando:

```bash
curl -H "Host: sitio1.local" http://192.168.0.35
```

Resultado esperado:

```html
<h1>sitio1.local</h1>
```

## 15.5. Comprobar el segundo VirtualHost

**Dónde:** terminal local de Linux Mint.

Comando:

```bash
curl -H "Host: sitio2.local" http://192.168.0.35
```

Resultado esperado:

```html
<h1>sitio2.local</h1>
```

## 15.6. Comprobar la seguridad de Apache

**Dónde:** Ubuntu Server.

Comando:

```bash
sudo grep -E '^(ServerTokens|ServerSignature|TraceEnable)' /etc/apache2/conf-available/security.conf
```

Resultado esperado:

```apache
ServerTokens Prod
ServerSignature Off
TraceEnable Off
```

Comprobar también que `Options -Indexes` aparece en ambos VirtualHosts:

```bash
grep -n 'Options -Indexes' /etc/apache2/sites-available/sitio1.conf /etc/apache2/sites-available/sitio2.conf
```

## 15.7. Comprobar la autenticación HTTP

**Dónde:** terminal local de Linux Mint.

Sin credenciales:

```bash
curl -I -H "Host: sitio1.local" http://192.168.0.35/privado/
```

Resultado esperado:

```text
HTTP/1.1 401 Unauthorized
```

Con credenciales:

```bash
curl -u alumno -I -H "Host: sitio1.local" http://192.168.0.35/privado/
```

Resultado esperado:

```text
HTTP/1.1 200 OK
```

## 15.8. Comprobar PHP

**Dónde:** terminal local de Linux Mint.

Comando:

```bash
curl -H "Host: sitio1.local" http://192.168.0.35/fecha.php
```

Debe aparecer la fecha y hora generadas por PHP.

## 15.9. Comprobar JavaScript

**Dónde:** navegador de Linux Mint.

Si el primer VirtualHost es el predeterminado, podemos probar:

```text
http://192.168.0.35/reloj.html
```

La hora debe actualizarse automáticamente cada segundo.

## 15.10. Comprobar los módulos

**Dónde:** Ubuntu Server.

Comando:

```bash
sudo apache2ctl -M | grep -E 'php|rewrite|ssl'
```

Debemos encontrar:

```text
php_module (shared)
rewrite_module (shared)
ssl_module (shared)
```

## 15.11. Comprobar HTTPS

**Dónde:** terminal local de Linux Mint.

Comando:

```bash
curl -k -I --resolve sitio1.local:443:192.168.0.35 https://sitio1.local/
```

Resultado esperado:

```text
HTTP/1.1 200 OK
```

## 15.12. Comprobar la carpeta privada mediante HTTPS

Sin credenciales:

```bash
curl -k -I --resolve sitio1.local:443:192.168.0.35 https://sitio1.local/privado/
```

Resultado esperado:

```text
HTTP/1.1 401 Unauthorized
```

Con credenciales:

```bash
curl -k -I -u alumno --resolve sitio1.local:443:192.168.0.35 https://sitio1.local/privado/
```

Resultado esperado:

```text
HTTP/1.1 200 OK
```

---

# 16. RESUMEN DE COMANDOS IMPORTANTES PARA EL EXAMEN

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
| `sudo apache2ctl -S` | Muestra los VirtualHosts |
| `sudo a2ensite sitio1.conf` | Habilita un sitio |
| `sudo a2dissite sitio1.conf` | Deshabilita un sitio |
| `sudo a2enmod rewrite` | Habilita un módulo |
| `sudo a2enmod ssl` | Habilita SSL |
| `sudo mkdir -p` | Crea directorios |
| `sudo nano` | Edita archivos |
| `sudo chown` | Cambia propietarios |
| `sudo chmod` | Cambia permisos |
| `curl -I` | Consulta cabeceras HTTP |
| `curl -H "Host:..."` | Prueba un VirtualHost mediante una cabecera |
| `curl --resolve` | Fuerza la resolución de un nombre para una petición |
| `sudo htpasswd` | Gestiona usuarios de autenticación |

---

# 17. CONCLUSIÓN

En esta práctica hemos instalado y configurado Apache2 en Ubuntu Server, administrándolo desde Linux Mint mediante una conexión SSH.

Hemos creado dos sitios virtuales independientes, configurado medidas básicas de seguridad y protegido una carpeta mediante autenticación.

También hemos instalado PHP, creado páginas con PHP y JavaScript, gestionado módulos y configurado HTTPS mediante un certificado autofirmado.

Finalmente, hemos aprendido a comprobar los sitios virtuales desde Linux Mint sin necesidad de modificar el archivo `/etc/hosts` ni disponer de permisos de administrador en el ordenador cliente.
