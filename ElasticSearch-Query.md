# APIs

* Test with index, `kibana_sample_data_ecommerce`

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