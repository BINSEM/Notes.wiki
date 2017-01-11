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

##Step 1 — Install the Let's Encrypt Client

`sudo apt-get update`
`sudo apt-get install python-letsencrypt-apache`

##Step 2 — Set Up the SSL Certificate

`sudo letsencrypt --apache -d example.com`

If you want to install a single certificate that is valid for multiple domains or subdomains, you can pass them as additional parameters to the command. The first domain name in the list of parameters will be the base domain used by Let’s Encrypt to create the certificate, and for that reason we recommend that you pass the bare top-level domain name as first in the list, followed by any additional subdomains or aliases:

`sudo letsencrypt --apache -d example.com -d www.example.com`

##Step 3 — Set Up Auto Renewal

`sudo crontab -e`

You may be prompted to select an editor:

Output
no crontab for root - using an empty one

Select an editor.  To change later, run 'select-editor'.
  1. /bin/ed
  2. /bin/nano        <---- easiest
  3. /usr/bin/vim.basic
  4. /usr/bin/vim.tiny

Choose 1-4 [2]:

Unless you're more comfortable with ed or vim, press Enter to use nano, the default.

Include the following content at the end of the crontab, all in one line:

`30 2 * * 1 /usr/bin/letsencrypt renew >> /var/log/le-renew.log`

Save and exit. This will create a new cron job that will execute the `letsencrypt-auto renew` command every Monday at 2:30 am. The output produced by the command will be piped to a log file located at `/var/log/le-renewal.log`.

### Ref: https://www.digitalocean.com/community/tutorials/how-to-secure-apache-with-let-s-encrypt-on-ubuntu-16-04