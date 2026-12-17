# GUÍA COMPLETA APACHE2 — 2.º SMR
## Examen de recuperación de Aplicaciones Web

Esta guía sirve para preparar la configuración de dos páginas web en un mismo servidor Apache2: una pública y otra privada protegida mediante contraseña.

---

# 1. DATOS DEL EXAMEN

Antes de empezar, sustituye los siguientes marcadores por los datos de tu número de lista:

| Marcador | Significado |
|---|---|
| `EMPRESA` | Nombre de la empresa |
| `CARPETA` | Nombre de la empresa en minúsculas |
| `DOMINIO` | Dominio asignado |
| `PUERTO` | Puerto asignado |
| `PAGINA` | Nombre del archivo de la web privada |
| `USUARIO` | Usuario asignado |

Ejemplo del número 14:

- Empresa: Nube
- Carpeta: nube
- Dominio: www.nube.test
- Puerto: 7014
- Página: interno.html
- Usuario: emp14
- Contraseña: ApacheRecu
- Carpeta principal: `/var/www/nube`

**IMPORTANTE:** No escribas literalmente los marcadores. Sustitúyelos por tus datos.

---

# 2. NIVEL 0 — PREPARAR EL SERVIDOR

Ejecutar el script de preparación:

```bash
sudo bash preparar_examen.sh
```

Explicación:
- `sudo`: ejecuta el comando con permisos de administrador.
- `bash`: ejecuta un archivo de instrucciones.
- `preparar_examen.sh`: script proporcionado para preparar el examen.

Comprobar los sitios habilitados:

```bash
ls -l /etc/apache2/sites-enabled/
```

Explicación:
- `ls`: muestra los archivos de una carpeta.
- `-l`: muestra información detallada.
- `sites-enabled`: contiene los sitios web habilitados en Apache.

Comprobar los VirtualHost:

```bash
sudo apache2ctl -S
```

Explicación:
- `apache2ctl`: herramienta de administración de Apache.
- `-S`: muestra los VirtualHost configurados.

---

# 3. NIVEL 1 — CREAR LA WEB PÚBLICA

## 3.1 Crear la carpeta

```bash
sudo mkdir -p /var/www/CARPETA/publica
```

Explicación:
- `mkdir`: crea una carpeta.
- `-p`: crea también las carpetas superiores si no existen.
- `/var/www/CARPETA/publica`: ubicación de la web pública.

## 3.2 Crear el archivo index.html

```bash
sudo nano /var/www/CARPETA/publica/index.html
```

Explicación:
- `nano`: abre un editor de texto desde la terminal.
- La ruta indica el archivo que queremos crear o modificar.

Contenido:

```html
<!DOCTYPE html>
<html>
<head>
    <title>Web pública</title>
</head>
<body>
    <h1>Bienvenidos a EMPRESA</h1>
</body>
</html>
```

Guardar con `Ctrl + O`, pulsar `Enter` y salir con `Ctrl + X`.

## 3.3 Crear el archivo de configuración

```bash
sudo nano /etc/apache2/sites-available/CARPETA.conf
```

Explicación:
- Abre el archivo de configuración del sitio.
- `sites-available`: contiene las configuraciones disponibles de Apache.

Contenido:

```apache
<VirtualHost *:80>
    ServerName DOMINIO
    DocumentRoot /var/www/CARPETA/publica

    <Directory /var/www/CARPETA/publica>
        Require all granted
    </Directory>
</VirtualHost>
```

Explicación de las directivas:

- `<VirtualHost *:80>`: crea un sitio virtual que escucha en el puerto 80.
- `ServerName`: establece el dominio de la página.
- `DocumentRoot`: indica dónde están guardados los archivos de la web.
- `<Directory>`: configura los permisos de acceso a una carpeta.
- `Require all granted`: permite el acceso a esa carpeta.

## 3.4 Habilitar el sitio

```bash
sudo a2ensite CARPETA.conf
```

Explicación:
- `a2ensite`: habilita un sitio web de Apache.
- El nombre indica qué configuración queremos activar.

## 3.5 Comprobar la configuración

```bash
sudo apache2ctl configtest
```

Explicación:
- Comprueba que los archivos de configuración no tengan errores de sintaxis.
- Si aparece `Syntax OK`, la configuración es correcta.

## 3.6 Recargar Apache

```bash
sudo systemctl reload apache2
```

Explicación:
- `systemctl`: administra los servicios de Linux.
- `reload`: recarga la configuración sin detener completamente Apache.
- `apache2`: nombre del servicio web.

Comprobar el estado:

```bash
sudo systemctl status apache2
```

