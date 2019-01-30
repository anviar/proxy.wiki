# Docker
## Building image
> docker build --network=host --tag pyproxy .
## Running
> docker run --detach --publish 1080 --mount type=bind,source=/etc/pyproxy.yml,target=/opt/proxy/config.yml pyproxy