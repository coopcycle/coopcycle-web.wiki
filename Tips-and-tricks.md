### Connect to PostgreSQL through Docker

```
docker-compose exec postgres psql -U postgres -d coopcycle
```

### Connect to Redis through Docker

```
docker-compose run redis redis-cli -h redis -p 6379
```

### Profiling the Webpack production build locally

```
docker-compose run webpack node_modules/.bin/encore production --progress --profile --json > stats.json
```

Then you can upload the `stats.json` file [here](http://webpack.github.io/analyse/)