## Delete containers & images

### Delete unused (exited) containers & images

Remove old docker containers:

`docker rm $(docker ps -q -f status=exited)`

`docker ps -a | grep Exit | cut -d ' ' -f 1 | xargs docker rm`

And for images:

`docker rmi $(docker images -q -f "dangling=true")`