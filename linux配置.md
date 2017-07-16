# 一.系统
## (一).centos6.8 64 
http://mirrors.aliyun.com/centos/6.8/isos/x86 64/CenOS-6.8-x86 64-bin-DVD1.iso
## (二).阿里源配置
`wget -O /etc/yum.repos.d/CentOS-Base.repo http://mirrors.aliyun.com/repo/Centos-6.repo`
`yum makecache`
# 二.软件
## (一).安装jdk
1.查看随系统默认安装的jdk 
`rpm -qa|grep jdk`

2.卸载(为上一个命令查到的结果)
`sudo yum remove XXX `

3.赋予权限(先修改权限，因为不知具体下载的时用的账号和使用账号，所以先用777把用户，用户组和其他这三个组都赋予读写执行的权限)
`sudo chmod 777 jdk-7u80-linux-x64.rpm`

4.jdk安装 (默认安装路径 /usr/java)
`sudo rpm -ivh jdk-7u80-linux-x64.rpm`

5.jdk配置环境变量

(1) `sudo vim /etc/profile`

(2) 在最下方增加 (JAVA_HOME为安装jdk的路径)
```
export JAVA_HOME=/usr/java/jdk1.7.0_80
export CLASSPATH=.:$JAVA_HOME/jre/lib/rt.jar:$JAVA_HOME/lib/dt.jar:$JAVA_HOME/lib/tools.jar
```
(3) 在export PATH中添加 $JAVA_HOME/bin

(4) 使配置生效 `source /etc/profile`

(5) 执行 `java -version` 看是否安装成功

## (二)mysql
### 1.安装

(1).安装(是否使用sudo根据具体环境)
`yum -y install mysql-server`

(2).检查是否已经安装mysql-server
`rpm -qa | grep mysql-server`

(3).默认配置文件在
`/etc/my.cnf`

### 2.字符集配置
(1) `vim /etc/my.cnf`

(2) 添加配置，在[mysqld]节点下添加：

```
default-character-set=utf8
character-set-server=utf8
```

### 3.关于中文乱码的问题
* 在5.1版本时，为了解决中文乱码问题，my.ini内[mysql]和[mysqld]中都写 `default-character-set=utf8`

* 在5.5版本,[mysql]内可以这么写，[mysqld]内不能再这么写类，而是写 `character-set-server=utf8`

### 4.自启动配置
* 执行 `chkconfig mysqld on`

* 执行 `chkconfig --list mysqld` 查看（如果2-5位为on则为启动）

## (三)防火墙配置
* `sudo vim /etc/sysconfig/iptables`

* `-A INPUT -p tcp -m state --state NEW -m tcp --dport 3306 -j ACCEPT`

* `sudo service iptables restart` 执行命令重启防火墙

## (四)Nginx配置
### 1.安装
(1)`sudo yum install gcc-c++`

(2)`sudo yum install pcre pcre-devel`

(3)`sudo yum install zlib zlib-devel`

(4)`sudo yum install openssl openssl-devel` 

(5) 查看是否安装 `find -name nginx`

(6) 下载

(7) 解压 `tar -zxvf`

(8) 进入 nginx 目录，执行 `sudo ./configure`

(9)	`sudo make`

(10)`sudo make install`

(11) 查看安装目录 `whereis nginx`

(12)进入目录 执行启动 `sudo sbin/nginx`

(13)查看进程 `ps aux | grep nginx`

(14)平滑重启 `kill -HUP [Nginx主进程号）]`

### 2.增加防火墙权限
(1) sudo vim /etc/sysconfig/iptables

(2) 开放80端口

### 3.配置
(1) 进入nginx目录 `cd conf` 创建vhost`sudo mkdir vhost`

(2) `sudo vim nginx.conf` 在HTTPS server上加入`include vhost/*.conf`

(3) 端口转发配置
```
server{
	listen:80; //监听80端口
	autoindex on; //是否创建首页索引目录
	server_name learning.happymall.com; //二级域名
	access_log /usr/local/nginx/logs/access.log combined;
	index index.html index.htm index.jsp index.php;
	#error_page 404 /404.html;
    if ( $query_string ~* ".*[\;'\&lt;\&gt;].*" ){
        return 404;
    }
    location / {
		proxy_pass http://127.0.0.1:80/learning/; //转移到指定端口的指定目录
		add_header Access-Control-Allow-Origin *;
	}
}
```

(4) 指向目录

```
server {
    listen 80;
    autoindex off;
    server_name image.imooc.com;
    access_log /usr/local/nginx/logs/access.log combined;
    index index.html index.htm index.jsp index.php;
    #error_page 404 /404.html;
    if ( $query_string ~* ".*[\;'\&lt;\&gt;].*" ){
        return 404;
    }

    location ~ /(mmall_fe|mmall_admin_fe)/dist/view/* {
        deny all;
    }
	//直接指向硬盘系统目录
    location / {
        root /ftpfile/;
        add_header Access-Control-Allow-Origin *;
    }
}
```
(5) 启动（重启）验证
* 启动:${nginx}/sbin/nginx
* 重启:${nginx}/sbin/nginx -s reload


