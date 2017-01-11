## step 1 
`git clone https://github.com/certbot/certbot.git` in root director

## step 2 
`cd certbot`

## step 3 
`./certbot-auto -d hostname`

### step 4
follow the table with your chosse


#### In case of error 
`OSError: Command /root/.local/share/letsencrypt/bin/python2.7 - setuptools pkg_resources pip wheel failed with error code 1`

solution => `locale-gen fr_FR.UTF-8`


#How To Secure Apache with Let's Encrypt on Ubuntu 16.04

`sudo apt-get update`
`sudo apt-get install python-letsencrypt-apache`