# PRÁCTICA 03 – CONFIGURACIÓN DE ALIAS EN VIRTUALHOST

## 1. Objetivo de la práctica

Ampliar la configuración de los VirtualHosts de Apache2 para permitir que un mismo sitio web pueda responder a varios nombres de dominio.

Durante esta práctica aprenderemos a:

- Consultar los VirtualHosts configurados en Apache.
- Revisar la configuración de un sitio virtual.
- Añadir un alias mediante la directiva ServerAlias.
- Validar y aplicar los cambios.
- Comprobar que Apache reconoce el nuevo alias.
- Probar los VirtualHosts desde Linux Mint sin permisos de administrador.
- Verificar que el resto de sitios continúa funcionando correctamente.

---

# 2. ENTORNO DE TRABAJO

## 2.1. Identificar los equipos

En esta práctica utilizamos dos máquinas:

**Linux Mint:** ordenador cliente desde el que iniciamos la conexión SSH y realizamos las comprobaciones.

**Ubuntu Server:** servidor donde modificamos la configuración de Apache2.

Datos utilizados:

| Elemento | Valor |
|---|---|
| Sistema cliente | Linux Mint |
| Sistema servidor | Ubuntu Server |
| Usuario del servidor | josep |
| Dirección IP | 192.168.0.35 |
| Primer VirtualHost | sitio1.local |
| Segundo VirtualHost | sitio2.local |
| Nuevo alias | www.sitio1.local |
| Puerto HTTP | 80 |

Importante: la dirección IP puede cambiar dependiendo de la red.

## 2.2. Conectarnos a Ubuntu Server mediante SSH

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

A partir de este momento estamos dentro de Ubuntu Server y podemos administrar Apache.

---

# 3. CONSULTAR LOS VIRTUALHOSTS EXISTENTES

## 3.1. Mostrar los VirtualHosts configurados

**Dónde:** Ubuntu Server mediante SSH.

Comando:

```bash
sudo apache2ctl -S
```

**¿Qué hace?**

Muestra los VirtualHosts que Apache tiene configurados, sus nombres, puertos y archivos asociados.

En nuestra práctica encontramos:

| VirtualHost | Puerto |
|---|---:|
| sitio1.local | 80 |
| sitio2.local | 80 |
| sitio1.local | 443 |

También observamos que:

- `sitio1.local` es el VirtualHost predeterminado del puerto 80.
- `sitio2.local` comparte el puerto 80 con el primero.
- `sitio1.local` tiene también una configuración HTTPS en el puerto 443.

Resultado observado:

```text
*:443 sitio1.local
*:80 is a NameVirtualHost
    default server sitio1.local
    port 80 namevhost sitio1.local
    port 80 namevhost sitio2.local
```

El aviso `AH00558` que puede aparecer indica que Apache no tiene configurado un ServerName global. No significa que la configuración esté rota.

---

# 4. CONSULTAR LA CONFIGURACIÓN DEL PRIMER VIRTUALHOST

## 4.1. Mostrar el archivo de configuración

**Dónde:** Ubuntu Server mediante SSH.

Comando:

```bash
sudo cat /etc/apache2/sites-available/sitio1.conf
```

**¿Qué hace?**

Muestra el contenido completo del archivo de configuración del primer VirtualHost sin modificarlo.

En nuestro archivo encontramos estas directivas:

```apache
<VirtualHost *:80>
    ServerName sitio1.local

    ServerAdmin webmaster@localhost
    DocumentRoot /var/www/sitio1

    ErrorLog ${APACHE_LOG_DIR}/sitio1_error.log
    CustomLog ${APACHE_LOG_DIR}/sitio1_access.log combined

    Options -Indexes

    <Directory /var/www/sitio1/privado>
        AuthType Basic
        AuthName "Zona privada"
        AuthUserFile /etc/apache2/.htpasswd
        Require valid-user
    </Directory>
</VirtualHost>
```

**Explicación de las directivas principales:**

- `VirtualHost *:80`: configura el sitio para escuchar en el puerto HTTP 80.
- `ServerName`: establece el nombre principal del sitio.
- `ServerAdmin`: indica el correo del administrador.
- `DocumentRoot`: indica dónde están los archivos de la página web.
- `ErrorLog`: guarda los errores del sitio.
- `CustomLog`: guarda los registros de acceso.
- `Options -Indexes`: desactiva los listados automáticos de directorios.
- `<Directory>`: configura la protección de la carpeta privada.

