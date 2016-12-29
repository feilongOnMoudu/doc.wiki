```
1. 用Xcode打包release版本
2. 搭建本地Web服务器
3. 开启HTTPS
4. 编写好对应的.plist文件
5. 上传ipa、.plist、ca证书到Web服务器，配置好index.html
6. 在手机上用Safari打开链接，完成下载
```

#### 参考链接：

+ 简书->[查看](http://www.jianshu.com/p/35ca63ec0d8e)
+ cocoaChina_>[查看](http://www.cocoachina.com/ios/20160531/16529.html)


## OpenSSL自制证书
+ 生成服务器的私钥
```
mkdir /private/etc/apache2/ssl 
```
```
cd /private/etc/apache2/ssl
```
```
sudo openssl genrsa -out server.key 1024
```
+ 生成签署申请（Common Name必须为服务器的ip或域名）
```
sudo openssl req -new -key server.key -out server.csr
```
+ 生成CA私钥
```
sudo openssl genrsa  -out ca.key 1024
```
+ 用CA的私钥产生CA的自签署证书
```
sudo openssl req  -new -x509 -days 365 -key ca.key -out ca.crt
```
+ 创建demoCA   demoCA里面创建文件index.txt和serial，serial内容为01，index.txt为空，以及文件夹newcerts
```
sudo openssl ca -in server.csr -out server.crt -cert ca.crt -keyfile ca.key
```
这样我们就生成了server.crt，server.key，ca.crt文件。将 server.crt，server.key配置到服务器上，我们存放的位置是"/private/etc/apache2/ssl/server.crt","/private/etc/apache2/ssl/server.key", ca.crt放到文件根目录中。

### 配置Apache的SSL服务
仍然是编辑/private/etc/apache2/httpd.conf这个文件，去掉下面三行前面的 '#'

```
LoadModule ssl_module libexec/apache2/mod_ssl.so
```
```
Include /private/etc/apache2/extra/httpd-ssl.conf
```
```
Include/private/etc/apache2/extra/httpd-vhosts.conf
```

编辑/private/etc/apache2/extra/httpd-ssl.conf这个文件，去掉下面两行前面的 '#'

```
SSLCertificateFile "/private/etc/apache2/ssl/server.crt"
```
```
SSLCertificateKeyFile "/private/etc/apache2/ssl/server.key"
```

编辑/private/etc/apache2/extra/httpd-vhosts.conf这个文件，在'NameVirtualHost*:80'后面添加：

```
NameVirtualHost *:443
```
```
<VirtualHost *:443> 
    SSLEngine on 
    SSLCipherSuite ALL:!ADH:!EXPORT56:RC4+RSA:+HIGH:+MEDIUM:+LOW:+SSLv2:+EXP:+eNULL
    SSLCertificateFile /private/etc/apache2/ssl/server.crt
    SSLCertificateKeyFile /private/etc/apache2/ssl/server.key
    ServerName 192.168.10.193 
    DocumentRoot "/自己定义的路径/"
</VirtualHost>
```

检查配置，如果有问题按照提示开启相应服务即可。

```
sudo apachectl configtest
```

没问题后，重启服务

```
sudo apachectl restart
```
这样就可以用https访问我们的本地服务器了。

----
### 编写plist文件

```
plist文件内容如下：
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>items</key>
    <array>
        <dict>
            <key>assets</key>
            <array>
                <dict>
                    <key>kind</key>
                    <string>software-package</string>
                    <key>url</key>
                    <string>http://192.168.10.193/test.ipa</string>
                </dict>
            </array>
            <key>metadata</key>
            <dict>
                <key>bundle-identifier</key>
                <string>必须和打包的bundleidentifier一样</string>
                <key>bundle-version</key>
                <string>版本号</string>
                <key>kind</key>
                <string>software</string>
                <key>releaseNotes</key>
                <string>v1(可以随意填)</string>
                <key>title</key>
                <string>App名称</string>
            </dict>
        </dict>
    </array>
</dict>
</plist>
```
---
添加配置信息
---
我们把刚刚建好的plist文件(这里取名为installIPA.plist)、ipa包、ca证书放到Web服务器的文件目录下，然后修改index.html中的内容。
(index.html内容)：

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html xmlns="http://www.w3.org/1999/xhtml">
<head>
<meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
<title>应用名字</title>
</head>
<body>
<h1 style="font-size:40pt">iOS应用OTA安装<h1/>
<h1 style="font-size:40pt">
<a title="iPhone" href="itms-services://?action=download-manifest&url=https://192.168.10.193/installIPA.plist">Iphone Download</a>
<h1/>
<a title="iPhone" href="http://192.168.10.193/ca.crt">ssl 证书安装</a>
<h1/>
</body>
</html>
```
