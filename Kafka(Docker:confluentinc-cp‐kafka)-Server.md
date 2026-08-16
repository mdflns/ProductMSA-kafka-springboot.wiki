- docker-compose.yml
```
version: "3.8"

services:
  kafka-1:
    image: confluentinc/cp-kafka:latest
    container_name: kafka-1
    ports:
      - "9092:9092"
    environment:
      CLUSTER_ID: "WnLkTHhkQaiJbwP8FClPhw"
      KAFKA_NODE_ID: 1
      KAFKA_PROCESS_ROLES: broker,controller
      KAFKA_CONTROLLER_QUORUM_VOTERS: 1@kafka-1:9091,2@kafka-2:9091,3@kafka-3:9091
      KAFKA_LISTENERS: PLAINTEXT://:9090,CONTROLLER://:9091,EXTERNAL://:9092
      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://kafka-1:9090, EXTERNAL://${HOSTNAME:-localhost}:9092
      KAFKA_CONTROLLER_LISTENER_NAMES: CONTROLLER
      KAFKA_LISTENER_SECURITY_PROTOCOL_MAP: CONTROLLER:PLAINTEXT,PLAINTEXT:PLAINTEXT,EXTERNAL:PLAINTEXT
      KAFKA_INTER_BROKER_LISTENER_NAME: PLAINTEXT
      KAFKA_LOG_DIRS: /var/lib/kafka/data
    volumes:
      - ./volumes/kafka-1-data:/var/lib/kafka/data
    networks:
      - kafka-net
 
  kafka-2:
    image: confluentinc/cp-kafka:latest
    container_name: kafka-2
    ports:
      - "9094:9094"
    environment:
      CLUSTER_ID: "WnLkTHhkQaiJbwP8FClPhw"
      KAFKA_NODE_ID: 2
      KAFKA_PROCESS_ROLES: broker,controller
      KAFKA_CONTROLLER_QUORUM_VOTERS: 1@kafka-1:9091,2@kafka-2:9091,3@kafka-3:9091
      KAFKA_LISTENERS: PLAINTEXT://:9090,CONTROLLER://:9091,EXTERNAL://:9094
      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://kafka-2:9090, EXTERNAL://${HOSTNAME:-localhost}:9094
      KAFKA_CONTROLLER_LISTENER_NAMES: CONTROLLER
      KAFKA_LISTENER_SECURITY_PROTOCOL_MAP: CONTROLLER:PLAINTEXT,PLAINTEXT:PLAINTEXT,EXTERNAL:PLAINTEXT
      KAFKA_INTER_BROKER_LISTENER_NAME: PLAINTEXT
      KAFKA_LOG_DIRS: /var/lib/kafka/data
    volumes:
      - ./volumes/kafka-2-data:/var/lib/kafka/data
    networks:
      - kafka-net
 
  kafka-3:
    image: confluentinc/cp-kafka:latest
    container_name: kafka-3
    ports:
      - "9096:9096"
    environment:
      CLUSTER_ID: "WnLkTHhkQaiJbwP8FClPhw"
      KAFKA_NODE_ID: 3
      KAFKA_PROCESS_ROLES: broker,controller
      KAFKA_CONTROLLER_QUORUM_VOTERS: 1@kafka-1:9091,2@kafka-2:9091,3@kafka-3:9091
      KAFKA_LISTENERS: PLAINTEXT://:9090,CONTROLLER://:9091,EXTERNAL://:9096
      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://kafka-3:9090, EXTERNAL://${HOSTNAME:-localhost}:9096
      KAFKA_CONTROLLER_LISTENER_NAMES: CONTROLLER
      KAFKA_LISTENER_SECURITY_PROTOCOL_MAP: CONTROLLER:PLAINTEXT,PLAINTEXT:PLAINTEXT,EXTERNAL:PLAINTEXT
      KAFKA_INTER_BROKER_LISTENER_NAME: PLAINTEXT
      KAFKA_LOG_DIRS: /var/lib/kafka/data
    volumes:
      - ./volumes/kafka-3-data:/var/lib/kafka/data
    networks:
      - kafka-net
 
networks:
  kafka-net:
    driver: bridge
```

