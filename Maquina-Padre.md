# Maquina Padre

Aqui te cuento como deje lista mi maquina, que es la que hace de master. Dentro de una VM con Ubuntu tengo Spark Master, un Worker local y Zeppelin.

## Que necesitas tener antes

- Multipass instalado en Windows
- Una VM llamada `spark-lab` con Ubuntu 24.04 (4 CPU, 8 GB RAM, 40 GB)
- Java 17, Spark 3.5.5 y Zeppelin 0.12.1 instalados en la VM

> Si aun no tienes la VM, revisa la guia `apache_spark_distribuido_multipass_zeppelin.md` (seccion 17).

## Paso 1: Instalar Tailscale en Windows

Tailscale es lo que me permite ver la otra maquina aunque este en otra red.

Abro PowerShell como Administrador y ejecuto:

```powershell
winget install Tailscale.Tailscale --accept-source-agreements
```

Despues de instalar, inicio sesion:

```powershell
Start-Process "C:\Program Files\Tailscale\tailscale.exe" -ArgumentList "up"
```

Se abre el navegador y me logueo con la cuenta compartida.

![Imagen: Tailscale instalado y autenticado en Windows](../images/01-tailscale-windows.png)

## Paso 2: Instalar Tailscale dentro de la VM

Entro a la VM desde PowerShell:

```powershell
multipass shell spark-lab
```

Instalo Tailscale:

```bash
sudo apt update
curl -fsSL https://tailscale.com/install.sh | sh
```

Y la autentico:

```bash
sudo tailscale up
```

Me aparece un enlace, lo abro en el navegador y me logueo con la misma cuenta.

![Imagen: Tailscale autenticado dentro de la VM](../images/02-tailscale-vm.png)

Para ver la IP que Tailscale le asigno a la VM:

```bash
tailscale ip -4
```

En mi caso me dio: `100.107.170.94`. Esa IP es la que le di a la otra maquina.

![Imagen: IP Tailscale de la VM](../images/03-vm-tailscale-ip.png)

## Paso 3: Arrancar Spark Master

Por defecto el Master solo escucha en `localhost`, asi que no se puede conectar nadie de afuera. Lo arranco con `--host 0.0.0.0` para que escuche en todas las interfaces (incluyendo la de Tailscale).

Detengo lo que este corriendo y arranco de nuevo:

```bash
export SPARK_HOME=/opt/spark
$SPARK_HOME/sbin/stop-master.sh
$SPARK_HOME/sbin/stop-worker.sh
$SPARK_HOME/sbin/start-master.sh --host 0.0.0.0 --webui-port 8081
$SPARK_HOME/sbin/start-worker.sh spark://localhost:7077
```

Verifico que todo este corriendo:

```bash
jps
```

Debe mostrar `Master`, `Worker` y `ZeppelinServer`.

![Imagen: jps mostrando los procesos de Spark](../images/04-jps-spark.png)

## Paso 4: Dejar las variables permanentes

Me di cuenta que las variables de entorno no se cargaban cuando ejecutaba comandos con `multipass exec`. El problema es que `.bashrc` se salta en shells no interactivos. La solucion fue poner las variables en `~/.profile`.

Edito el archivo:

```bash
nano ~/.profile
```

Y agrego al final:

```bash
export JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64
export SPARK_HOME=/opt/spark
export ZEPPELIN_HOME=/opt/zeppelin
export PATH=$JAVA_HOME/bin:$SPARK_HOME/bin:$SPARK_HOME/sbin:$ZEPPELIN_HOME/bin:$PATH
```

## Paso 5: Verificar que todo se ve

En PowerShell del anfitrion:

```powershell
& "C:\Program Files\Tailscale\tailscale.exe" status
```

Debe mostrar 3 dispositivos: la VM, mi Windows y la maquina hijo.

Abro el navegador en `http://100.107.170.94:8081` y veo el Master con 1 worker (el de la VM). Cuando conecte la otra maquina, apareceran 2.

![Imagen: Spark Master UI con 1 worker](../images/05-spark-ui-1-worker.png)

## URLs utiles

| Servicio | URL |
|----------|-----|
| Spark Master | http://100.107.170.94:8081 |
| Zeppelin | http://100.107.170.94:8080 |
| Spark App | http://100.107.170.94:4040 |

## Siguiente paso

Ahora conecta la otra maquina: [Maquina Hijo](./Maquina-Hijo)
