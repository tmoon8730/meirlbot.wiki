[![Awesome](https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)](https://github.com/sindresorhus/awesome)

Currently the meirlbot project is still in development and there is no simple easy way of installing the project or running it. Listed below are some steps to install and run the project.

## Prerequisites
| Software Name | Download Location | Start Command |
|---------------|-------------------|---------------| 
| MongoDB       | https://www.mongodb.com/download-center#community | `mongod` |
| RabbitMQ      | https://www.rabbitmq.com/download.html | `rabbitmq-server start` |
| Meteor.js     | https://www.meteor.com/                | `meteor`   |
| Python Libraries | https://pip.pypa.io/en/stable/installing | `pip install -r requirements.txt` |
| Google Application Credentials | https://developers.google.com/api-client-library/python/auth/api-keys | `export GOOGLE_APPLICATION_CREDENTIALS= (path to json file)` |


## Run Project
Meirlbot is split into several python files, each of which can be run separately, to make debugging and developing easier. To start any python file run `python (filename).py`. To fully function there are several background utility pieces that need to be running:

| Filename      | Directory Location     | Technology     |
|---------------|------------------------|----------------|
| MongoDBDatabase.py | MongoDB | Python, MongoDB (pymongo), RabbitMQ |
| logFileWriter.py | LogWriter | Python, RabbitMQ|
