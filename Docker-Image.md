https://github.com/ceurws/lod/issues/16 calls for a docker image to be created

This page describes the steps to run a local CEUR-WS copy using docker
### Steps
1. get a copy of the www and ftp directories
2. simple direct serving
3. fixing link handling

### get a copy of the www and ftp directories
Adapt user@host in the synchronizing script below
```
#!/bin/bash
# WF 2020-06-03

wd=$(pwd)
for dir in www ftp
do
  cd $wd
  # create the target directory if it does not exist yet
  if [ ! -d $dir ]
  then
    echo "creating $dir ..."
    mkdir $dir 
  fi
  cd $dir
  # synchronize the given directory 
  rsync -avz <user@host>:$dir/* .
done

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

As of 2020-06 in some 2800 HTML files there are 2-6 hard links to http://ceur-ws.org in the HTML files. On average there a 3.8 such hard links per HTML file. See "Script to analyze static links" below on  how this statistic was derived.

#### Idea to fix the static content "on the fly"
* https://stackoverflow.com/questions/40133/getting-apache-to-modify-static-webpages-on-the-fly
  * https://httpd.apache.org/docs/2.4/mod/mod_ext_filter.html

The fix is now part of the Dockerfile there is a followup issue as mentioned in https://stackoverflow.com/questions/42160214/permission-denied-with-apache-filter. So for the time being the replace is hard coded in filter.conf instead of being in an external script.

#### Initial Ubuntu 18.04 LTS docker image
* The commit https://github.com/ceurws/lod/commit/fa86d0ae7f451ef9ab2bf5627435ca95b12a9880 has three initial files:
  * Dockerfile
  * build
  * run

that allow to build a special Ubuntu 18.04 Apache 2.4 Webserver and run it against a local www ceur-wg.org copy by mounting that volume to /var/www/html  

#### Steps to get docker image running
```
git clone https://github.com/ceurws/lod
cd docker
./build
./run -s
```
The run script has a usage and a few options:
```
./run -h
./run [-b|--bash|-h|--help|-k|--kill|-s|--start]

-b | --bash: start a bash terminal shell within the currently running container
-h | --help: show this usage
-k | --kill: stop the docker image
-s | --start: start the docker image
```
so to inspect your environment you might want to run
```
./run -b
```
to check what is going on in the Ubuntu 18.04 image file

When you change any of the relevant files while you have running container based on the current image you might want to use the command sequence:
```
./build
./run -k
./run -s
./run -b
```
to rebuild the container, stop and remove the currently running container - restart a new container based on the current image and check everything from your browser and within the console opened with run -b.


### Script to analyze static links
```
#!/bin/bash
# WF 2020-06-02
# script to check for external links
nums=/tmp/ceur-ws-staticlinks.txt

#
# count the static links to the given link in all
# html files found
#
getLinkCounts() {
  local l_link="$1"
  for h in $(find . -name "*.html")
  do
    grep "$l_link" "$h"  | wc -l >> $nums
  done 
}

# see https://stackoverflow.com/a/9789898/1497139
calcStatistics() {
  cat $nums | awk '
{
   a += $1;
   b[++i] = $1;
}
END {
    m = a/NR; # mean
    for (i in b)
    {
        d += (b[i]-m)^2;
        e += (b[i]-m)^3;
        f += (b[i]-m)^4;
    }
    va = d/NR; # variance
    sd = sqrt(va); # standard deviation
    sk = (e/NR)/sd^3; # skewness
    ku = (f/NR)/sd^4-3; # standardized kurtosis
    print "N,sum,mean,variance,std,SEM,skewness,kurtosis"
    print NR "," a "," m "," va "," sd "," sd/sqrt(NR) "," sk "," ku
}
'
}

if [ ! -f $nums ]
then
  echo "getting link counts"
  getLinkCounts  "http://ceur-ws.org" 
fi
wc -l $nums
calcStatistics
```