- environment.env
```
HOSTNAME=host.docker.internal
```

- /etc/hosts
```
127.0.0.1 host.docker.internal
```

- cmd(docker-compose)
```
c:\kafka>docker-compose -f docker-compose.yml --env-file environment.env up
```

- 새로운 Kafka Cluster ID를 랜덤으로 생성하는 경우
```
sh-5.1$ kafka-storage random-uuid
irzZdUMFTg2JCHyUN_pnEQ
sh-5.1$ 
```

- 상태 확인
```
sh-5.1$ kafka-metadata-quorum --bootstrap-server kafka-1:9090 describe --status
ClusterId:              WnLkTHhkQaiJbwP8FClPhw
LeaderId:               1
LeaderEpoch:            10
HighWatermark:          41485
MaxFollowerLag:         0
MaxFollowerLagTimeMs:   0
CurrentVoters:          [{"id": 1, "endpoints": ["CONTROLLER://kafka-1:9091"]}, {"id": 2, "endpoints": ["CONTROLLER://kafka-2:9091"]}, {"id": 3, "endpoints": ["CONTROLLER://kafka-3:9091"]}]
CurrentObservers:       []
sh-5.1$ 
```

- 초기화
```
c:\kafka>docker-compose up -d
time="2026-08-16T23:02:31+09:00" level=warning msg="c:\\kafka\\docker-compose.yml: the attribute `version` is obsolete, it will be ignored, please remove it to avoid potential confusion"
[+] up 3/3
 ✔ Container kafka-1 Started                                                                                        5.8s
 ✔ Container kafka-2 Started                                                                                        5.7s
 ✔ Container kafka-3 Started  
```

# Kafka · Docker · KRaft 구성 개념 정리

## 1. Kafka 기본 구성

Kafka를 애플리케이션 관점에서 사용할 때 주로 접하는 개념은 다음과 같다.

```text
Kafka Cluster
├── Broker 1
├── Broker 2
└── Broker 3
      │
      ├── Topic A
      ├── Topic B
      └── Topic C
```

### Broker

Kafka 서버 하나를 의미한다.

Producer가 메시지를 보내고 Consumer가 메시지를 가져가는 실제 데이터 처리를 담당한다.

### Topic

메시지를 논리적으로 분류하는 단위이다.

예:

```text
order-topic
payment-topic
user-topic
```

### Partition

Topic을 여러 개로 나누어 저장하는 단위이다.

```text
order-topic
├── Partition 0
├── Partition 1
└── Partition 2
```

Partition을 여러 Broker에 분산하면 Kafka의 병렬 처리와 확장이 가능하다.

---

## 2. Kafka Cluster

여러 Broker가 하나의 Kafka 시스템을 구성한 것을 Kafka Cluster라고 한다.

```text
Kafka Cluster
│
├── Broker 1
├── Broker 2
└── Broker 3
```

하나의 Broker만 사용할 수도 있지만, 운영환경에서는 여러 Broker를 구성하여 장애 대응과 확장성을 확보할 수 있다.

현재 Docker Compose 구성에서는 다음과 같이 3개의 Broker가 존재한다.

```text
kafka-1 → Node ID 1
kafka-2 → Node ID 2
kafka-3 → Node ID 3
```

---

## 3. ZooKeeper와 KRaft

기존 Kafka 구조에서는 Kafka Cluster의 Metadata와 Broker 관리를 위해 ZooKeeper를 사용했다.

```text
기존 구조

Kafka Broker
     │
     ↓
 ZooKeeper
```

최근 Kafka에서는 ZooKeeper를 제거하고 **KRaft**를 사용한다.

```text
KRaft 구조

Kafka Cluster
     │
     ├── Broker
     └── Controller
```

KRaft는 Kafka 자체에서 Cluster Metadata를 관리하는 방식이다.

현재 구성에는 ZooKeeper가 없으므로 **KRaft 모드**로 동작한다.

---

## 4. Controller

KRaft 환경에서는 Controller가 Kafka Cluster의 상태와 Metadata를 관리한다.

Broker가 주로 메시지와 Topic 데이터를 처리한다면 Controller는 Cluster 자체를 관리한다.

예를 들어 다음과 같은 Cluster Metadata를 관리한다.

