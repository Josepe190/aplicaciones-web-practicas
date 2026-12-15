# PRÁCTICA 01 – PREPARACIÓN DEL SERVIDOR UBUNTU

## 1. Objetivo de la práctica

Preparar una máquina virtual con Ubuntu Server para poder administrarla desde un ordenador con Windows mediante SSH.

Durante esta práctica aprenderemos a:

- Configurar la red de la máquina virtual.
- Comprobar la dirección IP del servidor.
- Actualizar los repositorios de Ubuntu.
- Instalar el servidor SSH.
- Iniciar y habilitar el servicio SSH.
- Comprobar que SSH funciona.
- Conectarnos remotamente desde Windows mediante PowerShell.

---

## 2. Configuración de la máquina virtual

### 2.1. Configurar el adaptador de red

Antes de iniciar Ubuntu Server, debemos configurar el adaptador de red de la máquina virtual.

Seleccionamos el modo:

**Adaptador puente (Bridged Adapter).**

¿Qué conseguimos?

Este modo permite que la máquina virtual se conecte a la misma red local que el ordenador físico y obtenga su propia dirección IP.

En nuestra práctica, la dirección IP del servidor fue:

```text
192.168.0.35
```

**Comprobación:** iniciar Ubuntu Server y verificar que tiene una dirección IPv4 de nuestra red local.

---

## 3. Comprobar la dirección IP del servidor

### 3.1. Mostrar las interfaces de red

Dónde: terminal de Ubuntu Server.

Comando:

```bash
ip a
```

¿Qué hace?

Muestra las interfaces de red del servidor, sus direcciones IP y su estado.

Nos permite localizar la dirección IPv4 que utilizaremos para conectarnos mediante SSH.

Resultado que debemos localizar:

```text
inet 192.168.0.35/24
```

La dirección puede ser diferente en otra red o instalación. En nuestra práctica utilizamos `192.168.0.35`.

### 3.2. Mostrar directamente las direcciones IP

Comando:

```bash
hostname -I
```

¿Qué hace?

Muestra las direcciones IP asignadas al servidor, sin mostrar toda la información de las interfaces.

**Resultado esperado:** una dirección correspondiente a la red local.

---

## 4. Actualizar Ubuntu Server

### 4.1. Actualizar la lista de paquetes

Dónde: terminal de Ubuntu Server.

Comando:

```bash
sudo apt update
```

¿Qué hace?

Actualiza la información de los paquetes disponibles en los repositorios configurados de Ubuntu.

Importante: este comando actualiza la lista de paquetes, pero no instala por sí mismo las actualizaciones.

### 4.2. Actualizar los paquetes instalados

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

Dónde: terminal de Ubuntu Server.

Comando:

```bash
sudo apt install openssh-server -y
```

¿Qué hace?

Instala OpenSSH Server, el servicio que permite conectarse y administrar Ubuntu desde otro ordenador mediante SSH.

El parámetro `-y` acepta automáticamente la confirmación de instalación.

---

## 6. Iniciar y habilitar el servicio SSH

### 6.1. Activar SSH y configurar el inicio automático

Comando:

```bash
sudo systemctl enable --now ssh
```

¿Qué hace?

- `systemctl`: permite gestionar servicios de Linux.
- `enable`: configura el inicio automático del servicio al arrancar.
- `--now`: inicia el servicio inmediatamente.
- `ssh`: identifica el servicio que queremos gestionar.

### 6.2. Comprobar el estado de SSH

Comando:

```bash
sudo systemctl status ssh
```

¿Qué hace?

Muestra información sobre el estado del servicio SSH.

Resultado esperado:

```text
Active: active (running)
```

Esto significa que SSH está iniciado y funcionando.

Para salir de la pantalla de estado, pulsamos:

```text
q
```

---

## 7. Conectarnos desde Windows mediante SSH

Una vez que SSH está funcionando, podemos administrar Ubuntu desde Windows sin utilizar directamente la consola de la máquina virtual.

### 7.1. Abrir PowerShell

En Windows:

