## Prerequisite Setups

[https://github.com/chaseliu/notes/wiki/ASCVD-VM-Config#预备工作](https://github.com/chaseliu/notes/wiki/ASCVD-VM-Config#预备工作)


## Install Python3.6 and Nginx

```bash
$ sudo add-apt-repository ppa:fkrull/deadsnakes
$ sudo add-apt-repository ppa:nginx/stable
$ sudo apt-get update
$ sudo apt-get install python3.6 python3.6-dev nginx
```

## Install pip and virtualenv

```bash
$ cd
$ curl curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py
$ sudo python3.6 get-pip.py
$ sudo python3.6 -m pip install virtualenv
```


## Create virtual environment in project directory

```bash
$ cd $(project_dir)
$ python3.6 -m virtualenv venv
$ source venv/bin/activate
$ pip install -r requirements.txt
```


## Create WSGI entry point

`$ vim $(project_dir)/wsgi.py`

```python
import os
from app import create_app

application = create_app(os.getenv('FLASK_CONFIG', 'default'))

if __name__ == '__main__':
    application.run()
```


## Create uWSGI configuration

`$ vim $(project_dir)/uwsgi.ini`

```ini
[uwsgi]
module = wsgi:application
master = true
processes = 2

# Use ip:port socket
# IP + Port: accessible by Nginx server. Private net address is recommended.
socket = 10.0.1.8:5050

# Use unix socket
socket = $(project_name).sock

chmod-socket = 660
vacuum = true

die-on-term = true
logto = ./%n.log
```


## Create startup script

`$ sudo vim /etc/init/$(project_name).conf`

```ini
description "uWSGI server instance configured to serve..."

start on runlevel [2345]
stop on runlevel [!2345]

setuid jk
setgid www-data

env PATH=$(project_dir)/venv/bin
env FLASK_CONFIG=testing/production
chdir $(project_dir)
exec uwsgi --ini $(project_name).ini
```

```bash
$ sudo start/stop/restart $(project_name)
```


## Nginx configuration

```bash
$ sudo touch /etc/nginx/sites-available/$(project_name)
$ sudo ln -s /etc/nginx/sites-available/$(project_name) /etc/nginx/sites-enabled/$(project_name)
```

```nginx
server {
    listen 80;
    server_name $(domain_name);
    access_log /home/jk/log/report-viewer-access.log;
    error_log /home/jk/log/report-viewer-error.log;

    #############
    # front-end #
    #############
    root /home/jk/dist;

    location ~* \.(css|js)$ {
        expires max;
    }

    location ~* \.html$ {
        expires 0;
    }

    location ~* \.(eot|svg|ttf|woff|woff2) {
        add_header Access-Control-Allow-Origin *;
    }

    ############
    # back-end #
    ############
    location /api {
        include uwsgi_params;
        if ($request_method = 'OPTIONS') {
            add_header 'Access-Control-Allow-Origin' '*';
            add_header 'Access-Control-Allow-Methods' 'GET, POST, OPTIONS';
            add_header 'Access-Control-Allow-Headers' 'Authorization,Keep-Alive,X-Requested-With,If-Modified-Since,Cache-Control,Content-Type';
            add_header 'Access-Control-Max-Age' 1728000;
            add_header 'Content-Type' 'text/plain charset=UTF-8';
            add_header 'Content-Length' 0;
            return 204;
        }
        add_header 'Access-Control-Allow-Origin' '*';
        uwsgi_pass 10.0.1.8:5050;
    }
}
```


## Install Redis (Optional)

```bash
$ cd
$ wget http://download.redis.io/releases/redis-stable.tar.gz
$ tar xzf redis-stable.tar.gz
$ cd redis-stable
$ make
$ sudo make install
$ sudo utils/.install_server.sh
```


## Reference

1. [How To Serve Flask Applications with uWSGI and Nginx on Ubuntu 14.04](https://www.digitalocean.com/community/tutorials/how-to-serve-flask-applications-with-uwsgi-and-nginx-on-ubuntu-14-04)
2. [How do I install newer Python versions using apt-get?](http://askubuntu.com/questions/682869/how-do-i-install-newer-python-versions-using-apt-get)
3. [How To Install and Use Redis](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-redis)
4. [How To Install The Latest Version Of Nginx On Ubuntu 12.10](https://www.digitalocean.com/community/tutorials/how-to-install-the-latest-version-of-nginx-on-ubuntu-12-10)