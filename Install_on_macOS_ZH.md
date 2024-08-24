# 如何在macOS上安装墨干
## 第一步：确定macOS的版本和架构
本文以 macOS 14.3 (Apple M1芯片）为例。
<img width="283" alt="image" src="https://github.com/user-attachments/assets/3d71011c-935b-4453-abc2-7f1a834f6408">

Apple M1芯片是苹果推出的新的芯片，属于arm64架构。老款的苹果电脑使用的是Intel的芯片，属于x64/x86架构。不同的架构上的软件是不兼容的，故而需要下载不同的dmg安装包。

## 第二步：下载安装包
https://mogan.app/zh/guide/Install.html

在墨干的安装页面，选择 macOS arm64 的安装包或者 macOS 的安装包。请先确定macOS的版本和架构！

## 第三步：通过dmg安装包安装墨干
在苹果笔记本上安装dmg格式的安装包，只需要双击dmg格式的安装包。

双击之后弹出如下界面，此时将此界面关闭即可：

<img width="500" alt="image" src="https://github.com/user-attachments/assets/9c01f645-35ea-441d-9d8c-0f35a8479d04">

打开macOS系统的文件浏览器访达，在左侧可以找到刚刚挂载的dmg映像（dmg格式相当于过去的光盘）：

<img width="435" alt="image" src="https://github.com/user-attachments/assets/0bc986b7-0ce1-45e6-bd41-27f618194309">

将墨干拖动到左侧的应用程序就完成了墨干的安装。

## 第四步：解决无法验证的开发者的问题
成为macOS系统的**验证的开发者**需要固定向苹果公司支付一笔费用，由于墨干是免费的自由软件，我们并没有支付这一笔费用。所以用户需要解决如下问题：

<img width="367" alt="image" src="https://github.com/user-attachments/assets/42d56879-403e-44f3-aebc-92ceabdd959c">

在`系统设置->隐私与安全性`找到如下提示，点击仍要打开，就可以初次打开墨干
<img width="702" alt="image" src="https://github.com/user-attachments/assets/d244e56d-79aa-496e-9163-e6e9359b10fc">

<img width="259" alt="image" src="https://github.com/user-attachments/assets/42854444-314e-4671-9e88-28e4ee0b941c">


再次打开墨干的时候，就不会出现安全性的提示了。

## 墨干的安全性
墨干的代码是开源的，构建是在Github Action中完成的，也就是说整个开发和安装包的制作都是公开透明的。这是墨干安全性的一重保障。

在下载墨干之后，用户可以使用shasum命令校验所下载的安装包是否和墨干官网提供的一致
```
~> shasum -a 256 ~/Downloads/MoganResearch-v1.2.9-arm.dmg
bc3794c246549d67a6ee0d07b6f4c95a3685c7b6647e842a82876f31d66dd2ca  /Users/da/Downloads/MoganResearch-v1.2.9-arm.dmg
```
在墨干的安装页面，已经提供了sha256sum的校验码：
https://mogan.app/zh/guide/Install.html







