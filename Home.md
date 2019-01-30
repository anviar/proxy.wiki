# Docker
## Building image
> docker build --network=host --tag pyproxy .
## Running
> docker run --mount type=bind,source=/etc/pyproxy.yml,target=/opt/proxy/config.yml pyproxy