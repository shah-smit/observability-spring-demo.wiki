`CustomClass.java`

```java
package com.example.demo;

import java.util.Map;
import org.springframework.boot.context.properties.ConfigurationProperties;
import org.springframework.stereotype.Component;

@Component
@ConfigurationProperties(prefix = "transaction")
public class CustomClass {

  private Map<String, String> message;

  public Map<String, String> getMessage() {
    return message;
  }

  public void setMessage(Map<String, String> message) {
    this.message = message;
  }

}
```


```java
package com.example.demo;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class CustomConfig {

  @Autowired
  private CustomClass aClass;

  @Bean
  public void getInit() {
    System.out.println(aClass.getMessage().get("1001"));
  }
}
```


application.properties:
```
transaction.message.1001=Transfer
transaction.message.1002=Transfer2
```