# Maquina Hijo

Aqui te explico como conecte la segunda computadora como Worker. Esta PC esta en otra red, asi que sin Tailscale seria imposible.

## Que necesitas

- Windows 10 u 11
- Java 17 instalado (yo use Temurin)
- Spark 3.5.5 (misma version que el padre, si no, no funciona)
- Tailscale con la cuenta compartida

## Paso 1: Verificar Java

Abro PowerShell y reviso:

```powershell
java -version
```

Debe decir algo como `openjdk version "17.0.x"`. Si no tienes Java 17, bajalo de https://adoptium.net/.

## Paso 2: Instalar Tailscale

Lo bajo de https://tailscale.com/download/windows e instalo. Importante: con la misma cuenta que use en la maquina padre.

Verifico que se ven:

```powershell
& "C:\Program Files\Tailscale\tailscale.exe" status
```

Debe aparecer la VM del padre (100.107.170.94) y mi maquina.

Pruebo que hay conexion:

```powershell
ping 100.107.170.94
```

## Paso 3: Instalar Spark 3.5.5

La version tiene que ser **exactamente** la misma que la del padre (3.5.5). Si no, vas a ver un error raro de `InvalidClassException`.

Creo la carpeta y descargo:

```powershell
New-Item -ItemType Directory -Path "C:\tools\spark" -Force
Invoke-WebRequest -Uri "https://archive.apache.org/dist/spark/spark-3.5.5/spark-3.5.5-bin-hadoop3.tgz" -OutFile "$env:TEMP\spark3.tgz"
tar -xzf "$env:TEMP\spark3.tgz" -C "C:\tools\spark" --strip-components=1
```

![Imagen: Carpeta C:\tools\spark con Spark instalado](../images/06-spark-instalado.png)

## Paso 4: Instalar winutils.exe

Spark en Windows necesita unas utilidades nativas de Hadoop. Sin ellas, los jobs fallan.

```powershell
New-Item -ItemType Directory -Path "C:\hadoop\bin" -Force
New-Item -ItemType Directory -Path "C:\tmp" -Force
Invoke-WebRequest -Uri "https://raw.githubusercontent.com/steveloughran/winutils/master/hadoop-3.0.0/bin/winutils.exe" -OutFile "C:\hadoop\bin\winutils.exe"
$env:HADOOP_HOME = "C:\hadoop"
& "C:\hadoop\bin\winutils.exe" chmod 777 C:\tmp
```

Para que sea permanente, agrega `HADOOP_HOME=C:\hadoop` en las variables de entorno del sistema.

![Imagen: winutils.exe en C:\hadoop\bin](../images/07-winutils.png)

## Paso 5: Conectar el Worker

En Windows, los scripts de Spark vienen en `.sh` (no `start-worker.cmd`). Asi que uso `spark-class.cmd` directamente:

```powershell
$env:HADOOP_HOME = "C:\hadoop"
$env:SPARK_HOME = "C:\tools\spark"
& "C:\tools\spark\bin\spark-class.cmd" org.apache.spark.deploy.worker.Worker spark://100.107.170.94:7077
```

> Cambia `100.107.170.94` por la IP Tailscale de la VM del padre.

Si todo sale bien, debe decir algo como `Successfully registered with master`.

![Imagen: Worker conectado al Master](../images/08-worker-conectado.png)

Ahora abro `http://100.107.170.94:8081` y ya deben aparecer **2 workers**.

## Comandos utiles

Para detener el worker:

```powershell
Get-Process -Name "java" | Where-Object { $_.CommandLine -match "Worker" } | Stop-Process -Force
```

Para volver a conectarlo, ejecuta el mismo comando del paso 5.

## Siguiente paso

Ya con los 2 workers conectados, te queda entender como Spark reparte el trabajo: [Conexion de Workers](./Conexion-de-Workers)
