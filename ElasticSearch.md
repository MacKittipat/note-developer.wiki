# ElasticSearch

## Run with Docker
```
docker run --name mac-elasticsearch -e "discovery.type=single-node" --net elastic -p 9200:9200 -it docker.elastic.co/elasticsearch/elasticsearch:8.8.0
```