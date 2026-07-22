# Conexion de Workers al Master

> Como se conectan los workers al Master y como Spark reparte el trabajo entre las dos maquinas.

## Flujo de conexion

```
Usuario / Zeppelin
        |
        v
  ┌──────────┐         ┌────────────────────┐
  │  Driver  │  -----> │  Spark Master      │
  │ (Zeppelin│  RPC    │  (VM en padre)     │
  │   o CLI) │         │  spark://7077      │
  └──────────┘         └────────┬───────────┘
                                |  registro + heartbeat
              ┌─────────────────┴────────────────┐
              v                                  v
      ┌──────────────┐                  ┌──────────────┐
      │  Worker 1    │                  │  Worker 2    │
      │  (VM padre)  │                  │  (PC hijo)   │
      │              │                  │              │
      │  CPU/RAM     │                  │  CPU/RAM     │
      │  disponibles │                  │  disponibles │
      └──────────────┘                  └──────────────┘
       (192.168.x.x NAT)                (100.82.62.36)
                                        via Tailscale
```

![Imagen: Flujo de como un job llega a los 2 workers](../images/15-flujo-job-distribuido.png)

## Que hace cada pieza

| Pieza | Que hace |
|-------|----------|
| Driver | Construye el plan logico del job, lo envia al Master, recibe resultados |
| Master | Asigna tareas a los workers, decide cuantos executors crear |
| Worker | Ejecuta las tareas y almacena datos en memoria/disco |
| Executor | Proceso JVM dentro del worker que corre las tasks |

## Como se reparten los datos

Cuando ejecutas `spark.range(0, 10000000, 1, 8).count()`:

1. Spark crea **8 particiones** (el ultimo parametro del `range`)
2. El Master reparte las 8 particiones entre los **2 workers** disponibles
3. Cada worker corre **4 tasks** en paralelo (4 cores disponibles)
4. Los resultados parciales se combinan en el Driver

Para verlo en accion:

```scala
%spark
spark.range(0, 10000000, 1, 8).rdd.getNumPartitions
// Devuelve: 8
```

## Ver los 2 workers conectados

Abre http://100.107.170.94:8081 en el navegador.

Deberias ver una tabla con **2 filas** en "Workers":

| Worker ID | Address | State | Cores | Memory |
|-----------|---------|-------|-------|--------|
| worker-... | 192.168.x.x:... | ALIVE | 4 | 8.0 GB |
| worker-... | 100.82.62.36:... | ALIVE | N | N GB |

![Imagen: Spark Master UI ahora con 2 workers](../images/16-spark-ui-2-workers.png)

## Puertos que usa Spark

| Puerto | Para que sirve |
|--------|----------------|
| 7077 | Master RPC (los workers se conectan aqui) |
| 8081 | Master Web UI |
| 4040 | Spark Application UI (durante un job) |
| 8080 | Zeppelin |
| Aleatorios altos (37000-39999) | Shuffle y block manager de los executors |

> **Importante**: si tienes firewall activo, estos puertos deben estar abiertos en ambas maquinas.

## Latencia entre las maquinas

La conexion pasa por los servidores de Tailscale, asi que la latencia depende de la distancia geografica. Una latencia de **30-200 ms** es normal y **no afecta** a la mayoria de jobs (solo importa en operaciones con mucho shuffle).

Para medir:

```powershell
ping 100.107.170.94
```

## Siguiente paso

- Si el cluster no se ve completo, ve a [Problemas y Soluciones](./Problemas-y-Soluciones)
- Si todo esta bien, ve a [Verificacion y Pruebas](./Verificacion-y-Pruebas)
