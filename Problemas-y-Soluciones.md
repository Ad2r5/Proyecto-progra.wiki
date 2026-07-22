# Problemas y Soluciones

> Todos los errores que aparecieron durante el laboratorio y como se resolvieron. Si te topas con uno nuevo, aniadelo aqui para la proxima vez.

## Tabla resumen

| # | Problema | Causa | Solucion |
|---|----------|-------|----------|
| 1 | `InvalidClassException: serialVersionUID mismatch` | Spark 4.1.2 (hijo) != Spark 3.5.5 (padre) | Instalar misma version (3.5.5) en ambas maquinas |
| 2 | `tailscale: command not found` | Tailscale no esta en PATH de Windows | Usar la ruta completa: `& "C:\Program Files\Tailscale\tailscale.exe"` |
| 3 | `start-worker.cmd no existe` | Spark para Windows no incluye scripts `.cmd` en `sbin/` | Usar `spark-class.cmd org.apache.spark.deploy.worker.Worker` directamente |
| 4 | `Did not find winutils.exe` | Faltan las utilidades nativas de Hadoop en Windows | Descargar `winutils.exe` y setear `HADOOP_HOME` |
| 5 | Executors fallan con `exit code 1` | Driver en Linux, executor en Windows (incompatibilidad menor) | El worker se registra pero algunos jobs pueden fallar |
| 6 | `Connection timed out` entre maquinas | Tailscale no autenticado o cuenta incorrecta | Usar misma cuenta Tailscale en ambos dispositivos |
| 7 | `$SPARK_HOME` no se expande en `multipass exec` | `.bashrc` se salta en shells no interactivos | Exportar variables en `.profile` o usar ruta absoluta |
| 8 | `bash: line 1: /sbin/stop-master.sh: No such file or directory` | Misma razon que #7 | Definir las variables antes de invocar el script |

---

## Detalle de cada problema

### Problema 1: Versiones de Spark distintas

**Sintoma**

```
java.io.InvalidClassException: org.apache.spark.deploy.worker.Worker;
local class incompatible: stream classdesc serialVersionUID = XXXXX,
local class serialVersionUID = YYYYY
```

**Causa**

El Master (Spark 3.5.5 en la VM) y el Worker (Spark 4.1.2 en Windows) hablan protocolos de comunicacion distintos. Cada version de Spark cambia el `serialVersionUID` de sus clases internas, asi que no son compatibles.

**Solucion**

Instalar la **misma version exacta** en ambas maquinas. En este laboratorio se uso Spark 3.5.5.

```powershell
# Verificar version en Windows
& "C:\tools\spark\bin\spark-shell.cmd" --version

# Verificar version en la VM
multipass exec spark-lab -- bash -c '$SPARK_HOME/bin/spark-shell --version'
```

![Imagen: Captura del error InvalidClassException](../images/17-error-invalidclass.png)

---

### Problema 2: Tailscale no esta en PATH

**Sintoma**

```
tailscale : The term 'tailscale' is not recognized...
```

**Causa**

