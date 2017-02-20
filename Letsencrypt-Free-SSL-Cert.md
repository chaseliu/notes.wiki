This article describes how to secure API endpoint and website through free SSL certs signed by [Let's Encrypt](https://letsencrypt.org). Two examples are provided on Ubuntu 14.04 LTS machine:

- REST API endpoint behind Nginx reverse proxy server
- Self-deployed GitLab CE Omnibus server

This article is inspired by the following articles:

- <https://certbot.eff.org/#ubuntutrusty-nginx>
- <https://www.digitalocean.com/community/tutorials/how-to-secure-gitlab-with-let-s-encrypt-on-ubuntu-16-04>


## REST API endpoint

### Step 0

Make sure Nginx is installed and configured correctly with proxy pass to Flask server.

### Step 1

```sh
sudo su root
cd /root
wget https://dl.eff.org/certbot-auto
chmod a+x certbot-auto

# Replace 'example' and 'thing' with the site and domain that need to be secure
# One cert is able to secure multiple sites.
# One site can have multiple domains.

./certbot-auto certonly --webroot -w /var/www/example -d example.com -d www.example.com -w /var/www/thing -d thing.is -d m.thing.is
```

The command line may get stuck at the following step：

```sh
Install Python Packages...
```

This is because that `Certbot` is downloading packages from foreign server.

### Optional Step

```sh
cd
mkdir .pip
vim .pip/pip.conf
```

Copy the following pip.conf to the opened file:

```ini
[global]
index-url = http://mirrors.aliyun.com/pypi/simple/

[install]
trusted-host=mirrors.aliyun.com
```

Next:

```sh
source activate /root/.local/share/letsencrypt/activate
vim letsencrypt-requirements.txt

# Copy the following package dependencies to the opened text file

acme==0.9.3
certbot==0.9.3
certbot-apache==0.9.3
certbot-nginx==0.9.3
cffi==1.4.2
ConfigArgParse==0.10.0
configobj==5.0.6
cryptography==1.3.4
enum34==1.1.2
funcsigs==0.4
idna==2.0
ipaddress==1.0.16
letsencrypt==0.7.0
linecache2==1.0.0
mock==1.0.1
ndg-httpsclient==0.4.0
ordereddict==1.1
parsedatetime==2.1
pbr==1.8.1
pyasn1==0.1.9
pycparser==2.14
pyOpenSSL==16.0.0
pyparsing==2.1.8
pyRFC3339==1.0
python-augeas==0.5.0
python2-pythondialog==3.3.0
pytz==2015.7
requests==2.9.1
six==1.10.0
traceback2==1.4.0
unittest2==1.1.0
wheel==0.29.0
zope.component==4.2.2
zope.event==4.1.0
zope.interface==4.1.3
```

save and run:

```sh
pip install -r letsencrypt-requirements.txt
```

### Step 2

Continue from Step 1:

```
./certbot-auto certonly --webroot -w /var/www/example -d example.com -d www.example.com -w /var/www/thing -d thing.is -d m.thing.is
```

This command asks `letsencrypt` to visit `/.wellknown` for authentication. Make sure that Nginx has permission to read this directory with a proper site name.

```sh
chmod 700 /var/www/example/.well-known
```

After the authentication is done, following certs will be added to the listed directory.

```sh
/etc/letsencrypt/live/example.cn/cert.pem
/etc/letsencrypt/live/example.cn/chain.pem
/etc/letsencrypt/live/example.cn/fullchain.pem
/etc/letsencrypt/live/example.cn/privkey.pem
```

### Step 3

Change Nginx configuration to use SSL cert:

```
server {
        listen 443 ssl;

        server_name example.com;
        ssl_certificate /etc/letsencrypt/live/example.com/cert.pem;
        ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;
        ssl_protocols TLSv1 TLSv1.1 TLSv1.2;
        ssl_ciphers HIGH:!aNULL:!MD5;

        location / {
                # node or flask server behinds Nginx
                proxy_pass http://127.0.0.1:8090;
        }

}
```
