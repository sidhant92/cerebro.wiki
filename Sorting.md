Cerebro also allows you to sort documents by custom fields. Default sorting is using internal ranking which is mostly based on relevance of the query. But a user might want to sort by custom fields.

Sorting is allowed on all supported data types. On Strings, it is only allowed for fields that are not tokenized.

The following params in the Search API allow sorting using custom fields:
1. sort_by (String) - field name by which you want to sort
2. sort_order (ASC, DESC)

Example:
```
curl --location --request POST 'http://localhost:9998/v1/index/users/search' \
--header 'Content-Type: application/json' \
--data-raw '{
	"sort_by": "age",
	"sort_order": "DESC"
}'
```


Sorting is also allowed on distance. For that the search API' requires the following parameteres:
1. center_point
2. sort_by_distance (true)
3. sort_order (ASC, DESC)

Example:
```
{
	"sort_order": "DESC",
	"sort_by_distance": true,
	"center_point": {
		"lat": 28.6471948,
		"lon": 76.9531794
	}
}
```

When sorting by distance, the actualy distance between the center point and the stored `_geo_location` is also returned
```
{
    "total_hits": 6,
    "next_page": true,
    "documents": [
        {
            "source": {
                "_geo_location": {
                    "lon": 76.7891857,
                    "lat": 30.7356786
                },
                "address": {
                    "pincode": 160019,
                    "house_number": "232"
                },
                "name": "sidhant",
                "numbers": [
                    12,
                    14
                ],
                "age": 54,
                "tags": [
                    "first",
                    "second"
                ]
            },
            "meta_data": {
                "distance": 232768.66027624655
            }
        },
        {
            "source": {
                "_geo_location": {
                    "lon": 76.7891857,
                    "lat": 30.7356786
                },
                "address": {
                    "pincode": 160019,
                    "house_number": "232"
                },
                "name": "sidhant aggarwal",
                "numbers": [
                    12,
                    14
                ],
                "age": 54,
                "tags": [
                    "first",
                    "second"
                ]
            },
            "meta_data": {
                "distance": 232768.66027624655
            }
        }
    ],
    "facets": null
}
```

Here the returned `distance` is always in `meters`