- kafka producer에서 my-topic토픽으로 전송한 message를 kafka consumer에서 취득
```
sh-5.1$ 
sh-5.1$ ./kafka-console-consumer --topic my-topic --from-beginning --bootstrap-server kafka-1:9092
The consumer rebalance protocol (KIP-848) is production-ready! Set group.protocol=consumer to try it out. See https://kafka.apache.org/documentation/#consumer_rebalance_protocol
Hello world!
Hello world!2
Hello world!3
John
```