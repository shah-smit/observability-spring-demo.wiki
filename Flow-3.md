Steps:
Log > Filebeat > LogStash > Elastic Search > Kibana

Details:
Spring Application Log (Similiar to Step #1 logfile)

![Console Output](https://github.com/shah-smit/observability-spring-demo/blob/master/logs/screenshots/flow%20%233/Console%20Output.png)

Filebeat will read the log and push it to Logstash

```
{
          "type" => "log",
    "@timestamp" => 2020-06-30T04:37:18.935Z,
      "@version" => "1",
           "log" => {
          "file" => {
            "path" => "/Users/Smit/Downloads/chrome/observability/spring_app_log_file.log"
        },
        "offset" => 10846
    },
         "input" => {
        "type" => "log"
    },
           "ecs" => {
        "version" => "1.5.0"
    },
       "message" => "2020-06-30 12:37:16.900  INFO 63741 --- [http-nio-8080-exec-3] c.e.o.controller.HomeController          : AUDIT_LOG >> customer id d6ebe",
          "tags" => [
        [0] "observability",
        [1] "audit",
        [2] "beats",
        [3] "beats_input_codec_plain_applied"
    ],
      "hostname" => {
        "name" => "Smits-MacBook-Pro.local"
    },
         "agent" => {
                "type" => "filebeat",
             "version" => "7.8.0",
                "name" => "Smits-MacBook-Pro.local",
            "hostname" => "Smits-MacBook-Pro.local",
        "ephemeral_id" => "1ca4e838-eeaa-4b87-b52a-89fa385865b8",
                  "id" => "864be1a9-e233-4d41-8624-cf94e916a0b7"
    }
}
```

After which the following will be shown in Kibana:

![Kibana Output](https://github.com/shah-smit/observability-spring-demo/blob/master/logs/screenshots/flow%20%233/Kibana%20Output.png)