## What is ElasticSearch

* Elasticsearch is a distributed, free and open search and analytics engine for all types of data, including textual, numerical, geospatial, structured, and unstructured
* Elasticsearch is a distributed document store. 
* When a document is stored, it is indexed and fully searchable in near real-time within 1 second. Elasticsearch uses a data structure called an **inverted index** that supports very fast full-text searches
* An **inverted index** lists every unique word that appears in any document and identifies all of the documents each word occurs in.

## Run ElasticSearch and Kibana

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

## Text Analysis

### Overview
* Tokenizer 
  * Breaking a text down into smaller chunks, called tokens. In most cases, these tokens are individual words.
* Normallization
  * Example
    * `Quick` can be lowercased: `quick`.
    * `foxes` can be stemmed, or reduced to its root word: `fox`.
    * `jump` and `leap` are synonyms and can be indexed as a single word: `jump`.

### Analyzer
* 

## References
* https://codecurated.com/blog/basics-of-elasticsearch-for-developer/