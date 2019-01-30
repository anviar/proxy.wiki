# Docker
## Building image
> docker build --network=host --tag pyproxy .
## Running
> docker run -v /etc/pyproxy.yml:/opt/proxy/config.yml pyproxy 
