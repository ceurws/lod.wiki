https://github.com/ceurws/lod/issues/16 calls for a docker image to be created

This page describes the steps to run a local CEUR-WS copy using docker
### Steps
1. get a copy of the www directory
2. simple direct serving
3. 

### get a copy of the www directory
```
mkdir www
cd www
rsync -avz ceurws@mars.informatik.rwth-aachen.de:www/* .
```

see e.g. https://www.tecmint.com/install-apache-web-server-in-a-docker-container/

### simple direct serving
```
#!/bin/bash
# WF 2020-06-02
# adapt to your local www location
www=/hd/luxio/CEUR-WS/www
sudo docker run -dit --name ceur-ws -p 8880:80 -v $www:/usr/local/apache2/htdocs/ httpd:2.4 
```

### fixing link handling
The links on the http://ceur-ws.org/ website are relative to http://ceur-ws.org/ which is also the case for the locally hosted website. So with the simple direct serving clicking any link will link to the centrally hosted http://ceur-ws.org/ website and not the local copy. We'd like to change this behaviour.