### 定义

```
私有pod: 个人理解,通过公司的服务器作为代码仓库保存的pod,除被分配了相应权限的人(一般为公司内部员工)
外的其它人无法访问该pod. 在组件化开发中,以私有的pod作为组件.

公共pod:公开的pod,例如常用的github中的支持pod的库,能够被任何人访问.
```

#### 一、创建自己的github仓库
所有的Pods依赖库也都依赖github，因此第一步我们需要创建一个属于自己的github仓库。仓库创建界面如下图：
![(1)](http://image70.360doc.com/DownloadImg/2014/03/0910/39743537_1.jpg)
上图中标了序号的共6处，对应的说明如下：

1、Repository name 仓库名称，这里写成WZMarqueeView，必填的；

2、Description  仓库的描述信息，可选的；

3、仓库的公开性  这里只能选Public，一个是因为Private是要money的，再一个Private别人看不到还共享个毛；

4、是否创建一个默认的README文件 一个完整地仓库，都需要README说明文档，建议选上。当然不嫌麻烦的话你也可以后面再手动创建一个；

5、是否添加.gitignore文件  .gitignore文件里面记录了若干中文件类型，凡是该文件包含的文件类型，git都不会将其纳入到版本管理中。是否选择看个人需要；

6、license类型 开源协议 正规的仓库都应该有一个license文件，Pods依赖库对这个文件的要求更严，是必须要有的。因此最好在这里让github创建一个，也可以自己后续再创建。我使用的license类型是MIT

上面的各项都填写完毕后，点击Create repository按钮即可，创建成功地界面如图：

![(2)](http://image70.360doc.com/DownloadImg/2014/03/0910/39743537_2.jpg)

#### 二、clone仓库到本地
git clone https://****.git

##**添加Pods依赖库所需文件**
依赖库所需的文件格式为{project}.podspec格式,每个Pods依赖库必须有这个描述文件

##### 添加{project}.podspec文件
```
pod spec create [projectName]
```

```
Pod::Spec.new do |s|

  s.name         = "projectName"
  s.version      = "0.0.1"
  s.summary      = "循环滚动播放图片"

  s.description  = <<-DESC
       循环滚动播放图片,自动播放,手动播放
                   DESC

  s.homepage     = "https://projectName"
  s.license      = "MIT"
  s.author       = { "chrislian" => "chris0592@163.com" }
  s.platform     = :ios,'6.0'

  s.source       = { :git => "https://projectName.git", :tag => "#{s.version}" }
  s.source_files = "Classes/*"
  s.framework    = "UIKit"
  s.requires_arc = true
end

s.source_files指向循环滚动的核心代码放在项目的Classes/*
```

##### 提交代码到github
```
git add .
git commit -a -m "version 0.0.1"
git push origin master
```
##### pod验证 
```
pod lib lint   (pod lib lint --no--clean)

```
##### 提交代码到github
```
git add .
git commit -a -m "version 0.0.1"
git push origin master
```

###### 打上标签
```
git tag 【库的版本】
git push --tags
```
##### **上传{project}.podspec到CocoaPods官方仓库中**
要想一个CLRollingCycleView真正可以用,就得把生成的CLRollingCycleView.podspec文件提交到Cocoapods官方的Specs仓库中,才能被search到并使用

```
按照git的规则,要想向别人的仓库中添加文件,fork一份,添加修改,然后push给作者,等待审核,然而这条路已经被堵死了
```

###### Trunk的Register
如果第一次使用的话那么就需要注册了,需要cocoapods 0.33版本以上才支持

```
pod trunk register *youremail*@gmail.com '*yourname*' --description='iMac' --verbose
以上命令是注册所需的,替换你的邮箱,用户名,以及描述内容, --verbose可以输入详细的debug

注册成功以后,可以使用
pod trunk me
```

###### 提交{project}.podspec
在{project}.podspec文件的路径下执行

```
pod trunk push CLRollingCycleView.podspec
```
这条命令做了如下三件事:

+ 验证本地的podspec文件,也可以使用 pod lib lint验证
+ 上传podspec文件到trunk服务
+ 将{project}.podspec文件转为{poject}.podspec.json文件

###### 协同工作
```
当需要其他人来共同维护你的代码,需要提供权限,
pod trunk add-owner projectName [emali]
```

+ CocoaPods之详情--制作篇->[查看](http://www.360doc.com/content/14/0309/10/11029609_358969425.shtml)
+ Publish Your Pods on CocoaPods with Trunk->[查看](http://yulingtianxia.com/blog/2014/05/26/publish-your-pods-on-cocoapods-with-trunk/)