1. Deploy a sample HTML website in any apache container, and demonstrate how we can dynamically change content in the container by making changes on the host machine ( Bind Mounts)  

`docker run -d -p 91:80 -v /home/bhemanth/ubuntuintelli/apache:/var/www/html --name=apache docker.pkg.github.com/hemanth22/website/webpage:2.1`

`docker run -d -p 92:80 -v /home/bhemanth/ubuntuintelli/nginx:/var/www/html --name=nginx docker.pkg.github.com/hemanth22/website/webpage:1.0`