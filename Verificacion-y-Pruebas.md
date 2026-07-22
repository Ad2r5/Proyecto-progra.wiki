# Verificacion y Pruebas

> Comandos y paginas web para confirmar que el cluster Spark esta funcionando correctamente con 2 workers (uno en la VM del padre, otro en la maquina hijo).

## Checklist rapido

Antes de empezar, confirma:

- [ ] La VM `spark-lab` esta encendida
- [ ] Tailscale esta corriendo en ambas maquinas (`tailscale status` muestra 3 nodos)
- [ ] El Master Spark esta corriendo en la VM (`jps` muestra `Master`)
- [ ] El Worker de la VM esta corriendo (`jps` muestra `Worker`)
- [ ] El Worker de Windows esta corriendo (PowerShell con `spark-class.cmd` sin errores)
- [ ] Puedes hacer `ping 100.107.170.94` desde Windows hijo

---

## Prueba 1: Ver los 2 workers en el Master UI

Abre en el navegador:

```
http://100.107.170.94:8081
```

Deberias ver una seccion **"Workers"** con **2 filas**:

| Worker ID | Address | State | Cores | Memory |
|-----------|---------|-------|-------|--------|
| worker-202... | 192.168.x.x:... | ALIVE | 4 | 8.0 GB |
| worker-202... | 100.82.62.36:... | ALIVE | N | M GB |

Si solo ves 1 worker, revisa [Problemas y Soluciones](./Problemas-y-Soluciones).

---

## Prueba 2: Ejecutar un job en Zeppelin

Abre Zeppelin:

```
http://100.107.170.94:8080
```

### 2.1 Crear un notebook

1. Click en **"Create new note"**
2. Nombre: `Prueba Cluster Distribuido`
3. Default Interpreter: `spark`
4. Click **Create**

### 2.2 Primer parrafo: verificar version

Crea un parrafo con:

```scala
%spark
spark.version
```

Debe devolver: `3.5.5`

### 2.3 Segundo parrafo: crear un DataFrame grande

```scala
%spark
val datos = spark.range(0, 100000000, 1, 8)
datos.count()
```

Resultado esperado: `100000000`

### 2.4 Tercer parrafo: ver el plan de ejecucion

```scala
%spark
spark.range(0, 10000000, 1, 8).explain(true)
```

Veras como Spark descompone el job en stages y tasks.

![Imagen: Zeppelin mostrando spark.range y resultado](../images/19-zeppelin-prueba-resultado.png)

---

## Prueba 3: Ver la ejecucion en tiempo real

Mientras un job esta corriendo, abre en otra pestana:

```
http://100.107.170.94:4040
```

Aqui veras:

- **Jobs**: la lista de jobs ejecutados
- **Stages**: cada job dividido en stages
- **Storage**: si hay datos en cache
- **Environment**: variables de Spark
- **Executors**: los executors activos (idealmente 2 o mas)

La seccion **"Executors"** debe mostrar al menos **2 entradas** con cores y memoria asignados.

![Imagen: Spark App UI con 2 executors activos](../images/20-spark-app-ui-2-executors.png)

---

## Prueba 4: Distribucion personalizada

Para forzar a Spark a usar los 2 workers, puedes crear DataFrames con muchas particiones:

```scala
%spark
val muchosDatos = spark.range(0, 50000000, 1, 16)
muchosDatos
  .repartition(16)
  .filter($"id" % 3 === 0)
  .groupBy("id")
  .count()
  .show(10)
```

Durante esta ejecucion, abre la Spark UI (puerto 4040) y revisa en **"Event Timeline"** si las tasks se distribuyen entre los 2 workers.

---

## Comandos de diagnostico

### Ver procesos Spark en la VM

```bash
multipass exec spark-lab -- bash -c 'export JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64 && jps'
```

Salida esperada:

```
Master
Worker
ZeppelinServer
Jps
```

### Ver el log del Master

```bash
multipass exec spark-lab -- tail -n 50 /opt/spark/logs/spark-ubuntu-org.apache.spark.deploy.master.Master-1-spark-lab.out
```

### Ver el log del Worker en Windows

El worker de Windows escribe a `C:\tools\spark\logs\` (o donde este apuntando la configuracion).

### Probar conectividad Tailscale

```powershell
& "C:\Program Files\Tailscale\tailscale.exe" ping 100.107.170.94
```

Debe responder `pong` desde la VM.

---

## Resumen de URLs

| Servicio | URL | Cuando abrirlo |
|----------|-----|----------------|
| Spark Master UI | http://100.107.170.94:8081 | Para ver workers, apps y recursos |
| Zeppelin | http://100.107.170.94:8080 | Para escribir y ejecutar notebooks |
| Spark App UI | http://100.107.170.94:4040 | Solo durante la ejecucion de un job |

---

## Que hacer si algo no funciona

1. **No veo 2 workers**: revisa [Problemas y Soluciones #6](./Problemas-y-Soluciones#problema-6-connection-timed-out-entre-maquinas) y [Problema #1](./Problemas-y-Soluciones#problema-1-versiones-de-spark-distintas)
2. **El job falla con error raro**: revisa los logs en `/opt/spark/logs/` de la VM
3. **Zeppelin no carga**: asegurate que `ZEPPELIN_HOME` esta definido y el servicio esta corriendo (`jps | grep Zeppelin`)

---

## Felicidades

Si llegaste hasta aqui con 2 workers visibles y un job ejecutado en Zeppelin, tienes un **cluster Spark distribuido real** funcionando entre dos maquinas en redes diferentes.

Volver al [Home](./Home)
