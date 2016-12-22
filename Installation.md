[![Awesome](https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)](https://github.com/sindresorhus/awesome)

The meirlbot project is a Spring Boot application which runs out of the Spring Tool Suite. A deployable WAR file can be compiled and run on a Tomcat server for deployment. 

## Prerequisites
| Software Name | Download Location | Start Command |
|---------------|-------------------|---------------| 
| Spring Tool Suite | https://spring.io/tools |      |
| Tesseract | https://github.com/tesseract-ocr/tesseract | `tesseract <filename> <outputfile>` |
| MongoDB | https://www.mongodb.com/download-center#community | `mongod` |

## Run Project
To run the MemeProcessor the MemeAPI must be running and port 8090 must be free for the REST API. The MemeAPI requires a MongoDB Database to be running on port 27017. From here the projects can be compiled and run by using the run button in the Spring Tool Suite.