## Getting Started

Clone repository:
```bash
git clone https://github.com/degressly/degressly-core.git
cd degressly-core
```

### Running Docker singleton
```bash
docker build -f Dockerfile -t degressly-core:latest
docker run -p8000:8000 degressly-core:latest
```

### Running with docker-compose

Create .env file:
```bash
touch .env
nano .env
```

Sample `.env` file:
```
primary_host=http://host.docker.internal:9000
secondary_host=http://host.docker.internal:9001
candidate_host=http://host.docker.internal:9002
```
_Note on host names: https://docs.docker.com/desktop/networking/#i-want-to-connect-from-a-container-to-a-service-on-the-host_

```bash
docker build -f Dockerfile -t degressly-core:latest
docker compose up
```


### Running full degressly ecosystem with docker-compose:
Clone all repos and build docker images:
```bash
git clone https://github.com/degressly/degressly-core.git
git clone https://github.com/degressly/degressly-comparator.git
git clone https://github.com/degressly/degressly-downstream.git
docker build degressly-core/ -t degressly-core:latest 
docker build degressly-comparator/ -t degressly-comparator:latest 
docker build degressly-downstream/ -t degressly-downstream:latest 
cd degressly-core
```

Create .env file:
```bash
touch .env
```
```
spring_profiles_active=mongo
diff_publisher_bootstrap_servers=kafka:9092
diff_publisher_topic_name=diff_stream
primary_host=http://host.docker.internal:9000
secondary_host=http://host.docker.internal:9001
candidate_host=http://host.docker.internal:9002
MONGO_URL=<mongo_cluster_url>/<mongo_db_name>
MONGO_USERNAME=<mongo_username>
MONGO_PASSWORD=<mongo_password>
MONGO_DBNAME=<mongo_db_name>
```
_Note on host names: https://docs.docker.com/desktop/networking/#i-want-to-connect-from-a-container-to-a-service-on-the-host_ 

Run containers
```bash
docker compose --profile full up
```

### Config flags

| VM Options (When running jar)    | Environment Variables (When using Docker) | Example                                                  | Description                                                                  |
|----------------------------------|-------------------------------------------|----------------------------------------------------------|------------------------------------------------------------------------------|
| diff.publisher.bootstrap-servers | diff_publisher_bootstrap_servers          | false(default)                             \| kafka:9092 | Address of kafka bootstrap servers for integration with degressly-comparator |
| diff.publisher.topic-name        | diff_publisher_topic_name                 | diff_stream                                              | Kafka topic name for integration with degressly-comparator                   |
| primary.host                     | primary_host                              | http://localhost:9000 / http://host.docker.internal:9000 | Forwarding address of primary instance                                       |
| secondary.host                   | secondary_host                            | http://localhost:9001 / http://host.docker.internal:9001 | Forwarding address of secondary instance                                     |
| candidate.host                   | candidate_host                            | http://localhost:9002 / http://host.docker.internal:9002 | Forwarding address of candidate instance                                     |
| return.response.from             | return_response_from                      | PRIMARY(default) \| SECONDARY \| CANDIDATE               | Which instance's response is to be returned to the user.                     |
