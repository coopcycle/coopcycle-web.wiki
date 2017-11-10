The purpose of this page is to present our dispatch algorithm.

Discussion about the algorithm or further improvements is located here : https://annuel2.framapad.org/p/coopcycle-algorithm-feh76wI1Jg

We use [Redis](https://redis.io/) a key-value datastore with geospatial capacities to handle the dispatch.

When an `Order` is paid a `Delivery` object is created with the status `WAITING`. It is pushed in the `deliveries:waiting` Redis queue (`rpush`).

An [socket.io server](https://github.com/coopcycle/coopcycle-web/blob/5cd550f29106b6e4086d2e47431175e447b070df/js/api/dispatch/index.js) is responsible for the dispatch. It is basically an infinite loop which looks in the `deliveries:waiting` queue, pops a delivery out (`rpoplpush`) and try to find amongst the connected couriers the nearest and available for it. All couriers positions are stored in `couriers:geo`.


The core function is [here](https://github.com/coopcycle/coopcycle-web/blob/ee3a62fb931c4a01c4bf6adc46b524f4f9378316/js/api/models/Courier.js#L85) : 
 - get the couriers who are from within a certain radius around the delivery address
 - filter out unavailable couriers and the ones who already refused this particular delivery
 - take the closest one (i.e. the first one because we took care of sorting ASC)

If a courier is found : remove this delivery from `deliveries:waiting` and move it to `deliveries:dispatching` and send a message to the courier so he can accept/refuse the delivery.
If no courier is found : do nothing - this imply we keep handling the same delivery again and again.
