## 安装 Python3 依赖包和 Nginx

```
$ sudo apt-get update
$ sudo apt-get install python3-pip python3-dev nginx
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