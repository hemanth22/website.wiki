Dynamically changing the index file with volume command.  

`docker run -d -p 91:80 -v /home/bhemanth/ubuntuintelli/apache:/var/www/html --name=apache docker.pkg.github.com/hemanth22/website/webpage:2.1`

`docker run -d -p 92:80 -v /home/bhemanth/ubuntuintelli/nginx:/var/www/html --name=nginx docker.pkg.github.com/hemanth22/website/webpage:1.0`

