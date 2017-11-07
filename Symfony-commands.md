#### Commands that you can run in development for some goodness

<hr>

```
docker-compose run php bin/demo
```

Drop the current database, create a fresh one and populate it with fixtures data.

<hr>

```
docker-compose run php bin/console coopcycle:orders:random <restaurant_id> <username> <delivery_date> 
```

Create an order for the given restaurant and the given username with the delivery date.