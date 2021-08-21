Welcome to the docker_shinyapp wiki!

### Docker commands (help)

Remove old docker containers
`docker rm $(docker ps -q -f status=exited)`
And for images:
`docker rmi $(docker images -q -f "dangling=true")`
