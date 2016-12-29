## Coacopods常用命令

```
pod install --verbose --no-repo-update
pod update --verbose --no-repo-update
```

## 工程搭建步骤

```
1. 从git库中check out工程
2. 在工程当前目录下，执行命令：pod install --verbose --no-repo-update
```

## Util引用设置步骤
+ 参考链接->[点击查看](http://my.oschina.net/w11h22j33/blog/204337)
+ 引用方法->[点击查看](http://code.hsbank360.com/git/root/helper/wiki/static_framework_setting)

```
1. 将Util工程拖至项目根目录下
2. 选中Xcode->file->add file to "project" 
3. 编译Util工程，生成libUtil.a文件(此时生成的.a文件，根据编译器和编译环境的不同生成适用于不同环境下静态库)
4. 选中当前项目，在targets->Build Phases->Link Binary With Libraries将libUtil.a文件添加进去
5. 当前项目中设置头文件搜索路径User Header Search Paths为$(BUILT_PRODUCTS_DIR)，勾选递归搜索选项recursive
6. 选中静态工程，在targets->Build Phases->添加一个设置项“Copy Files”,
然后选择“Destination”为“Products Directory”。Subpath设置成“include”，将设置为public的.h文件添加进去，编译即可
```
## 说明文档

+ 信鸽推送文档->[点击查看](http://code.hsbank360.com/git/root/hsbank_ios/wiki/XG_Push_API) 
    + 信鸽接入文档->[点击查看](http://developer.qq.com/wiki/xg/iOS%E6%8E%A5%E5%85%A5/iOS%20SDK%E5%AE%8C%E6%95%B4%E6%8E%A5%E5%85%A5/iOS%20SDK%E5%AE%8C%E6%95%B4%E6%8E%A5%E5%85%A5.html)
+ 友盟分享文档->[点击查看](http://dev.umeng.com/social/ios/detail-share)