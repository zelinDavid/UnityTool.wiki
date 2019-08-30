 
# 软件安装
  首先安装对应版本的 SDK：
  
  [java](https://java.com/zh_CN/download/mac_download.jsp) 

  [jdk](https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
  >选择Java SE Development Kit 8u221 maos版本，**使用11版本会造成java不能编译**具体不在赘述。
 
  [安装androidStudio](https://developer.android.com/studio)，as管理安卓相关的sdk更方便。
  
# jenkins相关配置
[安装jenkins](https://jenkins.io/zh/download/),选择对应的mac版本
  
## 修改用于 Jenkins 服务启动的用户和组
**注意：此操作非常重要，如果没有修改成功，jenkins将无法正常调用unityEditor**,我第一次配置的时候在这里踩了很久的坑！

由于 Unity Editor 的限制，如果要在 Jenkins 中调用 Unity Editor 提供的命令行执行 BuildPlayer 方法来完成构建任务的话，必须要通过用户名和密码登入 macOS 系统后再执行构建任务才能正常调用 Unity Editor 的命令行，否则整个构建任务会一直 Hang 住。

>这个是在经历了各种各样的坑之后才总结出来的，例如我曾经经历过 Mac 电脑自动更新后重启，未主动输入用户密码登录系统，通过浏览器可以其他电脑上访问 Jenkins Dashboard 并且能查看到所有构建任务的状态，可是所有的构建任务永远都不会完成。这个就是因为 Jenkins 默认在系统启动之后就自动启动了，感谢 LaunchDaemons，所以可以访问 Jenkins Dashboard 页面。但是由于未成功登录账号，Unity Editor 无法正常执行其提供的命令行，最终所有的构建任务全 Hang 住了，通过 GUI 登入用户账号之后恢复正常（通过 Remote Desktop 输入用户的密码登入也行，但是必须登入用户账号）。 </br>

>这个问题我的理解是这样的，由于 Unity Editor 是在当前登入的用户（build:wheel）下安装的，所以通过 Jenkins 调用 Unity Editor 的命令行也需要使用当前登入的用户来调用，才有权限能执行 Untiy Editor 的命令行。然而通过 pkg 文件的方式安装的 Jenkins 会自动创建一个名为 jenkins 的用户，所在组也是 jenkins。在 jenkins 用户空间中执行的 Jenkins 服务再调用 Unity Editor 的命令行肯定也是在 jenkins:jenkins 用户空间下执行的，而 jenkins 用户组应该是没有权限调用 Unity Editor 的命令行，所以出现了上面提到的整个构建任务 Hang 住的情况。

## 具体修改方法：
打开shell：
1. 执行 sudo launchctl unload /Library/LaunchDaemons/org.jenkins-ci.plist 命令（将安装完之后默认自动启动的 Jenkins 服务关掉）
2. 找到 /Library/LaunchDaemons/org.jenkins-ci.plist 文件并 打开。
3. 找到 <key>GroupName</key> 将其下方一行中的 <string>daemon</string> 修改为 <string>wheel</string>。
4. 找到 <key>UserName</key> 将其下方一行中的 <string>jenkins</string> 修改为 <string>build</string>，然后保存该文件。
    > 将UserName改为计算机登录用户名，本机登录用户名为build，所以改为build
5. 执行以下命令：

  sudo chown -R build:wheel /Users/Shared/Jenkins 

  sudo chown -R build:wheel /var/log/jenkins

7. sudo chmod 600 /Library/LaunchDaemons/org.jenkins-ci.plist
6. launchctl load /Library/LaunchDaemons/org.jenkins-ci.plist
7. 刷新 localhost.8080.com, 查看结果

 >扩展阅读， 选读
```
由于我们没有修改 /Library/LaunchDaemons/org.jenkins-ci.plist 文件中 JENKINS_HOME 的配置，也没有修改 /Library/Preferences/org.jenkins-ci.plist 文件中 JENKINS_HOME 的默认配置，所以目前 Jenkins 还是会使用 /Users/Shared/Jenkins/Home 作为其主目录，使用 /Users/Shared/Jenkins/tmp 作为其临时目录，Jenkins 的日志将会输出到 /var/log/jenkins/jenkins.log 文件。

这些目录和文件在 Jenkins 安装成功之后就都创建出来了，并且都是使用 jenkins:jenkins 用户创建的，但是由于上面我们提到的问题，我们现在需要使用 build:wheel 这个用户来启动 Jenkins，也就意味着我们需要把 Jenkins 可能用到的所有目录和文件的所有者修改为 build:wheel 用户，这样 Jenkins 启动的时候才不会出现问题。所以我们需要依次执行以下命令：
sudo chown -R build:wheel /Users/Shared/Jenkins </br>
sudo chown -R build:wheel /var/log/jenkins
将相关的目录和文件的归属修改为 build:wheel 用户，然后再执行一下 sudo launchctl load /Library/LaunchDaemons/org.jenkins-ci.plist 命令，启动 Jenkins 服务，然后在浏览器中输入一下 http://192.168.200.99:8080 测试一下。
```
## 获取 initialPassword
正常安装jenkins后，用户是没有权限读取secrets内容的，可通过以下指令快速读取initialAdminPassword文件内容。获取到初始密码后，将其粘贴到jenkins网页即可完成初始工作。
```
sudo cat /Users/Shared/Jenkins/Home/secrets/initialAdminPassword
```
## 配置android SDK 路径
  如图设置android SDK:
  ```
  name:  ANDROID_HOME
  value: /Users/build/Library/Android/sdk
  ```
![androidPath](https://github.com/PuffinGames/cicd/blob/master/mac%20%E5%AE%89%E8%A3%85jenkins/res/androidPath.png?raw=true)
 ![androidPath2](https://github.com/PuffinGames/cicd/blob/master/mac%20%E5%AE%89%E8%A3%85jenkins/res/androidPath2.png?raw=true)
 

  >如果不配置在打安卓包的时候会显示找不到android SDK.
 
 ## build中创建指令
 创建shell调用unityEditor等相关指令，如图：

 
![](https://github.com/PuffinGames/cicd/blob/master/mac%20%E5%AE%89%E8%A3%85jenkins/res/build.png?raw=true)
## unityEditor配置相关SDK。
打开unityEditor，在顶部菜单栏依次选中：
unity -> preference -> external Tools. 滑到最低端一次填入SDK，JDK，NDK路径。
默认路径为：
```
 android SDK: /Users/build/Library/Android/sdk
 JDK: /Applications/Android Studio.app/Contents/jre/jdk/Contents/Home
 NDK: NDK应通过unity external Tools 下载对应可用版本，androidStudio下的版本和unity可能不兼容，下载NDK解压后放在不容易被修改的位置。我放在 /Users/build/Library/Android/android-ndk-r13b 下。
```
 ![](https://github.com/PuffinGames/cicd/blob/master/mac%20%E5%AE%89%E8%A3%85jenkins/res/sdk.png?raw=true)

 ## jenkins常规配置及创建新的Item
参考[这篇文章](https://www.cnblogs.com/justdo-it/articles/8474309.html),已经写得很详细了。

至此，jenkins环境就配置完成了。接下来就可以编写具体的shell指令和build命令，进行打包工作了。

## 补充：
在build后如果失败，可以通过查看build日志查看报错原因：
 ![](https://github.com/PuffinGames/cicd/blob/master/mac%20%E5%AE%89%E8%A3%85jenkins/res/log.png?raw=true)







