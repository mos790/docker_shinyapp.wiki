## Delete containers & images

### Delete unused (exited) containers & images

Remove old docker containers:

`docker rm $(docker ps -q -f status=exited)`

`docker ps -a | grep Exit | cut -d ' ' -f 1 | xargs docker rm`

And for images:

`docker rmi $(docker images -q -f "dangling=true")`

### Use volume in docker run

Example:

`docker run -p 3851:3838 -v /Stats_Publiques/dataspace/extraction_client_app/datas:/root/extraction_client_app/datas -v /Stats_Publiques/dataspace/extraction_client_app/inputs:/root/extraction_client_app/inputs -v /Stats_Publiques/dataspace/extraction_client_app/outputs:/root/extraction_client_app/outputs mos/extraction_client_app:0.0.1`

### Inspect volumes mounted

`docker inspect -f '{{ .Mounts }}' containerid`

### Logs of a docker compose

`docker logs -t -f <name-of-service>`