El instalador de Tailscale para Windows agrega el programa a `C:\Program Files\Tailscale\` pero **no lo agrega al PATH** del sistema. PowerShell no lo encuentra con el nombre corto.

**Solucion**

Usar siempre la ruta completa:

```powershell
& "C:\Program Files\Tailscale\tailscale.exe" status
```

O agregar Tailscale al PATH desde Configuracion > Sistema > Variables de entorno.

---

### Problema 3: `start-worker.cmd` no existe en Windows

**Sintoma**

```
& "$env:SPARK_HOME\sbin\start-worker.cmd" spark://...
El operador '&' no acepta la ruta porque no existe
```

**Causa**

El paquete `spark-3.5.5-bin-hadoop3.tgz` viene pensado para Linux/macOS. Solo trae los `.sh`. Windows usa `spark-class.cmd` para invocar clases Java directamente.

**Solucion**

Usar el nombre completo de la clase:

```powershell
& "C:\tools\spark\bin\spark-class.cmd" org.apache.spark.deploy.worker.Worker spark://100.107.170.94:7077
```

---

### Problema 4: `Did not find winutils.exe`

**Sintoma**

```
ERROR Shell: Did not find winutils.exe
java.io.FileNotFoundException: Could not locate Hadoop executable: C:\hadoop\bin\winutils.exe
```

**Causa**

Spark en Windows depende de las utilidades nativas de Hadoop (escritas en C++) para tareas como crear directorios temporales, leer permisos, etc.

**Solucion**

1. Crear carpeta `C:\hadoop\bin\`
2. Descargar `winutils.exe` desde https://github.com/steveloughran/winutils
3. Setear `HADOOP_HOME=C:\hadoop`
4. Dar permisos a `C:\tmp`:

```powershell
& "C:\hadoop\bin\winutils.exe" chmod 777 C:\tmp
```

![Imagen: Captura del error Did not find winutils](../images/18-error-winutils-faltante.png)

---

### Problema 5: Executors fallan con `exit code 1`

**Sintoma**

En el Spark Master UI, el worker aparece registrado pero los executors no arrancan:

```
ExecutorLostFailure: Executor 1 exited with code 1
```

**Causa**

Mezclar un Driver (Linux) con executors (Windows) puede dar problemas por:
- Diferencias en manejo de rutas
- Permisos distintos
- Incompatibilidades en librerias nativas

**Solucion**

Es una limitacion conocida. El worker se registra y se ve en el Master UI, pero al ejecutar jobs Spark puede que algunos fallen. Para una ejecucion 100% distribuida es preferible tener **ambas maquinas en el mismo sistema operativo** o usar una segunda VM en lugar de Windows nativo.

Para fines didacticos, los notebooks de Zeppelin corren en la VM y usan el Worker de Windows como apoyo; el `Worker 1` (VM) es el que hace la mayor parte del trabajo.

---

### Problema 6: `Connection timed out` entre maquinas

**Sintoma**

```
spark : Connection timed out: no further information
```

O al hacer ping desde Windows:

```
Pinging 100.107.170.94 with 32 bytes of data:
Request timed out.
```

**Causa**

Las maquinas no se ven en la red Tailscale. Las razones mas comunes:

1. La VM del padre no esta autenticada
2. La maquina hijo inicio sesion con una cuenta diferente
3. Tailscale no esta corriendo en alguno de los extremos

**Solucion**

Verificar en ambas maquinas:

```powershell
& "C:\Program Files\Tailscale\tailscale.exe" status
```

```bash
# En la VM
tailscale status
```

Las dos deben mostrar la misma red mesh con los mismos nodos. Si falta alguno, ejecutar:

```powershell
Start-Process "C:\Program Files\Tailscale\tailscale.exe" -ArgumentList "up"
```

o en la VM:

```bash
sudo tailscale up
㧪
```

---

### Problema 7: Variables de entorno no se expanden en `multipass exec`

**Sintoma**

```bash
multipass exec spark-lab -- bash -c '$SPARK_HOME/sbin/stop-master.sh'
bash: line 1: /sbin/stop-master.sh: No such file or directory
```

**Causa**

El archivo `~/.bashrc` de Ubuntu tiene al inicio:

```bash
case $- in
    *i*) ;;
      *) return;;
esac
```

Esto hace que `.bashrc` se "corte" en shells no interactivos (como los de `multipass exec`), por lo que las variables exportadas alli **no se cargan**.

**Solucion**

Exportar las variables en `~/.profile` (que si se carga en login shells) o usar rutas absolutas:

```bash
multipass exec spark-lab -- bash -c '/opt/spark/sbin/stop-master.sh'
```

Para que aplique en futuras sesiones, agregar al final de `~/.profile`:

```bash
export JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64
export SPARK_HOME=/opt/spark
export ZEPPELIN_HOME=/opt/zeppelin
export PATH=$JAVA_HOME/bin:$SPARK_HOME/bin:$SPARK_HOME/sbin:$ZEPPELIN_HOME/bin:$PATH
```

---

### Problema 8: Error de `master.sh` no encontrado (mismo origen que #7)

**Sintoma**

```
bash: line 1: /sbin/stop-master.sh: No such file or directory
```

**Causa**

Igual al problema 7: `$SPARK_HOME` no se expandio porque `.bashrc` no se cargo.

**Solucion**

Usar variable explicita o agregar las variables a `.profile` como se describe arriba.

---

## Como agregar un problema nuevo

Si encuentras un error no listado, documentalo asi:

1. Copia la plantilla de la seccion "Detalle de cada problema"
2. Llena: **Sintoma**, **Causa**, **Solucion**
3. Captura la pantalla del error y agregala a `docs/images/`
4. Actualiza la tabla resumen al inicio
5. Haz commit con prefijo `docs:`

## Siguiente paso

Volver a [Verificacion y Pruebas](./Verificacion-y-Pruebas) para confirmar que los problemas estan resueltos.