* Topic 생성 및 삭제
* Partition 배치
* Broker 상태
* Cluster Metadata

현재 구성에서는 다음과 같이 설정되어 있다.

```yaml
KAFKA_PROCESS_ROLES: broker,controller
```

따라서 각 Kafka 노드가 Broker와 Controller 역할을 동시에 수행한다.

```text
kafka-1
├── Broker
└── Controller

kafka-2
├── Broker
└── Controller

kafka-3
├── Broker
└── Controller
```

---

## 5. Quorum

KRaft Controller들이 Cluster Metadata에 대해 합의하기 위해 구성하는 그룹을 **Controller Quorum**이라고 한다.

현재 설정:

```yaml
KAFKA_CONTROLLER_QUORUM_VOTERS:
  1@kafka-1:9091,
  2@kafka-2:9091,
  3@kafka-3:9091
```

따라서 Controller Quorum은 다음과 같이 구성된다.

```text
Controller Quorum
│
├── Node 1 → kafka-1:9091
├── Node 2 → kafka-2:9091
└── Node 3 → kafka-3:9091
```

Quorum 내에서는 하나의 Controller가 Leader가 되고 나머지가 이를 따라간다.

현재 확인 결과:

```text
LeaderId: 1
```

이므로 `kafka-1`이 현재 Controller Leader이다.

---

## 6. Node ID

각 Kafka 노드를 식별하기 위한 ID이다.

현재 구성:

```yaml
kafka-1:
  KAFKA_NODE_ID: 1

kafka-2:
  KAFKA_NODE_ID: 2

kafka-3:
  KAFKA_NODE_ID: 3
```

따라서 다음과 같이 대응된다.

```text
Node 1 → kafka-1
Node 2 → kafka-2
Node 3 → kafka-3
```

---

## 7. Cluster ID

Kafka Cluster 자체를 식별하는 고유 ID이다.

현재 Compose에서는 다음과 같이 지정되어 있다.

```yaml
CLUSTER_ID: "WnLkTHhkQaiJbwP8FClPhw"
```

실제 KRaft 상태 확인 결과:

```text
ClusterId: WnLkTHhkQaiJbwP8FClPhw
```

로 동일한 값이 확인되었다.

따라서 현재 실행 중인 Kafka Cluster가 Compose에서 지정한 Cluster ID를 정상적으로 사용하고 있음을 확인할 수 있다.

---

## 8. `kafka-storage random-uuid`

KRaft Kafka를 직접 초기화할 때 Cluster ID를 생성하기 위해 사용할 수 있는 명령이다.

```bash
kafka-storage random-uuid
```

실행하면 다음과 같은 Cluster ID가 생성된다.

```text
irzZdUMFTg2JCHyUN_pnEQ
```

생성된 ID를 사용하여 Storage를 초기화할 수 있다.

```bash
kafka-storage format \
  -t <cluster-id> \
  -c <server.properties>
```

일반적인 흐름은 다음과 같다.

```text
1. Cluster ID 생성
       ↓
kafka-storage random-uuid
       ↓
2. Storage 초기화
       ↓
kafka-storage format
       ↓
3. Kafka 시작
```

현재 Docker Compose에서는:

```yaml
CLUSTER_ID: "WnLkTHhkQaiJbwP8FClPhw"
```

를 사용하고 있으며 이미 KRaft Cluster가 정상적으로 초기화되어 있다.

따라서 이전에 생성한:

```text
irzZdUMFTg2JCHyUN_pnEQ
```

는 현재 Cluster ID와 관계없는 별도로 생성된 UUID이다.

---

## 9. Listener

Kafka가 네트워크 연결을 받을 주소와 포트를 정의한다.

현재 설정:

```yaml
KAFKA_LISTENERS:
  PLAINTEXT://:9090,
  CONTROLLER://:9091,
  EXTERNAL://:9092
```

각 Listener의 역할은 다음과 같다.

```text
9090 → Kafka Broker 통신
9091 → KRaft Controller 통신
9092 → 외부 클라이언트 접속
```

Node마다 외부 포트를 다르게 구성한다.

```text
kafka-1 → 9092
kafka-2 → 9094
kafka-3 → 9096
```

