springboot(3.1.5) 프로젝트 생성(maven)
```
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-web</artifactId>
		</dependency>
		<dependency>
			<groupId>org.springframework.kafka</groupId>
			<artifactId>spring-kafka</artifactId>
		</dependency>
```

- src/main/resources/application.properties
```
server.port=80

spring.kafka.producer.bootstrap-servers=127.0.0.1:9092,127.0.0.1:9094
spring.kafka.producer.key-serializer=org.apache.kafka.common.serialization.StringSerializer
spring.kafka.producer.value-serializer=org.springframework.kafka.support.serializer.JsonSerializer
```

- src/main/java/com/nazoogomtang/ws/products/KafkaConfig.java
```
package com.nazoogomtang.ws.products;

import org.apache.kafka.clients.admin.NewTopic;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.kafka.config.TopicBuilder;

import java.util.Map;

@Configuration
public class KafkaConfig {
    @Bean
    NewTopic createTopic(){
        return TopicBuilder.name("product-created-events-topic")
                .partitions(3)
                .replicas(3)
                .configs(Map.of("min.insync.replicas","2"))
                .build();
    }
}
```

* 프로젝트 run 후 kafka에서 topic describe하여 연동 확인
<img width="1206" height="205" alt="image" src="https://github.com/user-attachments/assets/02542678-d6be-4727-be75-4302e2320930" />

<img width="1341" height="121" alt="image" src="https://github.com/user-attachments/assets/25c92bf5-8998-4a42-8e1d-c38d2e97b737" />

