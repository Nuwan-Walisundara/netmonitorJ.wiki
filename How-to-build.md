# How to build 
The project consists of two submodules

## * net-util/
 main monitoring service.This contains the implementations of monitoring.
## * report-recorder/
 A mocking report publishing service which exposes a rest service consume the JSON input.

All the project needs to build using maven 3.3 or above and require java 8. The build process can be done running the command "mvn clean install ".