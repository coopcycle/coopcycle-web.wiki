### Connect to PostgreSQL through Docker

```
docker-compose exec postgres psql -U postgres -d coopcycle
```

### Connect to Redis through Docker

```
docker-compose exec redis redis-cli -h redis -p 6379
```

### Connect to Tile38 through Docker

```
docker-compose exec tile38 tile38-cli
```

### Profiling the Webpack production build locally

```
docker-compose run webpack node_modules/.bin/encore production --json > stats.json
```

Then you can upload the `stats.json` file on [Webpack Analyse Tool](http://webpack.github.io/analyse/)

### Configure Grafana for development

Grafana is available on [localhost:3000](http://localhost:3000). 

Login into Grafana with username `admin` and password `admin`

Click on [Add data source](http://localhost:3000/datasources/new?gettingstarted)

```
Name: Graphite
Type: Graphite
---
URL: http://localhost:7000
Access: direct
```

You can now create dashboards.

### Configuring Firebase Cloud Messaging

It is possible to [test remote push notifications](https://github.com/coopcycle/coopcycle-app/wiki/Using-the-Android-Emulator#testing-remote-push-notifications) locally on Android using the emulator. 

To achieve this, you need to define `fcm_server_api_key` in `app/config/parameters.yml` 

In [Firebase Console](https://console.firebase.google.com/), go to _Settings > Cloud Messaging_ & grab the **Sender ID**

### Test Stripe webhooks locally

To test Stripe webhooks locally, install [Stripe CLI](https://stripe.com/docs/stripe-cli) & launch it

```
stripe listen --load-from-webhooks-api --forward-to localhost
```