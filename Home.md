Intellipath Docker assignment 1

```
FROM ubuntu
RUN apt-get update
RUN apt-get install -y apache2
RUN apt-get install -y apache2-utils
RUN apt-get clean
COPY * /var/www/html/
EXPOSE 80
CMD ["apache2ctl", "-D","FOREGROUND"]
```
Website: https://github.com/hemanth22/website.git  
