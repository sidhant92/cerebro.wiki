Cerebro Supports the following types of Geo Queries:

1. Around Center Query

## Around Center Query
In this query type, you basically index a geo-point of points in documents. For this, there is a reserved key `_geo_location`. An example of a document having a geo-point is:
```
{
    "document": {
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
    }
}
```
`_geo_location` can be an array as well to support multiple geo-points
```
{
	"document": {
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
	}
}
```


### Searching
Now once the data is indexed we can issue geo-queries. The same search API is used for this. Following are the parameters needed:
* geoQueryType (`AROUND_RADIUS`)
* maxRadius (in meters)
* centerPointLatitude
* centerPointLongitude

```
curl --location --request GET 'http://localhost:9998/v1/index/users/search?geoQueryType=AROUND_RADIUS&maxRadius=100&centerPointLatitude=28.6471948&centerPointLongitude=76.9531794'
```

Along with these the previously mentioned params are supported as well such as filters, query etc.