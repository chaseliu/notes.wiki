This article explains how to complete the very basic configuration of a VM before development.

## Azure 创建虚拟机

- 使用Azure门户预览创建
- 地区: 中国北部
- 实例类型: A2v2（2核，4GB）
- 操作系统: Ubuntu 14.04
- 账户: <user> / <password>
- 存储账户: 自动生成
- 公网IP: <public_ip>
- 域名: <domain>
- 开放端口
  - 22: SSH
  - 80: HTTP
  - 443: HTTPS
  - 15672: RabbitMQ Management UI
  - 27017 MongoDB


## 固定IP

`https://docs.microsoft.com/en-us/powershell/azureps-cmdlets-docs/`


## 预备工作

```bash
# 修正系统语言包
sudo su -c 'echo LC_ALL="en_US.UTF-8" >> /etc/default/locale'
sudo locale-gen en_US.UTF-8
sudo dpkg-reconfigure locales

# 升级系统包
sudo apt-get update
sudo apt-get -y upgrade

# 安装 git
sudo apt-get install -y git

# 安装 zsh & oh-my-zsh
sudo apt-get install -y zsh
sh -c "$(curl -fsSL https://raw.github.com/robbyrussell/oh-my-zsh/master/tools/install.sh)"

# 重启
sudo reboot
```


## 安装 Node 环境

```bash
# 安装并使用 NVM 管理 Node 环境
curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.32.1/install.sh | bash
export NVM_NODEJS_ORG_MIRROR=https://npm.taobao.org/mirrors/node
source ~/.nvm/nvm.sh
nvm install lts/boron
nvm use lts/boron
nvm alias default lts/boron

# 安装 cnpm
npm --registry=https://registry.npm.taobao.org install cnpm -g
```


## 安装 Python 环境

```bash
# 下载并安装，安装过程中全程选默认值
cd
mkdir download && cd download
wget https://mirrors.tuna.tsinghua.edu.cn/anaconda/miniconda/Miniconda3-latest-Linux-x86_64.sh
bash Miniconda3-latest-Linux-x86_64.sh

# 添加 PATH
echo PATH="/home/jk/miniconda3/bin:$PATH" >> ~/.zshrc

# 设置 conda 源
conda config --add channels 'https://mirrors.tuna.tsinghua.edu.cn/anaconda/pkgs/free/'
conda config --set show_channel_urls yes
```


## 安装 MongoDB

```bash
sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv EA312927

# 注意以下链接中的 Ubuntu 版本号
sudo su -c "echo deb http://mirrors.tuna.tsinghua.edu.cn/mongodb/apt/ubuntu trusty/mongodb-org/stable multiverse >> /etc/apt/sources.list.d/mongodb.list"
sudo apt-get update
sudo apt-get install -y mongodb-org
```

### 登录
`root Jkom16099!@#`

### 修改启动配置

`/etc/mongod.conf`

请先创建配置中指向的路径文件夹

```yaml
storage:
  dbPath: /home/jk/data/mongodb
  journal:
    enabled: true

systemLog:
  destination: file
  logAppend: true
  path: /home/jk/log/mongodb/mongod.log

net:
  port: 27017
  bindIp: 139.217.20.2
#守护进程运行
processManagement:
  fork: true
```

### 启动

#####先关闭安装时启动的后台进程，然后使用配置文件启动新的进程

```bash
mongo
> use admin
> db.shutdownServer()

sudo mongod --config /etc/mongod.conf
```

#####不正常关闭mongodb重启失败时修复办法
```bash
#1、删除/var/lib/mongod.lock文件
#2、修改配置文件中
journal:
  enable: false
#3、以修复方式重启
sudo mongod --config /etc/mongod.conf --repair
#4、修改配置文件中
journal:
  enable: true
#5、正常重启
sudo mongod --config /etc/mongod.conf
```

#####常用命令
```bash
ps -ef | grep mongo* #查看mongodb进程号  
kill -2 pid  #杀死进程
ssh jk@picc-ascvd.chinanorth.cloudapp.chinacloudapi.cn #登录服务器
mongo admin #进入mongodb shell环境
db.auth("root", "16099!@#") #登录
use picc-ascvd #切换到相应数据库
db.createUser({user: 'jkom', pwd: '******', roles:['readWrite', db: 'picc-ascvd']}) #为指定数据库添加可读写权限的用户
use picc-ascvd-dev
db.createUser({user: 'jk', pwd: '******', roles:['readWrite', db: 'picc-ascvd-dev']}) #为指定数据库添加可读写权限的用户
show users #显示当前数据库有哪些用户
```

## 安装 RabbitMQ

```bash
# 添加官方源列表
echo 'deb http://www.rabbitmq.com/debian/ testing main' |
        sudo tee /etc/apt/sources.list.d/rabbitmq.list

# 添加 key
wget -O- https://www.rabbitmq.com/rabbitmq-release-signing-key.asc |
        sudo apt-key add -

sudo apt-get update
sudo apt-get install rabbitmq-server
sudo rabbitmq-plugins enable rabbitmq_management

# 添加用户 jk/123456 并设为 admin
sudo rabbitmqctl add_user jk 123456
sudo rabbitmqctl set_user_tags jk administrator

# 设置系统 file descriptor 上限:

# 向 /etc/security/limits.conf 中添加:
*  soft  nofile 4096
*  hard  nofile 65536

# 向 /etc/pam.d/common-session 中添加:
session required pam_limits.so

# 修改 RabbitMQ File Soft Limit
# /etc/default/rabbitmq-server

ulimit -S -n 8192

sudo reboot
```

### 设置新建账户的访问权限

1. 登录 <public_ip>:15672
2. 在 Admin Tab 页中设置当前用户的 virtual host permission 为 '/'


## 安装 Nginx

```bash
sudo apt-get install -y nginx
```

虚拟主机配置

[参考链接](https://www.digitalocean.com/community/tutorials/how-to-set-up-nginx-server-blocks-virtual-hosts-on-ubuntu-14-04-lts)

```
$ sudo vim /etc/nginx/sites-available/default

server {
    listen 80 default_server;
    listen [::]:80 default_server ipv6only=on;

    server_name picc-ascvd.chinanorth.cloudapp.chinacloudapi.cn;

    # access_log /home/jk/log/www/health-webapp.log;

    root /home/jk/www/health-webapp/dist;

    location ~* \.(css|js)$ {
        expires max;
    }

    location ~* \.html$ {
        expires 0;
    }

    location ~* \.(eot|svg|ttf|woff|woff2) {
        add_header Access-Control-Allow-Origin *;
    }
}
```

创建软连接用以重启服务时激活站点

```
$ sudo ln -s /etc/nginx/sites-available/default /etc/nginx/sites-enabled
```

修改 `/etc/nginx/nginx.conf` 中的以下配置项：

```
server_names_hash_bucket_size 128;
# include /etc/nginx/conf.d/*.conf;
include /etc/nginx/sites-enabled/*;
```

重启服务

```
$ sudo service nginx restart
```