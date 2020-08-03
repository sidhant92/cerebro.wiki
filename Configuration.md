The configuration is the first thing that you have to do to get started. Configuration basically outlines the document structure that you are going to give for indexing in a given index. This will be the superset and the actual document can have lesser keys than the outline.

**Note: If some field is not present in the configuration it will be filtered from the document.**

The configuration is divided into 3 parts:
## Index Settings
Index Settings basically define core things about the index. This includes
* Index Provider (`ELASTIC`) (Elastic Search is only supported for now)
* No of shards (Cannot be changed later)
* No of replicas (Can be changed later)

## Storage Settings
Storage Settings basically defines the document. It tells data type for each field, whether that field is searchable or not, etc. This takes a list of FieldConfig. FieldConfig has the following properties:
* Name
* Data Type (`STRING`, `INTEGER`, `BOOL`, `DECIMAL`) (Cannot be changed later)
* Container Data Type (`PRIMITIVE`, `LIST`) List is used for an array of values (Cannot be changed later)
* Analyzer (`STANDARD`) (Decides how the tokens are formed for this field) (Default is Standard which breaks on whitespace)
* Tokenize (whether you want to tokenize this field or not. should be false for keywords or URL's)
* Searchable (whether you want to make this field searchable or not, if not it can only be retrieved)
* Prefix Search enabled (Do you want to enable prefix search on this field, can be set only for String fields)
* Facet Required (do you want this attribute when computing facets)
* Properties (For nested fields, a list of FieldConfig which is recursive)

## Search Settings
Search Settings contains the following options:
* Query Strategy (`ALL_MATCH`, `ANY_MATCH`, `PREFIX_LAST`) (Can be changed during query)
* Max Values per Facet (Default 100)


To create the configuration for the first time use POST
```
curl --location --request POST '{{cerebro-endpoint}}/v1/index/users' \
--header 'Content-Type: application/json' \
--data-raw '{
    "index_name": "users",
    "storage_settings": {
        "fields": [
            {
                "name": "name",
                "data_type": "STRING",
                "container_data_type": "PRIMITIVE",
                "analyzer": "STANDARD",
                "tokenize": true,
                "searchable": true,
                "prefix_search_enabled": true,
                "properties": null
            },
            {
                "name": "age",
                "data_type": "INTEGER",
                "container_data_type": "PRIMITIVE",
                "analyzer": "STANDARD",
                "tokenize": true,
                "searchable": true,
                "prefix_search_enabled": false,
                "properties": null
            },
            {
                "name": "numbers",
                "data_type": "INTEGER",
                "container_data_type": "LIST",
                "analyzer": "STANDARD",
                "tokenize": true,
                "searchable": true,
                "prefix_search_enabled": false,
                "properties": null
            },
            {
                "name": "tags",
                "data_type": "STRING",
                "container_data_type": "LIST",
                "analyzer": "STANDARD",
                "tokenize": true,
                "searchable": true,
                "prefix_search_enabled": true,
                "properties": null
            },
            {
                "name": "address",
                "data_type": "INTEGER",
                "container_data_type": "LIST",
                "analyzer": "STANDARD",
                "tokenize": true,
                "searchable": true,
                "prefix_search_enabled": true,
                "properties": [
                    {
                        "name": "house_number",
                        "data_type": "STRING",
                        "container_data_type": "PRIMITIVE",
                        "analyzer": "STANDARD",
                        "tokenize": true,
                        "searchable": true,
                        "prefix_search_enabled": false,
                        "properties": null
                    },
                    {
                        "name": "pincode",
                        "data_type": "INTEGER",
                        "container_data_type": "PRIMITIVE",
                        "analyzer": "STANDARD",
                        "tokenize": true,
                        "searchable": true,
                        "prefix_search_enabled": false,
                        "properties": null
                    }
                ]
            }
        ]
    },
    "index_provider": "ELASTIC",
    "no_of_replicas": 2,
    "no_of_shards": 2,
    "search_settings": {
        "query_strategy": "PREFIX_LAST",
        "max_values_per_facet": 10
    }
}'
```

You can also get back the stored configuration by using GET
```
curl --location --request GET 'http://localhost:9998/v1/index/users'
```

The configuration can be updated to add more fields or modify existing ones later using PATCH
```
curl --location --request PATCH '{{cerebro-endpoint}}/v1/index/users' \
--header 'Content-Type: application/json' \
--data-raw '{
    "index_name": "users",
    "storage_settings": {
        "fields": [
            {
                "name": "name",
                "data_type": "STRING",
                "container_data_type": "PRIMITIVE",
                "analyzer": "STANDARD",
                "tokenize": true,
                "searchable": true,
                "prefix_search_enabled": true,
                "properties": null
            },
            {
                "name": "age",
                "data_type": "INTEGER",
                "container_data_type": "PRIMITIVE",
                "analyzer": "STANDARD",
                "tokenize": true,
                "searchable": true,
                "prefix_search_enabled": false,
                "properties": null
            },
            {
                "name": "numbers",
                "data_type": "INTEGER",
                "container_data_type": "LIST",
                "analyzer": "STANDARD",
                "tokenize": true,
                "searchable": true,
                "prefix_search_enabled": false,
                "properties": null
            },
            {
                "name": "tags",
                "data_type": "STRING",
                "container_data_type": "LIST",
                "analyzer": "STANDARD",
                "tokenize": true,
                "searchable": true,
                "prefix_search_enabled": true,
                "properties": null
            },
            {
                "name": "address",
                "data_type": "INTEGER",
                "container_data_type": "LIST",
                "analyzer": "STANDARD",
                "tokenize": true,
                "searchable": true,
                "prefix_search_enabled": true,
                "properties": [
                    {
                        "name": "house_number",
                        "data_type": "STRING",
                        "container_data_type": "PRIMITIVE",
                        "analyzer": "STANDARD",
                        "tokenize": true,
                        "searchable": true,
                        "prefix_search_enabled": false,
                        "properties": null
                    },
                    {
                        "name": "pincode",
                        "data_type": "INTEGER",
                        "container_data_type": "PRIMITIVE",
                        "analyzer": "STANDARD",
                        "tokenize": true,
                        "searchable": true,
                        "prefix_search_enabled": false,
                        "properties": null
                    }
                ]
            }
        ]
    },
    "index_provider": "ELASTIC",
    "no_of_replicas": 2,
    "no_of_shards": 2,
    "search_settings": {
        "query_strategy": "PREFIX_LAST",
        "max_values_per_facet": 10
    }
}'
```