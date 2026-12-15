# PRÁCTICA 01 – PREPARACIÓN DEL SERVIDOR UBUNTU

## 1. Objetivo de la práctica

Preparar una máquina virtual con Ubuntu Server para poder administrarla remotamente desde un ordenador con Linux Mint mediante SSH.

Durante esta práctica aprenderemos a:

- Configurar la red de la máquina virtual.
- Comprobar la dirección IP del servidor.
- Actualizar los repositorios de Ubuntu.
- Instalar y configurar el servidor SSH.
- Comprobar que SSH funciona correctamente.
- Conectarnos remotamente desde Linux Mint.
- Administrar Ubuntu Server desde la terminal de Linux Mint.

---

## 2. Configuración de la máquina virtual

### 2.1. Configurar el adaptador de red

Antes de iniciar Ubuntu Server, debemos configurar el adaptador de red de nuestra máquina virtual.

Seleccionamos:

**Adaptador puente (Bridged Adapter).**

¿Qué hace?

Permite que Ubuntu Server se conecte a la misma red local que nuestro ordenador Linux Mint y obtenga su propia dirección IP.

En nuestra práctica utilizamos esta dirección:

```text
192.168.0.35
```

Importante: la dirección IP puede cambiar dependiendo de la red. Siempre debemos comprobar cuál tiene asignada el servidor.

---

## 3. Comprobar la dirección IP de Ubuntu Server

### 3.1. Mostrar las interfaces de red

**Dónde:** terminal de Ubuntu Server.

Comando:

```bash
ip a
```

¿Qué hace?

Muestra las interfaces de red del servidor, sus direcciones IP y su estado.

Debemos localizar la dirección IPv4 de nuestra interfaz de red.

Resultado de nuestra práctica:

```text
inet 192.168.0.35/24
```

### 3.2. Mostrar directamente las direcciones IP

**Dónde:** terminal de Ubuntu Server.

Comando:

```bash
hostname -I
```

¿Qué hace?

Muestra las direcciones IP asignadas al servidor de una forma más sencilla.

Utilizaremos esta IP posteriormente para conectarnos desde Linux Mint.

---

## 4. Actualizar Ubuntu Server

### 4.1. Actualizar la lista de paquetes

**Dónde:** terminal de Ubuntu Server.

Comando:

```bash
sudo apt update
```

¿Qué hace?

Actualiza la lista de paquetes disponibles en los repositorios de Ubuntu.

No instala las actualizaciones todavía, solamente obtiene información sobre los paquetes disponibles.

### 4.2. Actualizar los paquetes instalados

**Dónde:** terminal de Ubuntu Server.

Comando:

```bash
sudo apt upgrade -y
```

¿Qué hace?

Instala las actualizaciones disponibles para los paquetes que ya están instalados.

El parámetro `-y` acepta automáticamente las confirmaciones.

---

## 5. Instalar el servidor SSH

### 5.1. Instalar OpenSSH Server

**Dónde:** terminal de Ubuntu Server.

Comando:

```bash
sudo apt install openssh-server -y
```

¿Qué hace?

Instala OpenSSH Server, que permite administrar Ubuntu Server desde otro ordenador mediante una conexión SSH.

El parámetro `-y` acepta automáticamente la confirmación de instalación.

---

## 6. Activar el servicio SSH

### 6.1. Iniciar SSH y habilitar su inicio automático

**Dónde:** terminal de Ubuntu Server.

Comando:

```bash
sudo systemctl enable --now ssh
```

¿Qué hace?

- `systemctl`: permite gestionar los servicios del sistema.
- `enable`: configura el inicio automático del servicio.
- `--now`: inicia el servicio inmediatamente.
- `ssh`: indica el servicio que queremos gestionar.

### 6.2. Comprobar el estado del servicio

**Dónde:** terminal de Ubuntu Server.

Comando:

```bash
sudo systemctl status ssh
```

¿Qué hace?

Muestra el estado del servicio SSH.

Resultado esperado:

```text
Active: active (running)
```

Esto significa que SSH está iniciado y funcionando correctamente.

Para salir de la pantalla de estado pulsamos:

```text
q
```

---

## 7. Preparar Linux Mint para conectarse mediante SSH

En esta práctica utilizamos Linux Mint como ordenador cliente y Ubuntu Server como servidor.

### 7.1. Comprobar si tenemos instalado el cliente SSH

**Dónde:** terminal de Linux Mint.

Comando:

```bash
ssh -V
```

¿Qué hace?

Muestra la versión del cliente OpenSSH instalado en Linux Mint.

Si aparece información de la versión, significa que tenemos disponible el cliente SSH.

### 7.2. Instalar el cliente SSH si no está disponible

**Dónde:** terminal de Linux Mint.

Comando:

```bash
sudo apt update
```

¿Qué hace?

Actualiza la lista de paquetes disponibles en Linux Mint.

Comando:

```bash
sudo apt install openssh-client -y
```

¿Qué hace?

Instala OpenSSH Client, que permite iniciar conexiones SSH desde Linux Mint hacia otros servidores.

Este paso solo es necesario cuando el cliente SSH no está instalado.

---

## 8. Comprobar la conexión con Ubuntu Server

### 8.1. Comprobar que el servidor responde en la red

**Dónde:** terminal de Linux Mint.

Comando:

```bash
ping -c 4 192.168.0.35
```

¿Qué hace?

Envía cuatro paquetes al servidor para comprobar si podemos comunicarnos con su dirección IP.

Resultado esperado:

```text
4 packets transmitted, 4 received, 0% packet loss
```

Esto indica que hemos recibido respuesta del servidor.

