## 4. Start the container From your repository root:

```bash
docker compose -f docker-compose.claude.yml \
  --profile tools up -d --build
```

## Enter the container:

```bash
docker compose -f docker-compose.claude.yml \
  exec claude bash
```

## Then launch Claude:

```bash
claude
```

## Alternatively, launch Claude directly without opening Bash:

```text
docker compose -f docker-compose.claude.yml \
  exec claude claude
```
