The buggy web server is a continually running web server which the buggy or other applications can communicate to record information.  The purpose of this server is to provide a central location to log and store all information about the buggy.  

It will allow for us to have a complete record of every action that happens involving the buggy. This service will also provide a space for more computationally costly models and simulations to be run.  

_______________________         ________________________                                          
|    on Buggy          |        |   on Server           |                                    
|                      |        |                       |  
|   Alice              | <----> |   webserver           |
|    MongoDB(local)    |        |    MongoDB            |
|                      |        |                       |
___________________              ________________________

Both the buggy and the server will have a database which can be merged offline.

Data on the server: 
record of data collection runs
record of logs (each log is a database) 
record of code deployments




Features under development:




The current webserver is hosted on aws, we use s3 for file storage and mongodb,
![sequence digram of uploading and downloading](sequenceDiagrams/logServerConnection.png "sequence digram of uploading and downloading from server")
