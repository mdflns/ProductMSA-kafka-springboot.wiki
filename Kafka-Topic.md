
```
sh-5.1$ ./kafka-topics --list --bootstrap-server host.docker.internal:9092
test-topic
test-topic2
sh-5.1$ 
```

```
sh-5.1$ ./kafka-topics --create --topic topic1 --partitions 3 --replication-factor 3 --bootstrap-server host.docker.internal:9092,host.docker.internal:9094
Created topic topic1.
sh-5.1$ 
```

```
sh-5.1$ ./kafka-topics --describe --bootstrap-server host.docker.internal:9092
Topic: topic1   TopicId: yq6NmNVCSl-2m8-kke6AaA PartitionCount: 3       ReplicationFactor: 3    Configs: min.insync.replicas=1
        Topic: topic1   Partition: 0    Leader: 3       Replicas: 3,1,2 Isr: 3,1,2      Elr:    LastKnownElr: 
        Topic: topic1   Partition: 1    Leader: 1       Replicas: 1,2,3 Isr: 1,2,3      Elr:    LastKnownElr: 
        Topic: topic1   Partition: 2    Leader: 2       Replicas: 2,3,1 Isr: 2,3,1      Elr:    LastKnownElr: 
Topic: test-topic       TopicId: e5RX4P4STnOwQ2s8PXMNsQ PartitionCount: 1       ReplicationFactor: 1    Configs: min.insync.replicas=1
        Topic: test-topic       Partition: 0    Leader: 1       Replicas: 1     Isr: 1  Elr:    LastKnownElr: 
Topic: test-topic2      TopicId: 4egmetHTS22Drf2QwhGC-g PartitionCount: 3       ReplicationFactor: 2    Configs: min.insync.replicas=1
        Topic: test-topic2      Partition: 0    Leader: 1       Replicas: 1,2   Isr: 1,2        Elr:    LastKnownElr: 
        Topic: test-topic2      Partition: 1    Leader: 2       Replicas: 2,3   Isr: 2,3        Elr:    LastKnownElr: 
        Topic: test-topic2      Partition: 2    Leader: 3       Replicas: 3,1   Isr: 1,3        Elr:    LastKnownElr: 
sh-5.1$ 
```