---

## 10. Advertised Listener

`KAFKA_LISTENERS`가 **Kafka가 실제로 연결을 받는 주소**라면, `KAFKA_ADVERTISED_LISTENERS`는 **Kafka가 클라이언트에게 알려주는 접속 주소**이다.

예:

```yaml
KAFKA_ADVERTISED_LISTENERS:
  PLAINTEXT://kafka-1:9090,
  EXTERNAL://localhost:9092
```

Docker 내부에서는:

```text
kafka-1:9090
```

을 사용하고 Docker 외부의 클라이언트에서는:

```text
localhost:9092
```

로 접속하도록 구성할 수 있다.

Kafka 클라이언트는 최초 접속 이후 Kafka가 전달하는 Broker 정보를 사용하므로 **Advertised Listener 설정이 중요하다.**

---

## 11. Docker Compose와 Kafka

현재 구조는 Docker Compose를 사용하여 3개의 Kafka Container를 실행한다.

```text
Docker Compose
│
├── kafka-1
│   ├── Broker
│   └── Controller
│
├── kafka-2
│   ├── Broker
│   └── Controller
│
└── kafka-3
    ├── Broker
    └── Controller
```

각 Container는 동일한 Cluster ID를 사용하고 서로 Controller Quorum을 구성한다.

---

## 12. Kafka 데이터 저장

Compose에는 다음 설정이 있다.

```yaml
KAFKA_LOG_DIRS: /var/lib/kafka/data
```

그리고:

```yaml
volumes:
  - ./volumes/kafka-1-data:/var/lib/kafka/data
```

따라서 Container 내부의 Kafka 데이터:

```text
/var/lib/kafka/data
```

가 호스트의:

```text
./volumes/kafka-1-data
```

에 저장된다.

kafka-2와 kafka-3도 각각 별도의 데이터 디렉터리를 사용한다.

```text
./volumes/
├── kafka-1-data/
├── kafka-2-data/
└── kafka-3-data/
```

Container를 재생성하더라도 Volume에 저장된 Kafka 데이터를 유지할 수 있다.

---

## 13. 현재 구성의 전체 구조

현재 Kafka 환경을 전체적으로 표현하면 다음과 같다.

```text
                    Kafka Cluster
                         │
                KRaft Controller Quorum
                         │
          ┌──────────────┼──────────────┐
          │              │              │
       kafka-1        kafka-2        kafka-3
       Node 1         Node 2         Node 3
          │              │              │
      Broker +       Broker +       Broker +
      Controller     Controller     Controller
          │              │              │
          └──────────────┼──────────────┘
                         │
                  Topic / Partition
                         │
                Producer / Consumer
```

---

## 14. 현재 KRaft 상태

KRaft 상태 확인 명령:

```bash
kafka-metadata-quorum \
  --bootstrap-server kafka-1:9090 \
  describe --status
```

확인된 결과:

```text
ClusterId:              WnLkTHhkQaiJbwP8FClPhw
LeaderId:               1
LeaderEpoch:            10
HighWatermark:          41485
MaxFollowerLag:         0
MaxFollowerLagTimeMs:   0
CurrentVoters:
  1 → kafka-1:9091
  2 → kafka-2:9091
  3 → kafka-3:9091
CurrentObservers:       []
```

### 상태 해석

| 항목                     | 의미                         | 현재 상태        |
| ---------------------- | -------------------------- | ------------ |
| `ClusterId`            | Kafka Cluster 식별자          | 정상           |
| `LeaderId`             | 현재 KRaft Controller Leader | Node 1       |
| `CurrentVoters`        | Controller Quorum 구성원      | Node 1, 2, 3 |
| `MaxFollowerLag`       | Leader 대비 최대 Metadata 지연   | 0            |
| `MaxFollowerLagTimeMs` | 최대 지연 시간                   | 0            |
| `CurrentObservers`     | 현재 Observer 노드             | 없음           |

따라서 현재 환경은 **3개의 Kafka Broker가 하나의 KRaft Cluster를 구성하고 있으며, 3개의 Controller가 Quorum을 구성하고 있고 `kafka-1`이 Controller Leader로 정상 동작하는 상태**이다.
