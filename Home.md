Welcome to the my-docker-image wiki!


#from windows login to docker login: 
# $ docker login
# Error: Cannot perform an interactive login from a non TTY device

winpty docker login

docker login -u <Docker login id> -p <Docker Password>

sh buildDockerImage.sh -v 12.2.1.3 -g