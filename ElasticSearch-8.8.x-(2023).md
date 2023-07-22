## What is ElasticSearch

Elasticsearch is a distributed, free and open search and analytics engine for all types of data, including textual, numerical, geospatial, structured, and unstructured

## Setup ElasticSearch and Kibana

#### 1. Run in Docker
```
docker run --name mac-elasticsearch -e "discovery.type=single-node" -e "xpack.security.enabled=false" -e "xpack.security.http.ssl.enabled=false" --net elastic -p 9200:9200 -it docker.elastic.co/elasticsearch/elasticsearch:8.8.0
docker run --name mac-kibana --net elastic -p 5601:5601 docker.elastic.co/kibana/kibana:8.8.0
```

* `xpack.security.enabled=false` will allow client to access `http://localhost:9200` without asking for username and password
* `xpack.security.http.ssl.enabled=false` will disable TSL and allow us to use HTTP instead of HTTPS

#### 2. Open Kibana
* http://localhost:5601/

#### 3. Configure Kibana
* Enter ElasticSearch URL : http://mac-elasticsearch:9200
* Enter Verification code from the terminal


