[![Awesome](https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)](https://github.com/sindresorhus/awesome)

The RabbitMQ messaging platform is used for communication between parts of the project as well as allowing for parallel processing.

The class RabbitMQHandler in the python file RabbitMQHandler.py is the base of all message sending. There are three other classes in the RabbitMQHandler.py file which use the base RabbitMQHandler class but blackbox the exchange names, queueTypes, and the routing_keys. 

Below are some explanations of the different classes and their uses:

## RabbitMQLogger
To send a message to the log file writer (which will write the msg to a log file):

1. Import the RabbitMQLogger: `from RabbitMQ.RabbitMQHandler import RabbitMQLogger`
2. Instantiate the RabbitMQLogger object: `logHandler = RabbitMQLogger()`
3. Use the object and the logMessage function: `logHandler.logMessage('this is a test')

## RabbitMQDatabase
To send a message to the database:

1. Import the RabbitMQDatabase: `from RabbitMQ.RabbitMQHandler import RabbitMQDatabase`
2. Instantiate the RabbitMQDatabase object by passing the MongoDB database collection name: `logHandler = RabbitMQDatabase('redditposts')`

From here there are several different options:

| Method Name       | Parameters         | Purpose          |
|-------------------|--------------------|------------------|
| databaseMessage   | msg, operation     | Send a message to the database and apply the operation to it. The operation can be either update or delete|
| fetchData         | msg                 | Queries the database with msg but then uses a remote procedure call method to return the data from the query to the calling method |