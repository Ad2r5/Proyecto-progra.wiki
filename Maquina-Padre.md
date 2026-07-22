# Maquina Padre (Master + Worker + Zeppelin)

> Esta pagina documenta toda la configuracion realizada en la maquina que actua como **nodo central** del cluster. Aqui se instala el Spark Master, un Worker local, Zeppelin, y Tailscale para que la maquina hijo pueda conectarse desde otra red.

## Que se hizo en esta maquina

1. Instalar Tailscale en Windows (anfitrion)
2. Instalar Tailscale dentro de la VM `spark-lab`
3. Configurar Spark Master escuchando en `0.0.0.0`
4. Iniciar un Worker local en la VM
5. Crear variables de entorno en `.profile`
6. Verificar que todo esta corriendo

---

## Requisitos previos

Antes de seguir, asegurate de tener:

- **Multipass** instalado en Windows
- Una VM llamada `spark-lab` con Ubuntu 24.04, 4 CPU, 8 GB RAM, 40 GB disco
- **Java 17** instalado en la VM (OpenJDK)
- **Apache Spark 3.5.5** descomprimido en `/opt/spark`
- **Apache Zeppelin 0.12.1** descomprimido en `/opt/zeppelin`
- Acceso a Internet desde la VM y desde Windows

> Si aun no tienes la VM lista, revisa la guia oficial: `apache_spark_distribuido_multipass_zeppelin.md` (seccion 17).

---

## Paso 1: Instalar Tailscale en Windows (anfitrion)

Esta es la maquina fisica donde corre Multipass. Necesita Tailscale para que la VM dentro de ella pueda verse con la maquina hijo.

### 1.1 Instalar con winget

Abre **PowerShell como Administrador** y ejecuta:

```powershell
winget install Tailscale.Tailscale --accept-source-agreements
```

Veras una salida similar a:

```
Encontrado Tailscale [Tailscale.Tailscale] Version 1.98.9
Descargando https://pkgs.tailscale.com/stable/tailscale-setup-1.98.9-amd64.msi
Instalado correctamente
```

![Imagen: winget instalando Tailscale en Windows](../images/01-winget-tailscale-windows.png)

### 1.2 Iniciar sesion

Ejecuta:

```powershell
Start-Process "C:\Program Files\Tailscale\tailscale.exe" -ArgumentList "up"
```

Se abrira el navegador. Inicia sesion con la `<CUENTA_TAILSCALE_COMPARTIDA>` (la misma que usaras en la maquina hijo).

> Si Tailscale ya esta corriendo, el icono aparece en la bandeja del sistema cerca del reloj.

---

## Paso 2: Instalar Tailscale dentro de la VM

### 2.1 Entrar a la VM

Desde PowerShell (anfitrion):

```powershell
multipass shell spark-lab
```

### 2.2 Instalar Tailscale

```bash
sudo apt update
curl -fsSL https://tailscale.com/install.sh | sh
```

Al finalizar veras:

```
Installation complete! Log in to start using Tailscale by running:
sudo tailscale up
```

![Imagen: Instalacion de Tailscale dentro de la VM Ubuntu](../images/02-tailscale-install-vm.png)

### 2.3 Autenticar la VM

```bash
sudo tailscale up
```

Aparecera un mensaje como:

```
To authenticate, visit:
    https://login.tailscale.com/a/355ea2901e626
Success.
```

Abre ese enlace en el navegador de Windows e inicia sesion con la misma cuenta.

![Imagen: Pantalla de autenticacion de Tailscale](../images/03-tailscale-auth-browser.png)

### 2.4 Obtener la IP Tailscale de la VM

```bash
tailscale ip -4
```

Resultado en este laboratorio:

```
100.107.170.94
```

> **Apunta esta IP**, la necesitaras en la maquina hijo y en Zeppelin.

![Imagen: Salida de tailscale ip -4 mostrando 100.107.170.94](../images/04-vm-tailscale-ip.png)

---

## Paso 3: Configurar Spark en la VM

### 3.1 Por que `--host 0.0.0.0`

Por defecto el Spark Master escucha solo en `localhost` (`127.0.0.1`). Para que la maquina hijo pueda conectarse, el Master debe escuchar en **todas las interfaces** (incluida la de Tailscale).

### 3.2 Detener servicios previos

```bash
export SPARK_HOME=/opt/spark
$SPARK_HOME/sbin/stop-master.sh
$SPARK_HOME/sbin/stop-worker.sh
```

### 3.3 Iniciar Master escuchando en todas las interfaces

```bash
$SPARK_HOME/sbin/start-master.sh --host 0.0.0.0 --webui-port 8081
```

### 3.4 Iniciar Worker local

```bash
$SPARK_HOME/sbin/start-worker.sh spark://localhost:7077
```

### 3.5 Verificar procesos

```bash
jps
```

Salida esperada:

```
6690 Master
6823 Worker
4484 ZeppelinServer
```

![Imagen: Salida de jps mostrando Master y Worker](../images/05-jps-master-worker.png)

---

## Paso 4: Configurar variables en `.profile`

> **Problema comun**: el archivo `~/.bashrc` de Ubuntu tiene un `return` al inicio si el shell no es interactivo. Esto hace que las variables (`SPARK_HOME`, etc.) **no se carguen** cuando ejecutas comandos via `multipass exec`.

### 4.1 Editar `~/.profile`

```bash
nano ~/.profile
```

Agrega al final:

```bash
export JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64
export SPARK_HOME=/opt/spark
export ZEPPELIN_HOME=/opt/zeppelin
export PATH=$JAVA_HOME/bin:$SPARK_HOME/bin:$SPARK_HOME/sbin:$ZEPPELIN_HOME/bin:$PATH
```

Guarda con `Ctrl+O`, Enter, `Ctrl+X`.

![Imagen: Archivo .profile con las variables exportadas](../images/06-profile-env-vars.png)

### 4.2 Confirmar que funciona con `multipass exec`

```powershell
multipass exec spark-lab -- bash -c 'echo $SPARK_HOME'
```

Debe devolver `/opt/spark`.

---

## Paso 5: Verificar Tailscale desde Windows

En PowerShell del anfitrion:

```powershell
& "C:\Program Files\Tailscale\tailscale.exe" status
```

Resultado esperado (3 dispositivos):

```
100.82.62.36    msi              <CUENTA_TAILSCALE_COMPARTIDA>@  windows
100.102.90.60   desktop-gq1fb9s  <CUENTA_TAILSCALE_COMPARTIDA>@  windows
100.107.170.94  spark-lab        <CUENTA_TAILSCALE_COMPARTIDA>@  linux
```

> Las IPs `100.102.x.x` y `100.82.x.x` son las IPs Tailscale del anfitrion Windows y de la maquina hijo, respectivamente.

![Imagen: tailscale status con VM y Windows](../images/07-tailscale-status-padre.png)

---

## Paso 6: Probar Spark Master UI

Abre en el navegador:

```
http://100.107.170.94:8081
```

Deberias ver el Spark Master con **1 worker** (el de la VM). Cuando conectes la maquina hijo, apareceran **2 workers**.

![Imagen: Spark Master UI con 1 worker](../images/08-spark-ui-1-worker.png)

---

## URLs utiles

| Servicio | URL |
|----------|-----|
| Spark Master UI | http://100.107.170.94:8081 |
| Zeppelin | http://100.107.170.94:8080 |
| Spark App UI | http://100.107.170.94:4040 |

---

## Siguiente paso

Continua con [Maquina Hijo](./Maquina-Hijo) para conectar la segunda PC al cluster.