1. Abrir el menú Inicio.
2. Buscar PowerShell.
3. Abrir una ventana de PowerShell normal.

No es necesario abrirla como administrador para conectarse mediante SSH.

### 7.2. Establecer la conexión SSH

Dónde: PowerShell de Windows.

Comando:

```powershell
ssh josep@192.168.0.35
```

¿Qué hace?

Inicia una conexión remota desde Windows hacia Ubuntu Server.

Partes del comando:

- `ssh`: inicia la conexión segura.
- `josep`: nombre del usuario de Ubuntu.
- `192.168.0.35`: dirección IP del servidor.

La primera vez puede aparecer una pregunta sobre la autenticidad del servidor.

Si estamos seguros de que es nuestro servidor, confirmamos escribiendo:

```text
yes
```

Después introducimos la contraseña del usuario de Ubuntu.

Importante: al escribir la contraseña no aparecen los caracteres en pantalla. Es el comportamiento normal de SSH.

### 7.3. Comprobar que estamos conectados

Si la conexión funciona, veremos un indicador similar a:

```text
josep@ubuntuserverpracticarexamen:~$
```

¿Qué significa?

- `josep`: usuario conectado.
- `ubuntuserverpracticarexamen`: nombre del servidor.
- `~`: directorio personal del usuario.
- `$`: indica que estamos trabajando con un usuario normal.

A partir de este momento podemos ejecutar comandos en Ubuntu desde PowerShell.

### 7.4. Cerrar la conexión SSH

Comando:

```bash
exit
```

¿Qué hace?

Cierra la sesión SSH y devuelve el control a PowerShell de Windows.

---

## 8. Comprobaciones finales

Antes de dar por terminada la preparación del servidor, debemos verificar los siguientes puntos.

### 8.1. Comprobar la dirección IP

```bash
ip a
```

La máquina debe tener una dirección IP válida de la red local.

### 8.2. Comprobar el estado de SSH

```bash
sudo systemctl status ssh
```

Debe aparecer:

```text
Active: active (running)
```

### 8.3. Comprobar la conexión remota

Desde PowerShell:

```powershell
ssh josep@192.168.0.35
```

Debemos poder iniciar sesión en Ubuntu Server correctamente.

---

## 9. Errores habituales y soluciones

### Error 1. No aparece una dirección IP

Posibles causas:

- El adaptador de red está desactivado.
- La máquina virtual no está configurada en modo puente.
- El servidor no ha obtenido una dirección IP.

Solución:

Revisar el adaptador de red de la máquina virtual y volver a comprobarlo con:

```bash
ip a
```

### Error 2. No se puede conectar mediante SSH

Puede aparecer un mensaje como:

```text
Connection refused
```

Comprobar el estado del servicio:

```bash
sudo systemctl status ssh
```

Si está detenido, iniciarlo:

```bash
sudo systemctl start ssh
```

¿Qué hace?

Inicia el servicio SSH sin modificar su configuración de inicio automático.

### Error 3. No se reconoce el comando ssh en Windows

Comprobar si el cliente SSH está disponible en PowerShell.

Comando:

```powershell
ssh
```

Si Windows no reconoce el comando, habrá que instalar o habilitar el cliente OpenSSH en Windows.

---

## 10. Resultado final de la práctica

Al finalizar esta práctica conseguimos:

- Preparar Ubuntu Server en una máquina virtual.
- Configurar la conexión de red en modo puente.
- Identificar la dirección IP del servidor.
- Instalar OpenSSH Server.
- Activar SSH y configurar su inicio automático.
- Comprobar que SSH está funcionando.
- Conectarnos desde Windows mediante PowerShell.

## 11. Conclusión

Con esta práctica hemos preparado nuestro entorno de trabajo para las siguientes actividades.

Hemos aprendido a configurar una red, gestionar servicios de Ubuntu mediante `systemctl` y administrar un servidor Linux remotamente utilizando SSH.

Esta preparación nos permitirá trabajar posteriormente con Apache2 y otros servicios de red.
