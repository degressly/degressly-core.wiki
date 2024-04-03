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
diff_publisher_bootstrap-servers=kafka:9092
diff_publisher_topic-name=diff_stream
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