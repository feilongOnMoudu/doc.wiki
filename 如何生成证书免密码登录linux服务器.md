# 安装程序

以root身份安装openssl 
yum install openssl

# 生成证书
以用户www为例生成证书

```
su - www
[www@hsbank ~]# ssh-keygen -t rsa
Generating public/private  rsa key pair.
Enter file in which to save the key  (/root/.ssh/id_rsa): (默认回车）
Enter passphrase (empty for no passphrase): 
（如果需要此用户使用证书登录的同时仍然需要密码保护，此处输入密码，否则直接回车）
Enter same passphrase again: (再次输入密码）

Your identification has been saved in  /home/www/.ssh/id_rsa.
Your public key has been saved in  /home/ssh/.ssh/id_rsa.pub.
The key fingerprint  is:
4d:dd:48:af:76:c2:ba:a8:bc:20:f3:28:1d:6a:28:53  
```

* 这样在www用户的根目录下就生成了一个.ssh 的隐藏目录， 目录下有两个文件： id_rsa(私钥文件） 和 id_rsa.pub（公钥文件）
* 进入目录： 
cd /home/www/.ssh
* 将id_rsa.pub 文件更名： 
* mv id_rsa.pub authorized_keys
* 私钥文件id_rsa可以直接下载使用， 或者用vim打开copy其中的内容

# 配置ssh登录限制

用root用户修改sshd文件配置

vim /etc/ssh/sshd_config

修改其中如下配置： 

```
PubkeyAuthentication  yes                   （是否允许使用证书登录，设置为yes）
AuthorizedKeysFile    .ssh/authorized_keys  （证书的存放位置）
```

保存后重新启动 sshd 服务

```
service sshd restart
```
