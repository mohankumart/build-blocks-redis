# CoreEmail Redis Build Block

Dockerized Redis instance for CoreEmail applications (APIs, workers, etc.).

## Quick Start

### Start Redis
```bash
docker-compose up -d
```

### Stop Redis
```bash
docker-compose down
```

### View Logs
```bash
docker-compose logs -f redis
```

## Configuration

Redis is configured in [redis.conf](redis.conf) with the following defaults:

- **Port**: 6379
- **Max Memory**: 256MB (with LRU eviction policy)
- **Persistence**: RDB snapshots + AOF enabled
- **Network**: Binds to 0.0.0.0 (accessible from other containers)

### Memory Policy
The default `maxmemory-policy` is `allkeys-lru`, which evicts least recently used keys when memory limit is reached. Adjust in [redis.conf](redis.conf) if needed.

## Connecting from Other Applications

### Using Docker Compose
Add this to your application's `docker-compose.yml`:

```yaml
services:
  your-app:
    # ... your app config
    networks:
      - coreemail-network
    depends_on:
      - redis

networks:
  coreemail-network:
    external: true
```

**Connection string**: `redis://redis:6379`

### Using Docker Network
```bash
docker network create coreemail-network
docker-compose up -d
```

Then connect your app container to the `coreemail-network` network.

### Direct Connection (Development)
**Connection string**: `redis://localhost:6379`

## Health Check

```bash
docker exec coreemail-redis redis-cli ping
```

Should return `PONG`.

## Data Persistence

Redis data is persisted in a Docker volume named `redis-data`. To remove all data:

```bash
docker-compose down -v
```

## Environment

- **Image**: redis:7-alpine
- **Data Directory**: `/data` (mounted volume)
- **Config File**: `/usr/local/etc/redis/redis.conf`
