## Index API
```
// Get mapping of index
GET /kibana_sample_data_ecommerce/_mapping

// Update index mapping
PUT /kibana_sample_data_ecommerce/_mapping
{
  "properties": {
    "email": {
      "type": "keyword"
    }
  }
}

// Add multi-fields to an existing field
// We can search with `city` (Full text queries) or `city.raw` (Term-level Query) field
PUT /kibana_sample_data_ecommerce/_mapping
{
  "properties": {
    "city": {
      "type": "text",
      "fields": {
        "raw": {
          "type": "keyword"
        }
      }
    }
  }
}

```

## Search API

### Full text queries
```

// Match single field
GET /kibana_sample_data_ecommerce/_search
{
  "query": {
    "match": {
      "customer_full_name": "Eddie Underwood"
    }
  }
}

GET /kibana_sample_data_ecommerce/_search
{
  "query": {
    "match": {
      "products.product_name": "navy"
    }
  }
}

// Match single field
GET /kibana_sample_data_ecommerce/_search
{
  "query": {
    "multi_match" : {
      "query":    "this is a test", 
      "fields": [ "subject", "message" ] 
    }
  }
}
```

### Term-level quries

```
GET /kibana_sample_data_ecommerce/_search
{
  "query": {
    "term": {
      "customer_gender": "MALE"
    }
  }
}

GET /kibana_sample_data_ecommerce/_search
{
  "query": {
    "wildcard": {
      "customer_full_name.keyword": "Ma*"
    }
  }
}

GET /kibana_sample_data_ecommerce/_search
{
  "query": {
    "wildcard": {
      "customer_full_name.keyword": "Ma*"
    }
  },
  "from": 31,
  "size": 10
}
```