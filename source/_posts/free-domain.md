---
title: 2026年能获得的免费域名，快来白嫖！
abbrlink: 47852
date: 2026-01-16 21:58:17
tags: [科技]
categories : [科技]
---

## 前言

我发现上次更新都不知道啥时候了，(*^_^*)

好了引出正题。

## 准备
只需要4个即可：
1. 一个邮箱账号
2. 一个cloudflare账号
3. 一个GitHub账号
4. 一台电脑


## 开始

### digitalplat系列域名

首先访问这个网站：

[https://dash.domain.digitalplat.org/auth/register](https://dash.domain.digitalplat.org/auth/register)

然后访问另一个网站：[https://www.meiguodizhi.com/](https://www.meiguodizhi.com/)

随机生成一个，例如说我的是这样：

![meiguodizhi](free-domain/07-post-01.png)

然后复制，填入digitalplat的注册网站，如下图：

![register](free-domain/07-post-02.png)

注意，当填写full-address时，需要从小到大以英文逗号隔开，其中的email建议填你自己的常用邮箱

点击register，如图：

![success](free-domain/07-post-03.png)


应该会有邮件发到你的邮箱中（outlook可以接收）
![result](free-domain/07-post-04.png)

复制链接，在浏览器中打开，提示验证成功

![success1](free-domain/07-post-05.png)

打开以下网址：[https://dash.domain.digitalplat.org/auth/login?next=%2F](https://dash.domain.digitalplat.org/auth/login?next=%2F)

填写刚刚注册使用的邮箱，密码以登录

![login](free-domain/07-post-06.png)
![login1](free-domain/07-post-07.png)

跳转到以下界面

![](free-domain/07-post-08.png)

使用GitHub进行验证，填写GitHub账号

![GitHub验证](free-domain/07-post-09.png)

点击Authorize EdwardLab

![同意验证](free-domain/07-post-10.png)

接下来验证应该会成功，可是我出了一点事，没有拍下照片。  
总之只要在[这个链接里](https://dash.domain.digitalplat.org/panel/main?page=%2Fpanel%2Foverview)是这样子，就说明成功了：
![](free-domain/07-post-11.png)

{% folding blue, 如果想要多一个域名的话 %}

可以打开这个项目：[https://github.com/DigitalPlatDev/FreeDomain](https://github.com/DigitalPlatDev/FreeDomain)  
然后点一个star:

![](free-domain/07-post-12.png)

进入到一些链接进行验证：
[https://dash.domain.digitalplat.org/auth/kyc/github](https://dash.domain.digitalplat.org/auth/kyc/github)

于是：

![](free-domain/07-post-13.png)

成功啦( •̀ ω •́ )
{% endfolding %}

进入以下网址：
[https://dash.domain.digitalplat.org/panel/main?page=%2Fpanel%2Fregister](https://dash.domain.digitalplat.org/panel/main?page=%2Fpanel%2Fregisters)

搜索你想要的域名，比如我想要fascore132.dpdns.org（.qzz.io和.dpdns.org是免费的，其他的需要花马内）：

![](free-domain/07-post-14.png)

点击Check Availability,显示有域名可以注册

![](free-domain/07-post-15.png)

__界面先别关__，开一个新的界面，此时需要登录[cloudflare](https://dash.cloudflare.com/)

登录过程不演示了，最后显示以下界面:

![](free-domain/07-post-16.png)

点击加入域，输入域名：

![](free-domain/07-post-17.png)

点击继续，选择免费计划：

![](free-domain/07-post-18.png)

点击继续前往激活，复制cloudflare分配的NS地址：

![](free-domain/07-post-19.png)

填入Nameserver configuration

![](free-domain/07-post-20.png)

直接`Register!`

然后你就获得了一个免费的域名了！

### GNAME eu.cc域名（目前可用）

打开以下网址:[https://www.gname.vip/zhcn/tld-eu-cc.html](https://www.gname.vip/zhcn/tld-eu-cc.html)

![](free-domain/07-post-21.png)

注册一个账户先(过程省略，没什么好讲的)，点击`立即注册`:

![](free-domain/07-post-22.png)

![](free-domain/07-post-23.png)

确认是：`还需支付 $0.00`，点击确认结算

![](free-domain/07-post-24.png)

可以随便填写（真实或虚假都行）,点击提交充值,然后点击`立即支付`，于是就成功啦！！

![](free-domain/07-post-25.png)

可以托管在cloudflare上，由此修改DNS：
![](free-domain/07-post-26.png)
点击修改DNS，然后改成cloudflare给你的DNS地址，这里不再演示  
静等个几分钟，然后：

![](free-domain/07-post-27.png)

成功啦！！！