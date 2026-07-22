# Bienvenido a la wiki del Cluster Spark Distribuido

> Guia paso a paso para conectar dos maquinas fisicas (una con Spark Master + Zeppelin en una VM, otra con un Spark Worker) mediante una red mesh cifrada con Tailscale.

## Que encontraras aqui

Esta wiki documenta el laboratorio completo: desde la instalacion de las herramientas hasta la ejecucion de un job distribuido en las dos maquinas.

| Pagina | Que cubre |
|--------|-----------|
| [Maquina Padre](./Maquina-Padre) | Toda la configuracion de la VM con Spark Master, Worker y Zeppelin |
| [Maquina Hijo](./Maquina-Hijo) | Configuracion de la segunda PC con Spark Worker en Windows |
| [Conexion de Workers](./Conexion-de-Workers) | Como se unen los workers al master y como se distribuye el trabajo |
| [Problemas y Soluciones](./Problemas-y-Soluciones) | Todos los errores que aparecieron y como se resolvieron |
| [Verificacion y Pruebas](./Verificacion-y-Pruebas) | Comandos y paginas web para confirmar que todo funciona |

## Arquitectura del cluster

```
┌─────────────────────────────┐     ┌─────────────────────────────┐
│       MAQUINA PADRE         │     │       MAQUINA HIJO          │
│                             │     │                             │
│  ┌───────────────────────┐  │     │  ┌───────────────────────┐  │
│  │  spark-lab (VM Ubuntu) │  │     │  │  Windows 11           │  │
│  │                       │  │     │  │                       │  │
│  │  Spark Master 3.5.5   │◄─┼─────┼──┤  Spark Worker 3.5.5   │  │
│  │  spark://:7077        │  │     │  │  C:\tools\spark       │  │
│  │                       │  │     │  │                       │  │
│  │  Zeppelin 0.12.1      │  │     │  │  Java 17 (Temurin)    │  │
│  │  http://:8080         │  │     │  │                       │  │
│  └───────────────────────┘  │     │  │  winutils.exe         │  │
│                             │     │  │  C:\hadoop\bin        │  │
│  IP Tailscale:              │     │  └───────────────────────┘  │
│  100.107.170.94             │     │                             │
│                             │     │  IP Tailscale:              │
│  IP Local (VM NAT):         │     │  100.82.62.36               │
│  192.168.1.x                │     │                             │
└─────────────────────────────┘     └─────────────────────────────┘
         │                                    │
         └──────────── Tailscale ─────────────┘
                (Red mesh cifrada WireGuard)
```

![Imagen: Diagrama de arquitectura del cluster](../images/arquitectura-cluster.png)

## Que hace este cluster

Cuando ejecutas un job en Zeppelin (o con `spark-submit`), el Master de Spark reparte las tareas entre los workers conectados. En este laboratorio tenemos **2 workers**:

- **Worker 1**: corre dentro de la VM `spark-lab` (en la maquina padre)
- **Worker 2**: corre en la maquina hijo (en otra ubicacion geografica)

Ambos se ven entre si gracias a Tailscale, que crea una red privada virtual cifrada sin necesidad de abrir puertos en el router.

## Stack tecnologico

| Componente | Version | Rol |
|------------|---------|-----|
| Apache Spark | 3.5.5 | Motor de procesamiento distribuido |
| Apache Zeppelin | 0.12.1 | Notebooks interactivos |
| Java (OpenJDK / Temurin) | 17 | Runtime de Java para Spark |
| Tailscale | 1.98.9 | Red mesh cifrada (WireGuard) |
| Multipass | - | VM Ubuntu en la maquina padre |
| winutils.exe | hadoop-3.0.0 | Utilidades nativas para Spark en Windows |

## URLs del cluster (una vez levantado)

| Servicio | URL | Para que sirve |
|----------|-----|----------------|
| Spark Master UI | http://100.107.170.94:8081 | Ver workers conectados y recursos |
| Zeppelin | http://100.107.170.94:8080 | Crear y ejecutar notebooks |
| Spark App UI | http://100.107.170.94:4040 | Ver el detalle de un job en ejecucion |

> Las IPs `100.x.x.x` son asignadas por Tailscale y pueden variar entre reinicios. Consulta la pagina de la maquina padre para ver como obtener la IP actual.

## Por que Tailscale y no una VPN tradicional

- Es **gratis** para uso personal (hasta 100 dispositivos)
- **No requiere** abrir puertos en el router ni configurar NAT
- Funciona aunque las maquinas esten en **redes diferentes**
- Cifrado **WireGuard** de extremo a extremo
- Asignacion automatica de IPs de la red `100.x.x.x`

## Aviso importante sobre la cuenta de Tailscale

Para que las dos maquinas se vean, ambas deben iniciar sesion en Tailscale con la **misma cuenta** (o con cuentas que compartan una red). En esta guia usaremos el placeholder `<CUENTA_TAILSCALE_COMPARTIDA>` para no exponer credenciales reales.

## Empezar

1. Si vas a configurar el master, ve a [Maquina Padre](./Maquina-Padre)
2. Si vas a configurar el worker, ve a [Maquina Hijo](./Maquina-Hijo)
3. Si ya esta todo levantado y quieres validar, ve a [Verificacion y Pruebas](./Verificacion-y-Pruebas)
