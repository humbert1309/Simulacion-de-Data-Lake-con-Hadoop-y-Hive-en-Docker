# Simulación de Data Lake con Hadoop y Hive en Docker

##  Objetivo
Este proyecto busca simular un **Data Lake** utilizando Hadoop y Hive dentro de contenedores Docker.  
La idea es practicar conceptos de Big Data, ETL y consultas SQL sobre datos almacenados en HDFS.

## Avance actual
- Instalación de Docker en WSL (Ubuntu).
- Descarga de imágenes necesarias:
  ```bash
  docker pull bde2020/hadoop-namenode:2.0.0-hadoop3.2.1-java8
  docker pull bde2020/hadoop-datanode:2.0.0-hadoop3.2.1-java8
  docker pull bde2020/hive:2.3.2-postgresql-metastore

 ## Próximos pasos
- Configurar un archivo docker-compose.yml para levantar Namenode, Datanode y Hive.
- Generar un dataset sintético en CSV con Python.
- Cargar el dataset en HDFS.
- Ejecutar consultas básicas con Hive.
- Documentar todo el proceso con capturas y diagramas de arquitectura.
  
## Herramientas
- Docker para la virtualización de servicios.
- Hadoop (HDFS) para almacenamiento distribuido.
- Hive para consultas SQL sobre datos en HDFS.
- Python para generación de datasets sintéticos.

## Roadmap
Este proyecto forma parte de un plan de 3 meses de práctica intensiva en ingeniería de datos.
Semana 1: Simulación de Data Lake con Hadoop y Hive en Docker.
Semana 2: ETL con Spark sobre datos de Kaggle.
Semana 3: Generación de datos sintéticos y pipeline de fraude.
Semana 4: Pipeline de streaming con Kafka + Spark.
