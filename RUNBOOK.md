# Start the whole stack
cd ~/customer-platform/customer-infra
docker compose up -d

# Stop
docker compose down

# Rebuild a single service (Java email consumer)
docker compose build --no-cache --progress=plain email-service
docker compose up -d --force-recreate --no-deps email-service
docker logs -f email-service

# Kill stale container if name collision happens
docker rm -f email-service || true

# List topics (internal listener from inside kafka container)
docker exec -it kafka kafka-topics.sh --list --bootstrap-server kafka:9092

# Create topics (idempotent)
docker exec -it kafka kafka-topics.sh --create --if-not-exists \
  --topic customer.notifications --bootstrap-server kafka:9092 \
  --replication-factor 1 --partitions 1

docker exec -it kafka kafka-topics.sh --create --if-not-exists \
  --topic customer.info --bootstrap-server kafka:9092 \
  --replication-factor 1 --partitions 1

docker exec -it kafka kafka-topics.sh --create --if-not-exists \
  --topic locker.composite --bootstrap-server kafka:9092 \
  --replication-factor 1 --partitions 1

# Produce (host -> EXTERNAL 9094)
docker exec -it kafka kafka-console-producer.sh \
  --broker-list localhost:9094 \
  --topic customer.notifications

# Consume (inside broker -> INTERNAL 9092)
docker exec -it kafka kafka-console-consumer.sh \
  --bootstrap-server kafka:9092 \
  --topic customer.notifications --from-beginning

# Check consumer group & lag
docker exec -it kafka kafka-consumer-groups.sh \
  --bootstrap-server kafka:9092 \
  --group email-group --describe
