
在FOSDEM2014上首次展示了Android上的Wine。 从我们的下载站点下载apk并在Internet上搜索“ install apk android”，以获取有关如何在Android版本上侧面加载apk的说明。

Android上的Wine

在FOSDEM2014上首次展示了Android上的Wine。

# 正在安装

从我们的下载站点下载apk并在Internet上搜索“ install apk android”，以获取有关如何在Android版本上侧面加载apk的说明。

# 建造

如果您想自己构建它，原始步骤是：

    下载当前的Android NDK和SDK
    使用NDK中的build / tools / make_standalone_toolchain.py创建工具链
    将工具链添加到您的PATH中，并正确设置ANDROID_HOME和NDK_SYSROOT
    使用工具链为Android交叉编译libpng和freetype
    使用--host =和--with-wine-tools =的正确参数运行Wines配置，以及有关如何查找之前构建的libpng和freetype的信息
    成功执行“ make”后，可以在dlls / wineandroid.drv /中找到apk

# 键盘问题

目前，键盘本身不会像您期望的那样弹出。解决方法是从F-Droid或Play商店安装应用程序“黑客的键盘”。然后打开其设置，并选中“使用永久通知”。现在，在运行Wine时，您可以向下滑动通知区域以在需要时启用键盘。

# 调试

在Internet上搜索如何获取Android设备的adb shell访问权限。然后，在该Shell中，您可以运行“以org.winehq.wine身份运行”进入正确的文件夹，并成为App文件期望的用户。在files /下，您可以通过将调试通道（例如ddraw）写入名为winedebug的文件中来设置调试通道：“ echo ddraw> files / winedebug”。

https://wiki.winehq.org/Android

# FOSDEM2014

## 日期

2014年2月1-2日

我们又在周日的FOSDEM 2014（比利时布鲁塞尔）上有了一个开发室。 对于非本地人，建议在周五/周六抵达，并计划在周日晚上或周一离开。

当然，您也可以在布鲁塞尔计划一些额外的时间。 通常在某些地方也有非正式聚会，人们在星期五和星期天晚上也可以吃饭和聊天。

## 位置

FOSDEM位于比利时布鲁塞尔1050索尔布斯大学ULB校区

## 邮件列表

请订阅wineconf邮件列表。 这是随时了解会议最新消息的最佳方法。 这也是讨论议程，旅行计划等的最佳场所。

https://wiki.winehq.org/FOSDEM2014