Explicación:
- `status`: muestra el estado del servicio.
- `active (running)` indica que Apache está funcionando.

---

# 4. NIVEL 2 — CREAR LA WEB PRIVADA EN OTRO PUERTO

## 4.1 Crear la carpeta privada

```bash
sudo mkdir -p /var/www/CARPETA/privada
```

Explicación:
- Crea la carpeta donde estarán los archivos de la web privada.
- `-p` permite crear las carpetas superiores si hacen falta.

## 4.2 Crear la página privada

```bash
sudo nano /var/www/CARPETA/privada/PAGINA
```

Explicación:
- Abre el editor para crear la página privada.
- `PAGINA` se sustituye por el nombre asignado, por ejemplo `interno.html`.

Contenido:

```html
<!DOCTYPE html>
<html>
<head>
    <title>Zona privada</title>
</head>
<body>
    <h1>Área privada de EMPRESA</h1>
</body>
</html>
```

Guardar con `Ctrl + O`, `Enter` y salir con `Ctrl + X`.

## 4.3 Configurar el puerto

```bash
sudo nano /etc/apache2/ports.conf
```

Explicación:
- Abre el archivo donde Apache tiene configurados los puertos de escucha.

Asegurarse de que existe esta línea. Si no existe, añadirla:

```apache
Listen PUERTO
```

Explicación:
- `Listen`: indica a Apache que debe escuchar en ese puerto.
- `PUERTO`: se sustituye por el número asignado.

## 4.4 Añadir el segundo VirtualHost

```bash
sudo nano /etc/apache2/sites-available/CARPETA.conf
```

Explicación:
- Abre el mismo archivo de configuración que utilizamos para la web pública.
- No hace falta crear otro archivo de configuración.

Añadir debajo del primer VirtualHost:

```apache
<VirtualHost *:PUERTO>
    ServerName DOMINIO
    DocumentRoot /var/www/CARPETA/privada
    DirectoryIndex PAGINA

    <Directory /var/www/CARPETA/privada>
        Require all granted
    </Directory>
</VirtualHost>
```

Explicación:

- `<VirtualHost *:PUERTO>`: crea el segundo sitio virtual en el puerto asignado.
- `ServerName`: establece el mismo dominio que la web pública.
- `DocumentRoot`: indica la carpeta de la web privada.
- `DirectoryIndex`: indica qué archivo se muestra al entrar en la carpeta sin escribir su nombre.
- `<Directory>`: configura los permisos de la carpeta.
- `Require all granted`: permite el acceso a la carpeta.

## 4.5 Comprobar y recargar

```bash
sudo apache2ctl configtest
```

Explicación: comprueba que la configuración no tenga errores.

```bash
sudo systemctl reload apache2
```

Explicación: aplica los cambios realizados en Apache.

---

# 5. NIVEL 3 — PROTEGER LA WEB PRIVADA CON CONTRASEÑA

## 5.1 Instalar Apache2-utils

```bash
sudo apt install apache2-utils
```

Explicación:
- `apt`: administra los paquetes de Ubuntu.
- `install`: instala un programa.
- `apache2-utils`: paquete que incluye herramientas adicionales de Apache, como `htpasswd`.

## 5.2 Crear el usuario y la contraseña

```bash
sudo htpasswd -c /etc/apache2/.htpasswd-CARPETA USUARIO
```

Explicación:
- `htpasswd`: crea o modifica usuarios y contraseñas para Apache.
- `-c`: crea un archivo nuevo de contraseñas.
- `/etc/apache2/.htpasswd-CARPETA`: ubicación del archivo de credenciales.
- `USUARIO`: usuario asignado en el examen.

Cuando lo solicite, introducir la contraseña:

```text
ApacheRecu
```

IMPORTANTE: `-c` se utiliza al crear el archivo por primera vez. Si el archivo ya existe y quieres añadir usuarios, no uses `-c`, porque podrías sobrescribirlo.

## 5.3 Configurar la autenticación

```bash
sudo nano /etc/apache2/sites-available/CARPETA.conf
```

Explicación:
- Abre el archivo de configuración para modificar los permisos de la web privada.

Dentro del segundo VirtualHost, sustituir el bloque `<Directory>` por:

```apache
<Directory /var/www/CARPETA/privada>
    AuthType Basic
    AuthName "Zona privada"
    AuthUserFile /etc/apache2/.htpasswd-CARPETA
    Require valid-user
</Directory>
```

Explicación:

- `AuthType Basic`: activa la autenticación básica.
- `AuthName`: texto que aparece en la ventana de autenticación.
- `AuthUserFile`: indica dónde está guardado el archivo de usuarios y contraseñas.
- `Require valid-user`: permite entrar solamente a usuarios autenticados.

