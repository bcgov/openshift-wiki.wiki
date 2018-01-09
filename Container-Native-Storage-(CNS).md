# Container Native Storage 

## Types:
* gluster-block
* gluster-file

## Usage:
Block storage
- RWO
- for metadata, logging, jenkins-data, sonarcube-data, etc
- non-critical data (like sonacube scan results, etc)

## File Storage
- RWX 
- Databases
- production data

Quotas:
Gluster-File: 10pv and 200Gi
Gluster-Block: 5pv and 200Gi

Deployment 
- Deployment strategy "RECREATE" > block or file
- Deployment strategy "ROLLING" -> file 

Access
* Single POD: block or file 
* Multiple PODs: file


