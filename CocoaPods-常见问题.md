CocoaPods 错误

1、 target overrides the `OTHER_LDFLAGS`
[!] The `Paopao [Debug]` target overrides the `PODS_ROOT` build setting defined in `Pods/Target Support Files/Pods/Pods.debug.xcconfig'. This can lead to problems with the CocoaPods installation
    - Use the `$(inherited)` flag, or
    - Remove the build settings from the target.

[!] The `Paopao [Release]` target overrides the `PODS_ROOT` build setting defined in `Pods/Target Support Files/Pods/Pods.release.xcconfig'. This can lead to problems with the CocoaPods installation
    - Use the `$(inherited)` flag, or
    - Remove the build settings from the target.

第一种方法：若使用 CocoaPods 中的设置，分别在我的项目中定义`PODS_ROOT` 和 `Other Linker Flags`的地方，把他们的值用`$(inherited)`替换掉，进入终端，执行 pod update
第二种方法：点击项目文件 project.xcodeproj，右键`显示包内容`，用文本编辑器打开`project.pbxproj`，删除`OTHER_LDFLAGS`的地方，保存，回到 Xcode，编译通过。

2、[!] CocoaPods did not set the base configuration of your project because your project already has a custom config set. In order for CocoaPods integration to work at all, please either set the base configurations of the target `hsbank` to `../Pods/Target Support Files/Pods-hsbank/Pods-hsbank.debug.xcconfig` or include the `../Pods/Target Support Files/Pods-hsbank/Pods-hsbank.debug.xcconfig` in your build configuration.

[!] CocoaPods did not set the base configuration of your project because your project already has a custom config set. In order for CocoaPods integration to work at all, please either set the base configurations of the target `hsbank` to `../Pods/Target Support Files/Pods-hsbank/Pods-hsbank.release.xcconfig` or include the `../Pods/Target Support Files/Pods-hsbank/Pods-hsbank.release.xcconfig` in your build configuration.

在Xcode中打开工程，pod文件夹下变红的删除掉 pod install

3、工程联编需注意的问题
library not found for -lpods 
导入的.a文件由之前的libPods.a 变为libPods-(projectName).a 需要将Frameworks中遗留的.a文件删除

