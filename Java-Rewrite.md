# Meirlbot

Currently the MEIRLBOT project is undergoing a major and complete rewrite from Python / Meteor into Java Spring Boot. The project was getting too large to maintain easily as a Python project and the Java Spring platform will allow it to be more easily maintained. 

# Dependencies
Currently to run the project there are only two dependencies needed. The first is the [Spring Tool Suite](https://spring.io/tools/sts) and the second is [MongoDB](https://docs.mongodb.com/getting-started/shell/installation/)

# Overview
There are three main components to the project:

* MemeAPI - A simple REST API for all interactions with the MongoDB Database. To access the API use http://servername:8080/redditpost/

* MemeProcessor - A processor that determines trending memes and then creates new similar memes

* MemeExchange - A Spring MVC Web Application to display the memes and to act as a public face for the project

