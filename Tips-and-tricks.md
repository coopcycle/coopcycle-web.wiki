### Connect to PostgreSQL through Docker

```
docker-compose exec postgres psql -U postgres -d coopcycle
```

### Connect to Redis through Docker

```
docker-compose run redis redis-cli -h redis -p 6379
```

### Testing the Webpack production build locally

```
docker-compose run -e NODE_ENV=production webpack node_modules/.bin/webpack -p
```