## 5.4 Comprobar y recargar Apache

```bash
sudo apache2ctl configtest
```

Explicación: comprueba que la configuración sea correcta.

```bash
sudo systemctl reload apache2
```

Explicación: recarga Apache para aplicar la protección con contraseña.

---

# 6. AVERIGUAR LA IP DEL SERVIDOR

```bash
hostname -I
```

Explicación:
- `hostname`: muestra información del equipo.
- `-I`: muestra las direcciones IP asignadas al servidor.

Apuntar la IP para utilizarla desde la segunda máquina virtual.

---

# 7. CONFIGURAR EL ARCHIVO HOSTS DE LA SEGUNDA MÁQUINA VIRTUAL

Abrir el archivo:

```bash
sudo nano /etc/hosts
```

Explicación:
- `/etc/hosts`: relaciona nombres de dominio con direcciones IP.
- `sudo`: permite modificar el archivo con permisos de administrador.

Añadir una línea con la IP del servidor y el dominio:

```text
IP_SERVIDOR DOMINIO
```

Ejemplo:

```text
192.168.1.50 www.nube.test
```

Sustituir la IP y el dominio por los datos reales.

Guardar con `Ctrl + O`, pulsar `Enter` y salir con `Ctrl + X`.

---

# 8. COMPROBAR LAS DOS WEBS

En el navegador de la segunda máquina virtual:

**Web pública:**

```text
http://DOMINIO
```

Debe mostrar:

`Bienvenidos a EMPRESA`

**Web privada:**

```text
http://DOMINIO:PUERTO/
```

Debe aparecer una ventana solicitando usuario y contraseña.

Credenciales:

- Usuario: el asignado en el examen.
- Contraseña: `ApacheRecu`.

---

# 9. COMPROBACIONES DESDE LA TERMINAL

## Comprobar la web pública

```bash
curl http://localhost
```

Explicación:
- `curl`: realiza peticiones HTTP desde la terminal.
- `localhost`: se refiere al propio servidor.
- Muestra la respuesta de la página pública.

## Comprobar la web privada sin contraseña

```bash
curl -I http://localhost:PUERTO/
```

Explicación:
- `-I`: solicita únicamente las cabeceras HTTP.
- Sin credenciales, debería aparecer `401 Unauthorized`, indicando que se necesita autenticación.

## Comprobar el servicio Apache

```bash
sudo systemctl status apache2
```

Explicación: muestra si Apache está funcionando.

## Comprobar los VirtualHost

```bash
sudo apache2ctl -S
```

Explicación: muestra los sitios virtuales y los puertos configurados.

---

# 10. TABLA DE COMANDOS IMPORTANTES

| Comando | Función |
|---|---|
| `sudo` | Ejecutar como administrador. |
| `bash` | Ejecutar scripts de Bash. |
| `mkdir -p` | Crear carpetas. |
| `nano` | Editar archivos. |
| `ls -l` | Listar archivos con detalles. |
| `a2ensite` | Habilitar un sitio Apache. |
| `a2dissite` | Deshabilitar un sitio Apache. |
| `apache2ctl configtest` | Comprobar errores de configuración. |
| `apache2ctl -S` | Mostrar los VirtualHost. |
| `systemctl reload apache2` | Recargar Apache. |
| `systemctl status apache2` | Consultar el estado de Apache. |
| `hostname -I` | Consultar la IP del servidor. |
| `curl` | Probar una web desde la terminal. |
| `htpasswd` | Crear usuarios y contraseñas. |
| `apt install` | Instalar programas. |

---

# 11. RESUMEN DEL ORDEN DE TRABAJO

1. Ejecutar el script de preparación.
2. Comprobar los sitios habilitados.
3. Crear la carpeta pública.
4. Crear `index.html`.
5. Crear el archivo `.conf`.
6. Configurar el VirtualHost del puerto 80.
7. Habilitar el sitio.
8. Comprobar la configuración y recargar Apache.
9. Crear la carpeta privada.
10. Crear la página privada.
11. Configurar `Listen` en `ports.conf`.
12. Añadir el segundo VirtualHost.
13. Comprobar y recargar Apache.
14. Instalar `apache2-utils`.
15. Crear el usuario y la contraseña.
16. Configurar la autenticación básica.
17. Comprobar y recargar Apache.
18. Averiguar la IP del servidor.
19. Modificar `/etc/hosts` en la segunda máquina virtual.
20. Probar ambas páginas desde el navegador.

**IMPORTANTE:** Esta documentación es para preparar y estudiar la práctica. Durante el examen, respeta las normas del profesor sobre los materiales que puedes consultar.
