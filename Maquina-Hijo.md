# Maquina Hijo (Spark Worker en Windows)

> Esta pagina documenta la configuracion de la segunda PC, que se conecta al Master como **Worker** usando Tailscale. La maquina hijo es Windows 11 con Spark 3.5.5 instalado nativamente.

## Que se hace en esta maquina

1. Verificar que Java 17 esta instalado
2. Instalar Tailscale y autenticarse con la cuenta compartida
3. Descargar e instalar Apache Spark 3.5.5 (misma version que el padre)
4. Instalar `winutils.exe` (requerido por Hadoop en Windows)
5. Conectar el Worker al Master via Tailscale

---

## Requisitos previos

- Windows 10 u 11
- Acceso a Internet
- La maquina padre ya tiene Tailscale funcionando (revisa [Maquina Padre](./Maquina-Padre))
- Conocer la IP Tailscale de la VM del padre (en este laboratorio: `100.107.170.94`)

---

## Paso 1: Verificar Java 17

Spark 3.5.x requiere **Java 8, 11 o 17**. Recomendamos Java 17 (Temurin).

Abre **PowerShell**:

```powershell
java -version
```

Salida esperada:

```
openjdk version "17.0.x" 2024-xx-xx
OpenJDK Runtime Environment Temurin-17.0.x+x
OpenJDK 64-Bit Server VM Temurin-17.0.x+x
```

> Si no tienes Java 17, descarga Temurin desde https://adoptium.net/

![Imagen: java -version en PowerShell](../images/09-java-version-hijo.png)

---

## Paso 2: Instalar Tailscale

### 2.1 Descargar e instalar

Ve a https://tailscale.com/download/windows y descarga el instalador.

Ejecuta el `.msi` y sigue los pasos. **Importante**: debe ser la misma cuenta que usaste en la maquina padre.

### 2.2 Verificar conexion

```powershell
& "C:\Program Files\Tailscale\tailscale.exe" status
```

Debe listar al menos 3 dispositivos:

```
100.82.62.36    msi              <CUENTA_TAILSCALE_COMPARTIDA>@  windows
100.102.90.60   desktop-gq1fb9s  <CUENTA_TAILSCALE_COMPARTIDA>@  windows
100.107.170.94  spark-lab        <CUENTA_TAILSCALE_COMPARTIDA>@  linux
```

> Si solo ves tu propio equipo, la autenticacion fallo o usaste una cuenta diferente.

![Imagen: tailscale status en la maquina hijo](../images/10-tailscale-status-hijo.png)

### 2.3 Probar conectividad con la VM

```powershell
ping 100.107.170.94
```

Debes ver respuestas (latencia normal ~30-100 ms segun distancia).

---

## Paso 3: Instalar Apache Spark 3.5.5

> **Muy importante**: la version de Spark en el hijo **debe coincidir exactamente** con la del padre. Si no coinciden, obtendras un `InvalidClassException: serialVersionUID mismatch`.

### 3.1 Crear carpeta destino

```powershell
New-Item -ItemType Directory -Path "C:\tools\spark" -Force
```

### 3.2 Descargar Spark 3.5.5

```powershell
Invoke-WebRequest -Uri "https://archive.apache.org/dist/spark/spark-3.5.5/spark-3.5.5-bin-hadoop3.tgz" -OutFile "$env:TEMP\spark3.tgz"
```

> Si ese enlace no funciona, busca la version en https://spark.apache.org/downloads.html

### 3.3 Extraer

PowerShell incluye `tar` nativamente:

```powershell
tar -xzf "$env:TEMP\spark3.tgz" -C "C:\tools\spark" --strip-components=1
```

### 3.4 Verificar

```powershell
& "C:\tools\spark\bin\spark-shell.cmd" --version
```

Debe mostrar la version 3.5.5.

![Imagen: Carpeta C:\tools\spark con archivos de Spark](../images/11-spark-carpeta-herramientas.png)

---

## Paso 4: Instalar `winutils.exe`

> Spark en Windows requiere las utilidades nativas de Hadoop. Sin ellas, los jobs fallan con `Did not find winutils.exe`.

### 4.1 Crear estructura

```powershell
New-Item -ItemType Directory -Path "C:\hadoop\bin" -Force
New-Item -ItemType Directory -Path "C:\tmp" -Force
```

### 4.2 Descargar `winutils.exe`

```powershell
Invoke-WebRequest -Uri "https://raw.githubusercontent.com/steveloughran/winutils/master/hadoop-3.0.0/bin/winutils.exe" -OutFile "C:\hadoop\bin\winutils.exe"
```

### 4.3 Configurar `HADOOP_HOME` y permisos

```powershell
$env:HADOOP_HOME = "C:\hadoop"
& "C:\hadoop\bin\winutils.exe" chmod 777 C:\tmp
```

> Para que sea permanente, agrega `HADOOP_HOME=C:\hadoop` a las **Variables de entorno del sistema** (Panel de control > Sistema > Configuracion avanzada).

![Imagen: C:\hadoop\bin con winutils.exe](../images/12-winutils-hadoop.png)

---

## Paso 5: Conectar el Worker al Master

### 5.1 Nota importante sobre Windows

Spark para Windows **no incluye** los scripts `start-worker.cmd` ni `start-slave.cmd` (solo existen los `.sh` para Linux). Por eso se invoca directamente con `spark-class.cmd`.

### 5.2 Comando de conexion

Abre **PowerShell como Administrador** y ejecuta:

```powershell
$env:HADOOP_HOME = "C:\hadoop"
$env:SPARK_HOME = "C:\tools\spark"
& "C:\tools\spark\bin\spark-class.cmd" org.apache.spark.deploy.worker.Worker spark://100.107.170.94:7077
```

> Cambia `100.107.170.94` por la IP Tailscale actual de tu VM del padre.

### 5.3 Verificar

Deberias ver en la salida:

```
Starting org.apache.spark.deploy.worker.Worker
... logs ...
Successfully registered with master spark://100.107.170.94:7077
```

![Imagen: PowerShell ejecutando el comando del worker](../images/13-powershell-worker-cmd.png)

![Imagen: Worker mostrando mensajes de conexion exitosa](../images/14-worker-conexion-exitosa.png)

### 5.4 Confirmar en el Master UI

Abre http://100.107.170.94:8081 en el navegador. Deben aparecer **2 workers** en la lista.

---

## Comandos utiles

### Detener el worker

```powershell
Get-Process -Name "java" | Where-Object { $_.CommandLine -match "Worker" } | Stop-Process -Force
```

### Reiniciar el worker

```powershell
$env:HADOOP_HOME = "C:\hadoop"
$env:SPARK_HOME = "C:\tools\spark"
& "C:\tools\spark\bin\spark-class.cmd" org.apache.spark.deploy.worker.Worker spark://100.107.170.94:7077
```

### Verificar estado de Tailscale

```powershell
& "C:\Program Files\Tailscale\tailscale.exe" status
```

---

## Siguiente paso

Una vez el worker este conectado, ve a [Verificacion y Pruebas](./Verificacion-y-Pruebas) para validar que el cluster distribuye trabajo correctamente.
