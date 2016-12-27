# 使用Xposed框架抓取HTTPS请求

## 1、下载和安装
**JustTrustMe模块:**
https://github.com/Fuzion24/JustTrustMe
**xposed框架:**
http://dl-xda.xposed.info/modules/de.robv.android.xposed.installer_v33_36570c.apk
**天天模拟器:**
http://www.ttmnq.com/
安装后：
![](media/14828233159743/14828265598064.jpg)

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
重启模拟器后，勾选上“JustTrustMe”模块,再次重启模拟器

![](media/14828233159743/14828266944000.jpg)

## 5、抓取HTTPS流量

  1、设置－>WLAN->鼠标长按弹出窗口：
  ![](media/14828233159743/14828296130974.jpg)
2、修改网络，显示高级选项，手动设置代理：
![](media/14828233159743/14828297371970.jpg)
3、开启Burpsuite监听：
  使用京东APP测试 抓取HTTPS流量，POST登录是加密了的
![](media/14828233159743/14828301972056.jpg)

找回密码时，发的验证码校验请求：
![](media/14828233159743/14828268088961.jpg)






