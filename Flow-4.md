Steps:
Log > Filebeat > Kafka > LogStash > Elastic Search > Kibana

Details:
Spring Application Log (Similiar to Step #1 logfile)

![Console Output](https://github.com/shah-smit/observability-spring-demo/blob/master/logs/screenshots/flow%20%234/Console%20Output.png)

Filebeat will read the log and push it to Kafka on a topic `test`, consumer for Kafka the message sent from Filebeat will look like:

```json
{
   "@timestamp":"2020-06-30T08:34:28.178Z",
   "@metadata":{
      "beat":"filebeat",
      "type":"_doc",
      "version":"7.8.0"
   },
   "agent":{
      "hostname":"Smits-MacBook-Pro.local",
      "ephemeral_id":"b9779246-3cc9-408b-83ac-e69eeef3cd28",
      "id":"864be1a9-e233-4d41-8624-cf94e916a0b7",
      "name":"Smits-MacBook-Pro.local",
      "type":"filebeat",
      "version":"7.8.0"
   },
   "log":{
      "offset":11341,
      "file":{
         "path":"/Users/Smit/Downloads/chrome/observability/spring_app_log_file.log"
      }
   },
   "message":"2020-06-30 16:34:20.328  INFO 63741 --- [http-nio-8080-exec-7] c.e.o.controller.HomeController          : AUDIT_LOG >> customer id a8703",
   "tags":[
      "observability",
      "audit"
   ],
   "input":{
      "type":"log"
   },
   "ecs":{
      "version":"1.5.0"
   },
   "host":{
      "name":"Smits-MacBook-Pro.local"
   }
}
```

Once its received by Kafka, so will Logstash receive it (console from Logstash)

```
{
       "message" => "nice",
          "tags" => [
        [0] "kafka-stream"
    ],
    "@timestamp" => 2020-06-30T08:29:29.071Z,
      "@version" => "1"
}
{
       "message" => "{\"@timestamp\":\"2020-06-30T08:34:28.178Z\",\"@metadata\":{\"beat\":\"filebeat\",\"type\":\"_doc\",\"version\":\"7.8.0\"},\"agent\":{\"hostname\":\"Smits-MacBook-Pro.local\",\"ephemeral_id\":\"b9779246-3cc9-408b-83ac-e69eeef3cd28\",\"id\":\"864be1a9-e233-4d41-8624-cf94e916a0b7\",\"name\":\"Smits-MacBook-Pro.local\",\"type\":\"filebeat\",\"version\":\"7.8.0\"},\"log\":{\"offset\":11341,\"file\":{\"path\":\"/Users/Smit/Downloads/chrome/observability/spring_app_log_file.log\"}},\"message\":\"2020-06-30 16:34:20.328  INFO 63741 --- [http-nio-8080-exec-7] c.e.o.controller.HomeController          : AUDIT_LOG >> customer id a8703\",\"tags\":[\"observability\",\"audit\"],\"input\":{\"type\":\"log\"},\"ecs\":{\"version\":\"1.5.0\"},\"host\":{\"name\":\"Smits-MacBook-Pro.local\"}}",
          "tags" => [
        [0] "kafka-stream"
    ],
    "@timestamp" => 2020-06-30T08:34:29.222Z,
      "@version" => "1"
}
```

After which the following will be shown in Kibana:

![Kibana Output](https://github.com/shah-smit/observability-spring-demo/blob/master/logs/screenshots/flow%20%234/Kibana%20Output.png)