---

# 5. AÑADIR UN ALIAS AL PRIMER VIRTUALHOST

## 5.1. Abrir el archivo de configuración

**Dónde:** Ubuntu Server mediante SSH.

Comando:

```bash
sudo nano /etc/apache2/sites-available/sitio1.conf
```

**¿Qué hace?**

Abre el archivo de configuración del primer VirtualHost utilizando el editor Nano.

## 5.2. Añadir ServerAlias

Buscamos la siguiente línea:

```apache
ServerName sitio1.local
```

Justo debajo añadimos:

```apache
ServerAlias www.sitio1.local
```

La parte principal de la configuración queda así:

```apache
<VirtualHost *:80>
    ServerName sitio1.local
    ServerAlias www.sitio1.local

    ServerAdmin webmaster@localhost
    DocumentRoot /var/www/sitio1
```

**¿Qué hace ServerAlias?**

Permite que un mismo VirtualHost responda a otros nombres de dominio además del nombre principal definido mediante `ServerName`.

En nuestro caso:

| Directiva | Nombre |
|---|---|
| ServerName | sitio1.local |
| ServerAlias | www.sitio1.local |

Esto permite que los dos nombres muestren la misma página web.

## 5.3. Guardar los cambios

En Nano pulsamos:

1. `Ctrl + O` para guardar.
2. `Enter` para confirmar.
3. `Ctrl + X` para salir.

---

# 6. VALIDAR LA CONFIGURACIÓN

## 6.1. Comprobar que no existen errores

**Dónde:** Ubuntu Server mediante SSH.

Comando:

```bash
sudo apachectl configtest
```

**¿Qué hace?**

Comprueba que los archivos de configuración de Apache tienen una sintaxis correcta.

Resultado esperado:

```text
Syntax OK
```

No debemos continuar si aparece algún error de configuración.

---

# 7. RECARGAR APACHE

## 7.1. Aplicar los cambios

**Dónde:** Ubuntu Server mediante SSH.

Comando:

```bash
sudo systemctl reload apache2
```

**¿Qué hace?**

Recarga la configuración de Apache para aplicar el nuevo alias sin detener completamente el servicio.

No debe aparecer ningún mensaje de error.

---

# 8. COMPROBAR QUE APACHE RECONOCE EL ALIAS

## 8.1. Consultar nuevamente los VirtualHosts

**Dónde:** Ubuntu Server mediante SSH.

Comando:

```bash
sudo apache2ctl -S
```

**¿Qué hace?**

Muestra los VirtualHosts configurados para comprobar que Apache sigue reconociendo los sitios.

## 8.2. Comprobar ServerName y ServerAlias

Comando:

```bash
sudo grep -E 'ServerName|ServerAlias' /etc/apache2/sites-available/sitio1.conf
```

**¿Qué hace?**

Busca y muestra las directivas ServerName y ServerAlias del primer sitio.

Resultado esperado:

```apache
ServerName sitio1.local
ServerAlias www.sitio1.local
```

Esto confirma que el alias está escrito en el archivo correcto.

---

# 9. PROBAR EL NUEVO ALIAS DESDE UBUNTU SERVER

## 9.1. Enviar una petición utilizando Host

**Dónde:** Ubuntu Server mediante SSH.

Comando:

```bash
curl -H "Host: www.sitio1.local" http://localhost
```

**¿Qué hace?**

Envía una petición HTTP a Apache indicando que queremos visitar `www.sitio1.local`.

La opción `-H` permite enviar una cabecera HTTP personalizada.

Resultado esperado:

```html
<h1>sitio1.local</h1>
```

Esto demuestra que el alias dirige al mismo VirtualHost que el dominio principal.

---

# 10. COMPROBAR EL ALIAS DESDE LINUX MINT SIN PERMISOS DE ADMINISTRADOR

## 10.1. ¿Por qué no modificamos /etc/hosts?

En el ordenador del instituto utilizamos Linux Mint sin permisos de administrador.

Por tanto, no podemos modificar directamente el archivo:

```text
/etc/hosts
```

Normalmente, para acceder a un dominio local desde el navegador necesitamos que su nombre pueda resolverse a una dirección IP.

Como no tenemos permisos para modificar ese archivo, utilizaremos `curl` indicando manualmente el nombre del VirtualHost.

Esto nos permite realizar las pruebas sin cambiar la configuración del sistema.

