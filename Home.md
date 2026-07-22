# Bienvenido

Aqui te contamos como armamos nuestro cluster de Spark con dos computadoras conectadas por internet usando Tailscale.

## Que hicimos

Tomamos la guia de Spark distribuido con Multipass y Zeppelin, y la llevamos al siguiente nivel: conectamos una segunda computadora que esta en otra red para que tambien ayude a procesar datos.

Las dos maquinas que usamos:

- **La padre**: una Windows con Multipass, que tiene dentro la VM Ubuntu con el Master, un Worker local y Zeppelin
- **La hijo**: otra Windows 11 que se conecta como Worker

Para que se vieran entre si sin abrir puertos en el router, usamos **Tailscale**, que crea como una red privada virtual cifrada.

## Las paginas de esta wiki

| Pagina | De que trata |
|--------|--------------|
| [Maquina Padre](./Maquina-Padre) | Como dejamos lista la VM con todo |
| [Maquina Hijo](./Maquina-Hijo) | Como conectamos la segunda PC |
| [Conexion de Workers](./Conexion-de-Workers) | Como Spark reparte el trabajo entre las dos |

## Stack que usamos

| Herramienta | Version | Para que |
|-------------|---------|----------|
| Apache Spark | 3.5.5 | Procesar los datos |
| Apache Zeppelin | 0.12.1 | Escribir notebooks |
| Java | 17 | Lo que necesita Spark |
| Tailscale | 1.98.9 | Unir las dos maquinas |
| Multipass | - | Correr Ubuntu en Windows |
| winutils.exe | hadoop-3.0.0 | Spark en Windows |

## Donde ver el cluster

| Servicio | URL |
|----------|-----|
| Spark Master | http://100.107.170.94:8081 |
| Zeppelin | http://100.107.170.94:8080 |
| Spark App | http://100.107.170.94:4040 |

## Por que Tailscale

Lo elegimos porque:

- Es gratis para uso personal
- No hay que abrir puertos en el router
- Funciona aunque las maquinas esten en redes distintas
- El cifrado es seguro (usa WireGuard)
- Asigna IPs automaticas de la red `100.x.x.x`

Para que las dos maquinas se vean, ambas inician sesion en Tailscale con la misma cuenta.

## Por donde empezar

1. Si quieres replicar el master, ve a [Maquina Padre](./Maquina-Padre)
2. Si quieres conectar un worker, ve a [Maquina Hijo](./Maquina-Hijo)
3. Si quieres entender como se reparten los jobs, ve a [Conexion de Workers](./Conexion-de-Workers)
