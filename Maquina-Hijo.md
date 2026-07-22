# Maquina Hijo
Aqui explico como conecte la segunda computadora como **Worker** al cluster Spark del padre. Igual que en la maquina padre, el Worker **no corre directamente en Windows**, sino dentro de una **VM Ubuntu administrada con Multipass**. Esto evita todos los problemas de `winutils.exe`, paths de Windows, y hace que la configuracion sea casi identica a la del padre.
Esta PC esta en otra red, asi que sin Tailscale seria imposible verla.
## Que necesitas
- Windows 10 u 11 (anfitrion)
- **Multipass** instalado (mismo que se uso en la padre)
- Una VM Ubuntu 24.04 llamada `spark-lab` con Java 17 y Spark 3.5.5 instalados en `/opt/spark`
- **Tailscale** autenticado con la cuenta compartida (tanto en Windows como dentro de la VM)
- Que la maquina padre ya tenga el Master corriendo con `--host 0.0.0.0`
> **Nota**: si tu VM se llama distinto a `spark-lab`, cambia el nombre en todos los comandos de abajo.
## Arquitectura
```
┌─────────────────────────────┐
│       MAQUINA HIJO          │
│                             │
│  Windows 11 (anfitrion)     │
│  ├─ Multipass               │
│  │  └─ VM Ubuntu (spark-lab)│
│  │     └─ Spark Worker  ────┼──► spark://100.107.170.94:7077
│  │        Java 17           │     (Master en VM de la padre)
│  │                           │
│  └─ Tailscale (Windows)     │
│     IP: 100.82.x.x          │
│                             │
│  VM IP Tailscale:           │
│  100.x.x.x                  │
└─────────────────────────────┘
```
---
## Paso 1: Crear la VM con Multipass
Este paso se hace **una sola vez**. Si ya tienes la VM creada, saltalo.
### 1.1 Instalar Multipass en Windows
PowerShell como Administrador:
```powershell
winget install Canonical.Multipass --accept-source-agreements
```
Verificar:
```powershell
multipass version
```
### 1.2 Lanzar la VM
```powershell
multipass launch 24.04 --name spark-lab --cpus 2 --memory 4G --disk 20G
```
### 1.3 Entrar a la VM
```powershell
multipass shell spark-lab
```
---
## Paso 2: Instalar Java 17 y Spark 3.5.5 dentro de la VM
La version de Spark tiene que ser **exactamente** la misma que la del padre (3.5.5). Si no, vas a ver errores raros de `InvalidClassException`.
### 2.1 Instalar Java 17
Dentro de la VM:
```bash
sudo apt update
sudo apt install -y openjdk-17-jdk wget
java -version
```
Debe decir `openjdk version "17.0.x"`.
### 2.2 Descargar y descomprimir Spark
```bash
sudo mkdir -p /opt/spark
cd /tmp
wget https://archive.apache.org/dist/spark/spark-3.5.5/spark-3.5.5-bin-hadoop3.tgz
sudo tar -xzf spark-3.5.5-bin-hadoop3.tgz -C /opt/spark --strip-components=1
rm spark-3.5.5-bin-hadoop3.tgz
```
Verificar:
```bash
ls /opt/spark/sbin/start-worker.sh
```
Debe existir el archivo.
### 2.3 Configurar variables de entorno en `.profile`
```bash
nano ~/.profile
```
Agregar al final:
```bash
export JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64
export SPARK_HOME=/opt/spark
export PATH=$JAVA_HOME/bin:$SPARK_HOME/bin:$SPARK_HOME/sbin:$PATH
```
Guardar con `Ctrl+O`, Enter, `Ctrl+X`.
> **Por que `.profile` y no `.bashrc`**: el `~/.bashrc` de Ubuntu tiene un `return` al inicio si el shell no es interactivo. Esto hace que las variables **no se carguen** cuando ejecutas comandos via `multipass exec`. La wiki de la padre explica el mismo problema.
Probar:
```bash
source ~/.profile
echo $SPARK_HOME
```
Debe devolver `/opt/spark`.
---
## Paso 3: Instalar Tailscale en Windows (anfitrion)
Abre PowerShell como Administrador:
```powershell
winget install Tailscale.Tailscale --accept-source-agreements
& "C:\Program Files\Tailscale\tailscale.exe" up
```
Se abrira el navegador. Inicia sesion con la **misma cuenta** que usaste en la maquina padre.
Verificar:
```powershell
& "C:\Program Files\Tailscale\tailscale.exe" status
```
Debe aparecer la VM del padre (`100.107.170.94`) y esta maquina.
Probar conectividad:
```powershell
ping 100.107.170.94
```
---
## Paso 4: Instalar Tailscale dentro de la VM
Esto es lo que permite que la VM del hijo se vea con la VM del padre a traves de Tailscale.
Desde PowerShell del anfitrion:
```powershell
multipass shell spark-lab
```
Dentro de la VM:
```bash
sudo apt update
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
```
Aparece un mensaje como:
```
To authenticate, visit:
    https://login.tailscale.com/a/xxxxx
Success.
```
Abre ese enlace en el navegador de Windows e inicia sesion con la misma cuenta compartida.
Obtener la IP Tailscale de la VM:
```bash
tailscale ip -4
```
> **Apunta esta IP**, te servira para verificar que la VM esta en la red mesh. La IP que importa para conectar al Master es la del **padre** (`100.107.170.94` en este laboratorio).
Probar que la VM del hijo ve al padre:
```bash
ping 100.107.170.94
```
---
## Paso 5: Conectar el Worker al Master
Desde dentro de la VM (`multipass shell spark-lab`):
```bash
source ~/.profile
$SPARK_HOME/sbin/start-worker.sh spark://100.107.170.94:7077
```
> Cambia `100.107.170.94` por la IP Tailscale de la VM del padre si es distinta.
Si todo sale bien, el log mostrara algo como:
```
starting org.apache.spark.deploy.worker.Worker, logging to /opt/spark/logs/spark-ubuntu-org.apache.spark.deploy.worker.Worker-1-spark-lab.out
```
Y dentro de ese log, despues de unos segundos:
```
Successfully registered with master spark://100.107.170.94:7077
```
Para ver el log en vivo:
```bash
tail -f /opt/spark/logs/spark-ubuntu-org.apache.spark.deploy.worker.Worker-1-spark-lab.out
```
Salir del `tail` con `Ctrl+C`.
---
## Paso 6: Verificar en la maquina padre
Abre en el navegador (desde cualquiera de las dos maquinas):
```
http://100.107.170.94:8081
```
Deberias ver el Spark Master con **2 workers**:
- El worker de la VM del padre (localhost)
- El worker de la VM del hijo (su IP Tailscale, por ejemplo `100.x.x.x`)
![Imagen: Spark Master UI con 2 workers](../images/09-spark-ui-2-workers.png)
---
## Comandos utiles
### Ver procesos Spark dentro de la VM
```bash
multipass exec spark-lab -- bash -lc 'jps'
```
Debe mostrar `Worker` entre los procesos Java.
### Detener el worker del hijo
Desde dentro de la VM:
```bash
$SPARK_HOME/sbin/stop-worker.sh
```
### Volver a conectar el worker
Mismo comando del Paso 5:
```bash
$SPARK_HOME/sbin/start-worker.sh spark://100.107.170.94:7077
```
### Ver logs del worker
```bash
ls /opt/spark/logs/
tail -f /opt/spark/logs/spark-ubuntu-org.apache.spark.deploy.worker.Worker-1-spark-lab.out
```
### Reiniciar la VM
```powershell
multipass restart spark-lab
```
> **Ojo**: al reiniciar la VM, Tailscale se reconecta automaticamente, pero el Worker **no** arranca solo. Tienes que volver a ejecutar el Paso 5.
---
## Diferencias clave con la maquina padre
| Aspecto | Padre | Hijo |
|---|---|---|
| Rol | Master + Worker local + Zeppelin | Solo Worker |
| Spark en Windows | No (dentro de VM) | No (dentro de VM) |
| `winutils.exe` | No necesario | No necesario |
| Tailscale | Windows + VM | Windows + VM |
| Puerto Master | 7077 abierto | Solo consume |
| Web UI | 8081 (Master) y 8080 (Zeppelin) | No expone nada |
---
## Siguiente paso
Ya con los 2 workers conectados, te queda entender como Spark reparte el trabajo: [Conexion de Workers](./Conexion-de-Workers)