## 10.2. Comprobar el alias desde Linux Mint

**Dónde:** terminal LOCAL de Linux Mint, fuera de SSH.

Comando:

```bash
curl -H "Host: www.sitio1.local" http://192.168.0.35
```

**¿Qué hace?**

Envía una petición HTTP directamente a la dirección IP del servidor, indicando mediante la cabecera Host que queremos acceder a `www.sitio1.local`.

No necesita permisos de administrador.

Resultado esperado:

```html
<h1>sitio1.local</h1>
```

Esto demuestra que Apache reconoce el nuevo alias desde otro ordenador de la red.

## 10.3. Otra forma de realizar la comprobación

**Dónde:** terminal LOCAL de Linux Mint.

Comando:

```bash
curl --resolve www.sitio1.local:80:192.168.0.35 http://www.sitio1.local
```

**¿Qué hace?**

Indica a curl que, para esta petición, el dominio `www.sitio1.local` debe dirigirse a la IP `192.168.0.35`.

No modifica el archivo hosts ni la configuración de red de Linux Mint.

Resultado esperado:

```html
<h1>sitio1.local</h1>
```

---

# 11. COMPROBAR QUE LOS DEMÁS SITIOS SIGUEN FUNCIONANDO

## 11.1. Comprobar el segundo VirtualHost

**Dónde:** terminal LOCAL de Linux Mint.

Comando:

```bash
curl -H "Host: sitio2.local" http://192.168.0.35
```

**¿Qué hace?**

Realiza una petición al servidor indicando que queremos visitar el segundo sitio virtual.

Resultado esperado:

```html
<h1>sitio2.local</h1>
```

Esto confirma que añadir el alias al primer VirtualHost no ha afectado al funcionamiento del segundo.

## 11.2. Comprobar el nombre principal del primer sitio

Comando:

```bash
curl -H "Host: sitio1.local" http://192.168.0.35
```

**¿Qué hace?**

Comprueba que el nombre principal continúa funcionando después de añadir el alias.

Resultado esperado:

```html
<h1>sitio1.local</h1>
```

---

# 12. COMPROBAR EL ALIAS DESDE UN NAVEGADOR

Para abrir directamente:

```text
http://www.sitio1.local
```

Linux Mint necesita poder resolver ese nombre.

Esto se puede conseguir mediante:

- Un servidor DNS que tenga configurado el alias.
- Una entrada en el archivo `/etc/hosts` añadida por un administrador.

Como en el ordenador del instituto no tenemos permisos de administrador y no hemos configurado un DNS para ese dominio, utilizaremos las comprobaciones mediante curl.

Si el nombre estuviera configurado en la resolución de nombres, el navegador mostraría la misma página que `sitio1.local`.

Importante: no debemos confundir la comprobación del VirtualHost con la resolución DNS. Apache puede reconocer correctamente el alias aunque el ordenador cliente todavía no sepa resolver su nombre.

---

# 13. ERRORES HABITUALES Y SOLUCIONES

## Error 1. Apache muestra un error de sintaxis

Comando:

```bash
sudo apachectl configtest
```

**¿Qué hace?**

Comprueba los archivos de configuración de Apache.

Debemos buscar errores de escritura, directivas mal colocadas o etiquetas sin cerrar.

Resultado correcto:

```text
Syntax OK
```

## Error 2. El alias muestra una página incorrecta

Comando:

```bash
sudo apache2ctl -S
```

**¿Qué hace?**

Permite consultar los VirtualHosts existentes y comprobar qué configuración utiliza Apache.

También podemos revisar las directivas del primer sitio:

```bash
sudo grep -E 'ServerName|ServerAlias' /etc/apache2/sites-available/sitio1.conf
```

Resultado esperado:

```apache
ServerName sitio1.local
ServerAlias www.sitio1.local
```

## Error 3. Linux Mint no puede resolver el alias

Si el ordenador no tiene permisos de administrador, no intentaremos modificar `/etc/hosts`.

En su lugar utilizaremos:

```bash
curl -H "Host: www.sitio1.local" http://192.168.0.35
```

Así comprobamos el funcionamiento del alias sin cambiar la configuración de red del equipo.

## Error 4. Apache no aplica los cambios

Primero validamos:

```bash
sudo apachectl configtest
```

Si aparece `Syntax OK`, recargamos:

```bash
sudo systemctl reload apache2
```

## Error 5. No aparece la página del sitio2

