# Alertas de tránsito de Waze en Santiago: scraping y procesamiento con Pig

Proyecto del curso de Sistemas Distribuidos (UDP). Recolecta las alertas que aparecen en el [mapa en vivo de Waze](https://www.waze.com/es-419/live-map/) para Santiago, las guarda y después las limpia y agrupa con Apache Pig sobre Hadoop.

## Módulos

**Scraper (`scraper.py`).** Usa Selenium con Chrome en modo headless y BeautifulSoup. La ciudad se divide en 4 zonas (Maipú, Conchalí, Providencia y Pudahuel) y cada una se scrapea en un hilo distinto con `ThreadPoolExecutor`, para cubrir más alertas en menos tiempo.

**Almacenamiento.** Las alertas se guardan en MySQL con la ventana de tiempo, el tipo de alerta, la zona y la cantidad.

**Filtrado y agrupación (`filtrado.pig`).**
- Saca filas vacías o con conteo inválido.
- Normaliza tipo y zona.
- Agrupa por tipo, zona y ventana de tiempo, y genera el total de incidentes con una descripción.
- El resultado queda en HDFS.

## Tecnologías

Python, Selenium, BeautifulSoup, MySQL 8, Apache Pig, Hadoop 3.2 (HDFS), Docker Compose.

## Cómo correrlo

1. Levantar los contenedores:
   ```bash
   docker compose up --build
   ```
2. En otra terminal, ejecutar el scraper:
   ```bash
   docker compose run --rm waze-scraper
   ```
3. Entrar al contenedor de Pig y subir el CSV a HDFS:
   ```bash
   docker exec -it pig bash
   hdfs dfs -mkdir -p /user/hadoop
   hdfs dfs -put /data/alerts.csv /user/hadoop/alerts.csv
   ```
4. Ejecutar el filtrado:
   ```bash
   pig -x mapreduce /data/filtrado.pig
   ```
5. Ver los resultados:
   ```bash
   hdfs dfs -cat /user/hadoop/alertas_filtradas/part-*
   ```
