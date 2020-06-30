Step 1:
Logs in the Spring Application (Sample)

```
2020-06-30 12:37:13.293  INFO 63741 --- [nio-8080-exec-1] c.e.o.controller.HomeController          : AUDIT_LOG >> customer id ab8c4
2020-06-30 12:37:13.293  INFO 63741 --- [nio-8080-exec-1] c.e.observability.aop.LoggingAdvice      : Method Invoked getDefaultGreeting in class class com.example.observability.service.GreetingService with args []
2020-06-30 12:37:13.293  INFO 63741 --- [nio-8080-exec-1] c.e.observability.aop.LoggingAdvice      : Method getDefaultGreeting return Hello Default
2020-06-30 12:37:13.461  INFO 63741 --- [nio-8080-exec-2] c.e.o.controller.HomeController          : AUDIT_LOG >> customer id 463b5
2020-06-30 12:37:13.461  INFO 63741 --- [nio-8080-exec-2] c.e.observability.aop.LoggingAdvice      : Method Invoked getDefaultGreeting in class class com.example.observability.service.GreetingService with args []
2020-06-30 12:37:13.461  INFO 63741 --- [nio-8080-exec-2] c.e.observability.aop.LoggingAdvice      : Method getDefaultGreeting return Hello Default
2020-06-30 12:37:16.900  INFO 63741 --- [nio-8080-exec-3] c.e.o.controller.HomeController          : AUDIT_LOG >> customer id d6ebe
2020-06-30 12:37:16.900  INFO 63741 --- [nio-8080-exec-3] c.e.observability.aop.LoggingAdvice      : Method Invoked getGreeting in class class com.example.observability.service.GreetingService with args [smit]
2020-06-30 12:37:16.903  INFO 63741 --- [nio-8080-exec-3] c.e.observability.aop.LoggingAdvice      : Method getGreeting return Hello smit
```

Step 2:
Out of which only logs with word "AUDIT_LOG" is sent to Logstash because of this line in filebeat.yml `include_lines: ['AUDIT_LOG']`

Step 3:
LogStash receives the log from Filebeat, sample:

```
{
          "type" => "log",
    "@timestamp" => 2020-06-30T04:24:47.564Z,
      "@version" => "1",
           "ecs" => {
        "version" => "1.5.0"
    },
         "input" => {
        "type" => "log"
    },
           "log" => {
          "file" => {
            "path" => "/Users/Smit/Downloads/chrome/observability/spring_app_log_file.log"
        },
        "offset" => 2036
    },
       "message" => "2020-06-30 12:24:39.747  INFO 63494 --- [http-nio-8080-exec-2] c.e.o.controller.HomeController          : AUDIT_LOG >> customer id 2e467",
          "tags" => [
        [0] "observability",
        [1] "beats",
        [2] "beats_input_codec_plain_applied"
    ],
      "hostname" => {
        "name" => "Smits-MacBook-Pro.local"
    },
         "agent" => {
                "type" => "filebeat",
             "version" => "7.8.0",
                "name" => "Smits-MacBook-Pro.local",
            "hostname" => "Smits-MacBook-Pro.local",
        "ephemeral_id" => "b91bb527-866e-4017-a721-c065b5631904",
                  "id" => "864be1a9-e233-4d41-8624-cf94e916a0b7"
    }
}
```

After which, Logs are sent to elastic search and finally displayed on Kibana:
![Audit Tagged Log](https://github.com/shah-smit/observability-spring-demo/blob/master/logs/screenshots/Audit_tagged.png)

CSV Reporting Sample: [Audit Tagged Log CSV](https://github.com/shah-smit/observability-spring-demo/blob/master/logs/screenshots/Audit_Tagged_logs.csv)