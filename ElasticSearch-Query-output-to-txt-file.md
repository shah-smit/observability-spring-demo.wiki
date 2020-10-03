The particular demo, show how we can use ElasticSearch to query a particular index within a time range, and perform action based on the data returned.

Elastic Search Query:
```
GET /business_logstash_wbsp/_search
{
    "_source": "wbsp",
   "query":{
      "range":{
         "@timestamp":{
            "gte":"2020-10-01T00:01:00",
            "lt":"2020-10-03T16:00:00"
         }
      }
   }
}
```

The above query, is searching the index `business_logstash_wbsp` for the data between `2020-10-01T00:01:00` and `2020-10-03T16:00:00`. During the fetch, it will only gather field `wbsp` and no other field.

The output of the query looks like:
```
{
  "took" : 1,
  "timed_out" : false,
  "_shards" : {
    "total" : 1,
    "successful" : 1,
    "skipped" : 0,
    "failed" : 0
  },
  "hits" : {
    "total" : {
      "value" : 7,
      "relation" : "eq"
    },
    "max_score" : 1.0,
    "hits" : [
      {
        "_index" : "business_logstash_wbsp",
        "_type" : "_doc",
        "_id" : "hzr07XQBPTxunZpYis9c",
        "_score" : 1.0,
        "_source" : {
          "wbsp" : "smit           12345               1005000000000002"
        }
      },
      {
        "_index" : "business_logstash_wbsp",
        "_type" : "_doc",
        "_id" : "iDr07XQBPTxunZpYis9g",
        "_score" : 1.0,
        "_source" : {
          "wbsp" : "smit           12345               1005000000000002"
        }
      },
      {
        "_index" : "business_logstash_wbsp",
        "_type" : "_doc",
        "_id" : "gTr07XQBPTxunZpYgc9w",
        "_score" : 1.0,
        "_source" : {
          "wbsp" : "smit           12345               1005000000000002"
        }
      },
      {
        "_index" : "business_logstash_wbsp",
        "_type" : "_doc",
        "_id" : "ijr07XQBPTxunZpYkM8k",
        "_score" : 1.0,
        "_source" : {
          "wbsp" : "smit           12345               1005000000000002"
        }
      },
      {
        "_index" : "business_logstash_wbsp",
        "_type" : "_doc",
        "_id" : "gjr07XQBPTxunZpYgc-Z",
        "_score" : 1.0,
        "_source" : {
          "wbsp" : "smit           12345               1005000000000002"
        }
      },
      {
        "_index" : "business_logstash_wbsp",
        "_type" : "_doc",
        "_id" : "hDr07XQBPTxunZpYhM_v",
        "_score" : 1.0,
        "_source" : {
          "wbsp" : "smit           12345               1005000000000002"
        }
      },
      {
        "_index" : "business_logstash_wbsp",
        "_type" : "_doc",
        "_id" : "hTr07XQBPTxunZpYhM_y",
        "_score" : 1.0,
        "_source" : {
          "wbsp" : "smit           12345               1005000000000002"
        }
      }
    ]
  }
}
```
 
Once the data is availble in the index, we can use python `elastic-search` library to query the server, similiar to what we have seen above. Here is the python script, that reads the data, iterates through all records, and output the `wbsp` field value into a file.

```python
from datetime import datetime,timedelta
from elasticsearch import Elasticsearch


def get_file_name():
    return datetime.today().strftime('%Y-%m-%d')


def get_query_start_range():
    # Yesterday 3.30(UTC) -- SGT(11.30pm)
    yesterday = datetime.now() - timedelta(1)
    updatedDate = datetime.strftime(yesterday, '%Y-%m-%d')
    return updatedDate+"T15:30:00"


def get_query_end_range():
    # Today 3.30(UTC) -- SGT(11.30pm)
    today = datetime.today().strftime('%Y-%m-%d')
    return today+"T15:30:00"


def get_query_json():
    return {
        "_source": ["wbsp","@timestamp"],
        "query": {
            "range": {
                "@timestamp": {
                    "gte": get_query_start_range(),
                    "lt": get_query_end_range()
                }
            }
        }
    }


es = Elasticsearch(["http://localhost:9005"])

index_toSearch = "business_logstash_wbsp"

es.indices.refresh(index=index_toSearch)

res = es.search(index=index_toSearch, body=get_query_json())
print("Got %d Hits:" % res['hits']['total']['value'])

hs = open(get_file_name(), "a")
for hit in res['hits']['hits']:
    hs.write(hit['_source']['wbsp'])
    hs.write("\n")
hs.close()
```

Assumptions / Considerations:
- In this use-case, I have assumed that that needs to be query 24hour records from previous day 11.30pm to today 11.30pm. [Can be changed, but will require code modifications]
- No cron-job has been written (yet) to trigger the build for this python script to run and generate the file.
- Logstash will be sending data to Elastic search on index `business_logstash_wbsp` [Can be changed, but will require code modifications]
- Ruby Script at Logstash is still generating the WBSP format. The logic can be brought to python level, but may require additional effort.

Ref:

![Kibana_view](https://github.com/shah-smit/observability-spring-demo/blob/master/python/screenshots/kibana_view.png)

![File Output View](https://github.com/shah-smit/observability-spring-demo/blob/master/python/screenshots/File_output.png)

![Directory_view](https://github.com/shah-smit/observability-spring-demo/blob/master/python/screenshots/Directory_view.png)