Nota: si el ping no responde, puede existir un bloqueo de ICMP, aunque SSH siga funcionando. Debemos comprobar también el acceso al puerto 22.

---

## 9. Conectarnos remotamente mediante SSH

### 9.1. Iniciar la conexión SSH

**Dónde:** terminal de Linux Mint.

Comando:

```bash
ssh josep@192.168.0.35
```

¿Qué hace?

Establece una conexión remota y segura desde Linux Mint hacia Ubuntu Server.

Partes del comando:

- `ssh`: inicia la conexión segura.
- `josep`: nombre del usuario de Ubuntu Server.
- `192.168.0.35`: dirección IP del servidor.

Importante: debemos utilizar la IP que tenga realmente asignada nuestro servidor.

### 9.2. Confirmar la primera conexión

La primera vez puede aparecer un mensaje preguntando si confiamos en la identidad del servidor.

Si hemos comprobado que es nuestro servidor, escribimos:

```text
yes
```

¿Qué hace?

Acepta la clave de identificación del servidor y la guarda para futuras conexiones.

### 9.3. Introducir la contraseña

A continuación aparecerá una petición de contraseña.

Introducimos la contraseña del usuario `josep` de Ubuntu Server.

Importante: mientras escribimos la contraseña no aparecen letras, números ni asteriscos. Es normal.

### 9.4. Comprobar que estamos conectados

Si todo funciona correctamente, aparecerá un indicador parecido a:

```text
josep@ubuntuserverpracticarexamen:~$
```

¿Qué significa?

- `josep`: usuario conectado.
- `ubuntuserverpracticarexamen`: nombre del servidor.
- `~`: directorio personal del usuario.
- `$`: indica que estamos trabajando con un usuario normal.

A partir de este momento estamos dentro de Ubuntu Server y podemos administrarlo desde la terminal de Linux Mint.

**Importante:** aunque sigamos escribiendo en la misma ventana, los comandos que ejecutemos ahora se realizarán en Ubuntu Server, no en Linux Mint.

### 9.5. Cerrar la conexión SSH

**Dónde:** terminal conectada mediante SSH.

Comando:

```bash
exit
```

¿Qué hace?

Cierra la sesión SSH y devuelve el control a la terminal local de Linux Mint.

---

## 10. Comprobaciones finales

Antes de terminar la práctica debemos comprobar los siguientes puntos.

### 10.1. Comprobar la dirección IP del servidor

```bash
ip a
```

Debe aparecer una dirección IP válida de nuestra red local.

### 10.2. Comprobar que SSH está funcionando

```bash
sudo systemctl status ssh
```

Debe aparecer:

```text
Active: active (running)
```

### 10.3. Comprobar la conexión desde Linux Mint

Desde la terminal de Linux Mint:

```bash
ssh josep@192.168.0.35
```

Debemos poder entrar correctamente en Ubuntu Server.

### 10.4. Comprobar la desconexión

Desde la sesión SSH ejecutamos:

```bash
exit
```

Debemos regresar a la terminal local de Linux Mint.

---

## 11. Errores habituales y soluciones

### Error 1. Ubuntu Server no tiene dirección IP

Posibles causas:

- El adaptador de red está desactivado.
- La máquina virtual no está configurada en modo puente.
- El servidor no ha obtenido una dirección IP.

Solución:

Comprobar las interfaces de red:

```bash
ip a
```

Revisar la configuración del adaptador de red de la máquina virtual.

### Error 2. No podemos conectarnos mediante SSH

Puede aparecer:

```text
Connection refused
```

¿Qué significa?

El servidor rechaza la conexión. Una posible causa es que SSH no esté iniciado.

Comprobamos su estado:

```bash
sudo systemctl status ssh
```

Si está detenido, ejecutamos:

```bash
sudo systemctl start ssh
```

¿Qué hace?

Inicia el servicio SSH inmediatamente.

### Error 3. No se puede resolver el nombre del servidor

Si aparece un error relacionado con DNS, podemos probar directamente con la dirección IP del servidor.

Ejemplo:

```bash
ssh josep@192.168.0.35
```

Así evitamos depender de la resolución de nombres DNS para establecer la conexión.

### Error 4. No se reconoce el comando ssh en Linux Mint

Comprobamos si tenemos instalado el cliente:

```bash
ssh -V
```

Si no está instalado:

```bash
sudo apt install openssh-client -y
```

¿Qué hace?

Instala el cliente necesario para conectarnos a otros servidores mediante SSH.

---

## 12. Resultado final de la práctica

Al finalizar esta práctica conseguimos:

- Preparar Ubuntu Server en una máquina virtual.
- Configurar el adaptador de red en modo puente.
- Comprobar la dirección IP del servidor.
- Instalar OpenSSH Server.
- Activar SSH y configurar su inicio automático.
- Comprobar el estado del servicio.
- Preparar Linux Mint para realizar conexiones SSH.
- Conectarnos remotamente desde Linux Mint a Ubuntu Server.
- Administrar el servidor mediante una conexión remota.

## 13. Conclusión

Con esta práctica hemos preparado el entorno que utilizaremos en las siguientes actividades.

Hemos aprendido a configurar la red, instalar y administrar servicios de Ubuntu y conectarnos remotamente mediante SSH desde Linux Mint.

Esta preparación nos permitirá trabajar posteriormente con Apache2 y otros servicios de red.

Hemos aprendido a configurar una red, gestionar servicios de Ubuntu mediante `systemctl` y administrar un servidor Linux remotamente utilizando SSH.

Esta preparación nos permitirá trabajar posteriormente con Apache2 y otros servicios de red.
