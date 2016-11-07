[![Awesome](https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)](https://github.com/sindresorhus/awesome)

The meirlbot project is composed of many different components. This page gives a brief overview of each of the components, the programming languages and technology used, as well as an explanation of how all the components work together.

There are six main parts to the meirlbot project:

| Part Name    | Main Language   | Purpose    |
|--------------|-----------------|------------|
| MemeTrend Bot | Python       | The purpose of the MemeTrend Bot is to continually check me_irl's new page and try to determine if a new meme will become popular. When a meme is found then the redditId and the current upvote total is saved to the MongoDB database and the MemeCreator Bot is started.|
| MemeCreator Bot | Python | The purpose of the MemeCreator Bot is to generate new spicy memes. Using a MongoDB database with memes that have been found by the MemeTrend Bot to be new hot memes, the MemeCreator Bot attempts to create a new meme using a similar image and caption and then post that meme to the me_irl subreddit.|
| MemeExchange Bot | Meteor.js | A website for displaying the created memes as well as viewing meme trends. There is also a admin panel for running the project |
| MongoDB | MongoDB | A non-relational no SQL database to store all the meme related information |
| RabbitMQ | RabbitMQ | A json messaging server for communication between scripts, the MongoDB database, and the log writer |
| LogWriter | Python | Simple python script that takes in messages from RabbitMQ and writes them to a log file |

## Message System
The meirlbot project uses the RabbitMQ message server system to exchange messages between the different python scripts. A simple message to the logging framework will allow the logger project to log it. The database runs a similar system where a message can run update, remove, or fetch operations on the MongoDB database. Check out the [RabbitMQ Schema page for more information](https://github.com/tmoon8730/meirlbot/wiki/RabbitMQ-Schema)