Comprobamos el segundo VirtualHost:

```bash
curl -H "Host: sitio2.local" http://192.168.0.35
```

Si muestra la página correcta, el segundo sitio sigue funcionando.

---

# 14. COMPROBACIÓN FINAL DE LA PRÁCTICA

Antes de dar por terminada la práctica debemos comprobar:

- [ ] Podemos conectarnos a Ubuntu Server desde Linux Mint mediante SSH.
- [ ] Apache reconoce los VirtualHosts existentes.
- [ ] Hemos consultado la configuración de sitio1.local.
- [ ] Hemos añadido ServerAlias.
- [ ] La configuración devuelve Syntax OK.
- [ ] Apache se ha recargado correctamente.
- [ ] Apache reconoce el alias www.sitio1.local.
- [ ] El alias muestra la página del primer sitio.
- [ ] El nombre principal sitio1.local sigue funcionando.
- [ ] El segundo sitio sitio2.local sigue funcionando.
- [ ] Podemos realizar las comprobaciones desde Linux Mint sin modificar /etc/hosts.

---

# 15. ¿CÓMO COMPROBAMOS QUE TODO FUNCIONA?

En este apartado tenemos los comandos y pruebas que debemos realizar para verificar cada parte de la práctica.

## 15.1. Comprobar los VirtualHosts

Dónde: Ubuntu Server mediante SSH.

```bash
sudo apache2ctl -S
```

Comprueba que Apache reconoce los sitios y sus puertos.

## 15.2. Comprobar el alias configurado

Dónde: Ubuntu Server mediante SSH.

```bash
sudo grep -E 'ServerName|ServerAlias' /etc/apache2/sites-available/sitio1.conf
```

Debe mostrar:

```apache
ServerName sitio1.local
ServerAlias www.sitio1.local
```

## 15.3. Comprobar la sintaxis

Dónde: Ubuntu Server mediante SSH.

```bash
sudo apachectl configtest
```

Resultado esperado:

```text
Syntax OK
```

## 15.4. Comprobar el primer sitio desde Linux Mint

Dónde: terminal LOCAL de Linux Mint.

```bash
curl -H "Host: sitio1.local" http://192.168.0.35
```

Resultado esperado:

```html
<h1>sitio1.local</h1>
```

## 15.5. Comprobar el alias desde Linux Mint

Dónde: terminal LOCAL de Linux Mint.

```bash
curl -H "Host: www.sitio1.local" http://192.168.0.35
```

Resultado esperado:

```html
<h1>sitio1.local</h1>
```

## 15.6. Comprobar el segundo sitio desde Linux Mint

Dónde: terminal LOCAL de Linux Mint.

```bash
curl -H "Host: sitio2.local" http://192.168.0.35
```

Resultado esperado:

```html
<h1>sitio2.local</h1>
```

Si las tres pruebas devuelven sus contenidos correspondientes, hemos comprobado que Apache distingue correctamente los VirtualHosts y el alias.

---

# 16. RESUMEN DE COMANDOS IMPORTANTES PARA EL EXAMEN

| Comando | Función |
|---|---|
| `sudo apache2ctl -S` | Muestra los VirtualHosts |
| `sudo cat archivo` | Muestra el contenido de un archivo |
| `sudo nano archivo` | Edita un archivo |
| `sudo grep patrón archivo` | Busca texto dentro de un archivo |
| `sudo apachectl configtest` | Comprueba la sintaxis |
| `sudo systemctl reload apache2` | Recarga Apache |
| `curl -H "Host:..."` | Prueba un VirtualHost mediante una cabecera personalizada |
| `curl --resolve` | Fuerza la resolución de un nombre para una petición |
| `ssh usuario@IP` | Establece una conexión SSH |

---

# 17. CONCLUSIÓN

En esta práctica hemos ampliado la configuración de VirtualHosts de Apache2 mediante la directiva ServerAlias.

Hemos conseguido que el primer sitio web responda tanto a `sitio1.local` como a `www.sitio1.local`, manteniendo el funcionamiento independiente de `sitio2.local`.

También hemos aprendido a comprobar los VirtualHosts mediante curl, incluyendo pruebas desde Linux Mint sin necesidad de permisos de administrador.

Con esta práctica comprendemos cómo Apache utiliza la cabecera Host para seleccionar el sitio web que debe mostrar cuando varios dominios comparten una misma dirección IP y un mismo puerto.
