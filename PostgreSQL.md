### JSON VS JSONB
* JSON type stores an exact copy of the input text, it will preserve semantically-insignificant white space between tokens, as well as the order of keys within JSON objects
* JSONB does not preserve white space, does not preserve the order of object keys, and does not keep duplicate object keys. If duplicate keys are specified in the input, only the last value is kept.

### Reference 
* https://www.postgresql.org/docs/current/datatype-json.html
* https://www.postgresql.org/docs/current/functions-json.html