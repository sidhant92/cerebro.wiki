Documents can be fetched in 2 ways:

## Getting by Id

The documents can be retrieved back by the id that was used to index them

```
curl --location --request GET 'http://localhost:9998/v1/index/users/document/1'
```

## Searching Documents
The documents can be searched by providing a search query. The Search API takes the following parameters:
* query (Optional) (If not passed all documents are returned in the index)
* query_strategy (Optional) If not passed the default one is used mentioned in the search settings
* return_facets (true/false)(Optional)
* facet_fields (Optional (Array) (Returns facets only for the fields specified or else returns all facets)
* query_fields (Optional) (Array) (Search is restricted to only these fields. Default behavior to search all searchable fields)
* filters (Optional) (String)
* per_page (Default is 10, Max 50)
* pageNo

```
curl --location --request POST 'http://localhost:9998/v1/index/users/search?query=first&geoQueryType=AROUND_RADIUS&per_page=10000' \
--header 'Content-Type: application/json' \
--data-raw '{
	"query": "sid"
}'
```

Response:
```
{
    "total_hits": 2,
    "next_page": false,
    "documents": [
        {
            "source": {
                "dummy": "zbc",
                "_geo_location": [
                    {
                        "lon": 76.7891857,
                        "lat": 30.7356786
                    },
                    {
                        "lon": 76.7891857,
                        "lat": 30.7356786
                    }
                ],
                "address": {
                    "pincode": 110019,
                    "house_number": "232"
                },
                "name": "sidhant aggarwal",
                "numbers": [
                    12,
                    14
                ],
                "age": 18,
                "tags": [
                    "first",
                    "second"
                ]
            },
            "meta_data": {}
        },
        {
            "source": {
                "dummy": "abc",
                "_geo_location": [
                    {
                        "lon": 76.7891857,
                        "lat": 30.7356786
                    },
                    {
                        "lon": 76.7891857,
                        "lat": 30.7356786
                    }
                ],
                "address": {
                    "pincode": 110019,
                    "house_number": "232"
                },
                "name": "sidhant aggarwal",
                "numbers": [
                    12,
                    14
                ],
                "age": 18,
                "tags": [
                    "first",
                    "second"
                ]
            },
            "meta_data": {}
        }
    ],
    "facets": null
}
```