## 安装 Python3.6 和 Nginx

```
$ sudo add-apt-repository ppa:fkrull/deadsnakes
$ sudo apt-get update
$ sudo apt-get install python3.6 python3.6-dev nginx
```


## 在project中创建虚拟环境

```
$ cd ~/$(project_dir)
$ pip3 virtualenv venv
$ source venv/bin/activate
$ pip install -r requirements.txt
```


## 创建 uwsgi 入口文件

`uwsgi.py`



## 创建 uWSGI 配置文件

`uwsgi.ini`

```ini
[uwsgi]
module = wsgi:application

master = true
processes = 5

socket = myproject.sock
chmod-socket = 660
vacuum = true

die-on-term = true
```


## Reference：

1. [How To Serve Flask Applications with uWSGI and Nginx on Ubuntu 14.04](https://www.digitalocean.com/community/tutorials/how-to-serve-flask-applications-with-uwsgi-and-nginx-on-ubuntu-14-04)
2. [How do I install newer Python versions using apt-get?](http://askubuntu.com/questions/682869/how-do-i-install-newer-python-versions-using-apt-get)