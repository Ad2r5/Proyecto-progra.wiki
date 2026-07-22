# Conexion de Workers

Ya con las dos maquinas conectadas, Spark las usa para repartir el trabajo. Aqui te explico como pasa eso.

## Como fluye un job

Cuando ejecuto algo en Zeppelin, esto es lo que pasa:

```
  Yo escribo el codigo
        |
        v
  ┌──────────┐
  │  Driver  │  arma el plan del job
  └─────┬────┘
        v
  ┌──────────┐
  │  Master  │  decide quien hace que
  └─────┬────┘
        |  reparte las tareas
        v
  ┌──────────────────────────────┐
  │  Worker 1 (VM padre)         │
  │  Worker 2 (maquina hijo)     │
  └──────────────────────────────┘
        |
        v
  Resultados parciales al Driver
```

## Que hace cada pieza

| Pieza | Que hace |
|-------|----------|
| Driver | Arma el plan, lo manda al Master, junta los resultados |
| Master | Decide en que worker corre cada tarea |
| Worker | Ejecuta las tareas y guarda datos en memoria |
| Executor | Proceso dentro del Worker que corre las tasks |

## Como se reparten los datos

Por ejemplo, si corro esto:

```scala
%spark
spark.range(0, 10000000, 1, 8).count()
```

1. Spark crea 8 particiones (el ultimo parametro)
2. El Master reparte las 8 particiones entre los 2 workers
3. Cada worker corre 4 tareas en paralelo
4. Los resultados se combinan en el Driver

## Ver los 2 workers

Abro `http://100.107.170.94:8081` en el navegador. En la seccion **Workers** deben aparecer 2 filas, una por cada maquina.

![Imagen: Spark Master UI con los 2 workers conectados](../images/09-spark-ui-2-workers.png)

## Puertos que usa Spark

| Puerto | Para que |
|--------|----------|
| 7077 | Master RPC (los workers se conectan aqui) |
| 8081 | Master UI (donde veo los workers) |
| 4040 | UI de la app (durante un job) |
| 8080 | Zeppelin |
| 37000-39999 | Shuffle y almacenamiento de los executors |

## Latencia entre maquinas

Como la conexion pasa por Tailscale, hay algo de latencia (30-200 ms dependiendo de la distancia). Para la mayoria de jobs esto no importa, solo se nota si hay mucho shuffle.

Para medirla:

```powershell
ping 100.107.170.94
```

## Volver

- [Home](./Home)
- [Maquina Padre](./Maquina-Padre)
- [Maquina Hijo](./Maquina-Hijo)
