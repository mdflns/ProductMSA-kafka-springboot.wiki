과정 중 나타났던 에러

1. kafka-3의 로컬 데이터와 현재 KRaft 메타데이터가 불일치
``` 
[2026-08-17 04:59:52,671] INFO Found stray log dir Log(dir=/var/lib/kafka/data/topic1-2, topicId=yq6NmNVCSl-2m8-kke6AaA, topic=topic1, partition=2, highWatermark=0, lastStableOffset=0, logStartOffset=0, logEndOffset=0): the topicId yq6NmNVCSl-2m8-kke6AaA does not exist in the metadata image. (org.apache.kafka.storage.internals.log.LogManager)
[2026-08-17 04:59:52,676] INFO Error while loading logs in /var/lib/kafka/data/topic1-2 in 945ms (5/5 completed in /var/lib/kafka/data) (kafka.log.LogManager)
[2026-08-17 04:59:52,676] INFO Error while loading logs in /var/lib/kafka/data/topic1-2 in 945ms (5/5 completed in /var/lib/kafka/data) (kafka.log.LogManager)
[2026-08-17 04:59:52,679] ERROR There was an error in one of the threads during logs loading: org.apache.kafka.common.errors.KafkaStorageException: The log dir /var/lib/kafka/data is already offline due to a previous IO exception. (kafka.log.LogManager)
[2026-08-17 04:59:52,679] ERROR There was an error in one of the threads during logs loading: org.apache.kafka.common.errors.KafkaStorageException: The log dir /var/lib/kafka/data is already offline due to a previous IO exception. (kafka.log.LogManager)
[2026-08-17 04:59:52,689] ERROR Encountered fatal fault: Error starting LogManager (org.apache.kafka.server.fault.ProcessTerminatingFaultHandler)
org.apache.kafka.common.errors.KafkaStorageException: The log dir /var/lib/kafka/data is already offline due to a previous IO exception.
```
-> 
1.1. Kafka를 완전히 초기화
```
docker compose down
```
1.2. C:\kafka\volumes의 디렉토리 전부 삭제

1.3. 다시 시작 
```
docker compose up -d
```
