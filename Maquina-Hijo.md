# Maquina Hijo
Aqui conectamos la segunda computadora como **Worker** al cluster Spark del padre. Igual que en la maquina padre, el Worker **no corre directamente en Windows**, sino dentro de una **VM Ubuntu administrada con Multipass**. 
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
La version de Spark que instalamos tiene que ser **exactamente** la misma que la del padre (3.5.5). Si no, vas a ver errores raros de `InvalidClassException`.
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

<img width="1074" height="278" alt="image" src="https://github.com/user-attachments/assets/d1109f44-d576-4f59-a02c-3f749d216089" />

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
Abrimos PowerShell como Administrador:
```powershell
winget install Tailscale.Tailscale --accept-source-agreements
& "C:\Program Files\Tailscale\tailscale.exe" up
```
Verificar:
```powershell
& "C:\Program Files\Tailscale\tailscale.exe" status
```
Probar conectividad:
```powershell
ping 100.107.170.94
```
<img width="1089" height="459" alt="image" src="https://github.com/user-attachments/assets/8b50eaa1-5ba4-453c-a159-17b0b2c0375c" />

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
Se inicio sesion con la misma cuenta compartida.
Obtener la IP Tailscale de la VM:
```bash
tailscale ip -4
```
Probar que la VM del hijo ve al padre:
```bash
ping 100.107.170.94
```
<img width="1474" height="295" alt="image" src="https://github.com/user-attachments/assets/7dd9a85a-c4a8-406a-8abf-c1718350dacb" />


---
## Paso 5: Conectar el Worker al Master
Desde dentro de la VM (`multipass shell spark-lab`):
```bash
source ~/.profile
$SPARK_HOME/sbin/start-worker.sh spark://100.107.170.94:7077
```
> Se cambio `100.107.170.94` por la IP Tailscale de la VM del padre.
```
starting org.apache.spark.deploy.worker.Worker, logging to /opt/spark/logs/spark-ubuntu-org.apache.spark.deploy.worker.Worker-1-spark-lab.out
```
Y dentro de ese log
```
Successfully registered with master spark://100.107.170.94:7077
```
Para ver el log en vivo:
```bash
tail -f /opt/spark/logs/spark-ubuntu-org.apache.spark.deploy.worker.Worker-1-spark-lab.out
```
## Paso 6: Verificar en la maquina padre
En el navegador:
```
http://100.107.170.94:8081
```
Se abre Spark Master con:
- El worker de la VM del padre 
- El worker de la VM del hijo 

<img width="1863" height="761" alt="image" src="https://github.com/user-attachments/assets/05359ef5-396e-44f4-8391-f5ac666504ee" />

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
