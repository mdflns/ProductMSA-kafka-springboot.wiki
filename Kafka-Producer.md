```
sh-5.1$ cd /usr/bin
sh-5.1$ 
sh-5.1$ ./kafka-console-producer --bootstrap-server kafka-1:9092 --topic my-topic
>Hello world!
>Hello world!2
>Hello world!3
>^Csh-5.1$ 
```

- message를 key로 구분
```
sh-5.1$ ./kafka-console-producer --bootstrap-server kafka-1:9092 --topic my-topic --property "parse.key=true" --property "key.separator=:"
Warning: --property is deprecated and will be removed in a future version. Use --reader-property instead.
>firstName:John
>John Doe
org.apache.kafka.common.KafkaException: No key separator found on line number 2: 'John Doe'
        at org.apache.kafka.tools.LineMessageReader.parse(LineMessageReader.java:177)
        at org.apache.kafka.tools.LineMessageReader$1.hasNext(LineMessageReader.java:132)
        at org.apache.kafka.tools.ConsoleProducer.loopReader(ConsoleProducer.java:99)
        at org.apache.kafka.tools.ConsoleProducer.start(ConsoleProducer.java:71)
        at org.apache.kafka.tools.ConsoleProducer.main(ConsoleProducer.java:60)
sh-5.1$ 
```