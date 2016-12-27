# 使用Xposed框架抓取HTTPS请求

## 1、下载和安装xposed + JustTrustMe＋天天模拟器Mac版
地址：
https://github.com/Fuzion24/JustTrustMe
http://dl-xda.xposed.info/modules/de.robv.android.xposed.installer_v33_36570c.apk
http://www.ttmnq.com/
安装后：
![](media/14828233159743/14828265598064.jpg)


## 2、开启模拟器或者安卓调试
```
adb install JustTrustMe.apk
adb install de.robv.android.xposed.installer_v33_36570c.apk
```
## 3、打开Xposed 激活模块
![](media/14828233159743/14828234930622.jpg)

打开APP，点开“模块”Modules
![](media/14828233159743/14828265928512.jpg)

点击红色区域，激活Xposed框架
![](media/14828233159743/14828266090259.jpg)
安装框架：
![](media/14828233159743/14828266285536.jpg)
## 4、重启模拟器
![](media/14828233159743/14828266429764.jpg)

激活后会提示重启模拟器，
重启模拟器后，勾选上“JustTrustMe”模块

![](media/14828233159743/14828266944000.jpg)
## 5、抓取HTTPS流量
  退出xposed，设置代理，配置使用burp抓包，
之后能够看到的HTTPS请求解密后的数据包。
![](media/14828233159743/14828268088961.jpg)







