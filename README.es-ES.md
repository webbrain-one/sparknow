

# Sparknow

<p align="center">
  <img src="assets/images/logo.png"  alt="logo"/>
</p>

El plugin Sparknow es una aplicación en Scala que utiliza listeners de Spark para recopilar métricas de métodos clave de Spark y enviarlas al Prometheus Pushgateway o a un Topic de Kafka para monitorear el rendimiento de los trabajos (jobs) de Spark.

El proyecto consta de dos módulos, **sink** y **spark-job**; el primero es el plugin real que recopila las métricas, mientras que el segundo es un ejemplo muy simple de un job de Spark que realiza un conteo de palabras de un libro, añadido únicamente con fines de pruebas y experimentación.

El plugin ha sido probado con las versiones de Spark 3.3.1 hasta la 3.5.1

### Arquitectura

![architecture](assets/images/architecture.png "Architecture")


## Métricas

Los siguientes métodos son los que se interceptan para recopilar métricas; para ver la lista completa de valores que se recopilan para cada acción, consulte el código directamente.

- **onTaskStart** (solo si el modo extendido está habilitado).
- **onTaskEnd** (solo si el modo extendido está habilitado).
- **onStageSubmitted**
- **onStageCompleted** 
- **onExecutorExcluded** 
- **onExecutorAdded** 
- **onExecutorRemoved**
- **onOtherEvent**
- **onJobStart**
- **onJobEnd**


## Propiedades de la Aplicación

| Property Name	                              | Default     | Meaning                                                                                                                                                                    | 
|---------------------------------------------|-------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| spark.sparknow.jobname       | no-job-name | Utilice este parámetro para establecer el nombre del job                                                                                                                                     | 
| spark.sparknow.extendedmode            | false       | Utilice este parámetro para configurar el plugin en el "modo extendido". El modo extendido también recopila métricas a nivel de tarea; tenga en cuenta que puede generar una gran cantidad de datos en la red. |
| spark.sparknow.pushgateway              | None        | Utilice este parámetro para configurar la dirección y el puerto para conectarse al pushgateway.                                                                                                  | 
| spark.sparknow.kafkaBroker | None        | Utilice este parámetro para configurar la dirección(es) de los brokers de Kafka.                                                                                                            | 
| spark.sparknow.kafkaTopic | None        | Utilice este parámetro para configurar el topic de destino para las métricas de Kafka.                                                                                                                  | 


## Pruebas Locales

Un clúster Spark standalone simple para su entorno de pruebas. Una solución a un `docker-compose up` de distancia para su entorno de desarrollo de Spark.

El compose de Docker creará los siguientes contenedores:

| container      | exposed ports |
|----------------|---------------|
| spark-master   | 9090 7077     |
| spark-worker-1 | 9091          |
| spark-worker-2 | 9092          |
| pushgateway | 9191          |
| prometheus | 9090          |
| grafana | 3000          |

## Instalación

Los siguientes pasos le permitirán ejecutar los contenedores de su clúster de Spark.

### Requisitos previos

- Docker instalado
- Docker Compose instalado

### Compilar los jars

#### Sink

> cd sink

> sbt assembly

Copie el archivo .jar creado en la carpeta target a ```infrastructure/spark/jars```

#### Spark Job

> cd spark-job

> sbt assembly

Copie el archivo .jar creado en la carpeta target a ```infrastructure/spark/jars```

### Compilar las imágenes

>cd infrastructure/spark/docker/

>./build-images.sh

### Ejecutar docker-compose

>docker-compose up -d


## Spark Submit

Una vez iniciado docker compose, para enviar (submit) la aplicación, conéctese a uno de los workers o al master y ejecute:

```sh
docker exec -it spark-master /bin/bash
```


```sh
/spark/bin/spark-submit --master spark://spark-master:7077 \ 
--driver-memory 1G \
--executor-memory 1G \
--conf spark.app.id=word-count-job \
--conf spark.driver.extraClassPath=/opt/spark-apps/sink-assembly-0.1.0-SNAPSHOT.jar \
--conf spark.extraListeners=com.afjcjsbx.sparknow.PushGatewaySink \
--conf spark.sparknow.pushgateway=pushgateway:9191 \
--conf spark.sparknow.jobname=myjob1 \
--conf spark.sparknow.extendedmode=true \
/opt/spark-apps/spark-job-assembly-0.1.0-SNAPSHOT.jar
```

## Push Gateway 

Si ha elegido usar **PushGatewaySink** en lugar de **KafkaSink**, las métricas recopiladas se enviarán al PushGateway a través de una solicitud HTTP POST. Puede verificar las métricas en tiempo real accediendo a ```localhost:9191``` (si no ha cambiado el puerto en el compose de Docker).

![push-gateway](assets/images/push-gateway-1.png "Metrics")

Puede expandir las métricas agregadas para ver los valores.

![push-gateway-values](assets/images/push-gateway-2.png "Metrics values")


## Grafana (WIP)

## ¿Qué falta por hacer?

- Implementar más Sinks para enviar métricas a nuevos sistemas.
