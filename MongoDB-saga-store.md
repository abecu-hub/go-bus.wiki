In order to use the MongoDB saga store you have to make sure the MongoDB instance you are connecting against is running in a replica set. For local development you can easily setup a docker container to run MongoDB in a single node replica set.

Start a container instance like this:

```shell script
docker run -p 27017:27017 -d --name mongodb-replset mongo mongod --replSet my-mongo-set
```

Connect to the mongo shell

```shell script
docker exec -it mongodb-replset mongo
```

Create a config object in the mongo shell

```javascript
config = {
    "_id" : "my-mongo-set",
    "members" : [
        {
            "_id" : 0,
            "host" : "localhost:27017"
        }
    ]
}
```

Initiate the replica set with the config object

```javascript
rs.initiate(config)
```

And that's it! Your mongodb instance is now running in a single node replica set.
