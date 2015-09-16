This system is designed to allow for users to access arbitrary log data files as soon as possible after they are collected.   With as much automation as possible. 

# Requirements

# Use cases
## Want to replay a log file 
### scenario(process)
TODO

## Want to Edit a log file
### scenario(process)
* Download a copy of a log file
* (optional) Make a copy of the log 
* User edits the log file
* User tells program to upload
* program marks log file as not uploaded
* program uploads the same as for new log file

## Want to upload a new log file
### scenario(process)
#### Have accesses to Server
* Create a log file (marked as not uploaded)
* Connect to the server
* Send file to the server 
* Mark file as being on the server

#### Does  not have accesses to the server 
* Create a log file (marked as not uploaded)
* Try to Connect to the server
* ReTry to Connect to the server
* On next startup Try to connect to the server
* If it can connect upload the file
* After the file has been uploaded (marked as uploaded)

## Want to delete a log file
  This action is not supported at this time

## Want to get stats about log files
### scenario(process)
  TODO

# Implementation

It was decided to sue Google drive to store all of our log files.  Google provides academic users with unlimited google drive space. Additionally they expose an api for pragmatic access to [Drive](https://developers.google.com/drive/v2/reference/).

TODO
