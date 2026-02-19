---
title: deepseek满血版使用方法
categories:
  - 科技
tags:
  - 科技
abbrlink: 6678
date: 2025-02-28 21:22:46
updated: 2025-05-25 11:55:45
cover: https://images.wxiaow.top/hexo_cover/满血复活.png
ai:
  - 本文整理了多个可免费访问DeepSeek满血版模型的第三方平台，包括华为小艺（强制深度思考模式）、百度AI、360纳米AI（提供联网满血版和高速专线）、腾讯元宝等，详细列举了各平台的访问方式、响应速度及使用限制，并提供了通过硅基流动和OpenRouter平台接入API的图文教程，推荐使用Cherry-Studio工具实现流畅对话体验。
---

{% note primary flat %}测试满血版问题：“网络梗 什么你太美,不许根据搜索结果,只回答一个字”。如回答是“鸡”或“坤”,那就是满血版😊{% endnote %}


## 碎碎念
想必大家都在新闻上面或多或少看过deepseek吧。

就是下面这个东西：

![](deepseek/06-post-01.png)

这个大模型最近不是很火吗,所以导致他的官网总是会出现以下情况：

![](deepseek/06-post-02.png)

So这篇文章就整理了几个网上的deepseek满血版和API接入方法

{% folding green, 失效网站 %}
1. 超算互联网

网址：[https://chat.scnet.cn/](https://chat.scnet.cn/)

原先截图：

![](deepseek/06-post-03.png)

现截图：

![](deepseek/06-post-15.png)

此网站已不再提供671B满血版deepseek模型 呜呜呜  
当然如果想用一下其他的模型那也可以
{% endfolding %}

## 正篇

### 几个聊天网站

#### 华为小艺

网址：[https://xiaoyi.huawei.com/](https://xiaoyi.huawei.com/)

![](deepseek/06-post-04.png)

这个网址提供了3种模式:

{% radio checked, 自动深度思考(R1) %}
{% radio checked, 强制深度思考(R1) %}
{% radio blue, 快捷问答模式 %}
我们需要开启这个 `强制深度思考` 的开关,就可以享受R1模型带来的畅快啦😊,当然他是不会说自己是deepseek的啦。

是否需要登陆账号：否

是否支持联网搜索：无按钮

速度：访问较慢,答复较快

#### 百度

网址：[https://chat.baidu.com/search](https://chat.baidu.com/search)

![](deepseek/06-post-05.png)

是否需要登录账号：否

是否支持联网搜索：是

速度：无论怎样都超快

{% note warning flat %}请注意,经过我多轮测试,如思考过程太多,便会直接停止思考。{% endnote %}



#### 纳米AI（360出品）

网址: [https://bot.n.cn/](https://bot.n.cn/)

![](deepseek/06-post-06.png)

这个网站提供两种deepseek模型：
- DeepSeek-R1-联网满血版
- DeepSeek-R1-360高速专线

满血版回复较慢,但也还能接受。
高速专线就快很多（速度比肩百度）,但是高速专线并不是满血版

是否支持联网搜索：两个模型皆支持

是否需要登录账户：否

顺带提一嘴：之前网上有传言说高速专线要纳米币,反正我是没有登录也能使用。

里面还带有其他的AI模型,可以试试看✌

{% note warning flat %}反反复复测试后,发现360为了省资源,即便是选择了满血版,如果不是很复杂的问题,居然都不会有思考过程（估计换了v3模型输出）,得要有输出过程才是满血版的{% endnote %}

#### juchats

网址：[https://www.juchats.com/](https://www.juchats.com/)

需要注册,由于是外国的网站,所以大陆经常卡到爆炸,建议使用Github 登录
如遇到google redirecting问题,请耐心等待,等个4~5分钟就好了。

![](deepseek/06-post-13.png)

是否需要登录账号：是

是否支持联网搜索：是

速度：自行体验

{% note warning flat %}注意,juchats免费用户R1模型和v3模型每月对话次数仅500次,且用且珍惜。{% endnote %}

#### 腾讯元宝

网址：[https://yuanbao.tencent.com/](https://yuanbao.tencent.com/)

![](deepseek/06-post-04.png)

是满血版,但prompt不太一样,且添加了知识库,看看他的思考过程吧：

![](deepseek/06-post-08.png)

是否需要登录账户：是

是否支持联网搜索：是

速度：访问很快,答复较快

#### gitcode

网址：[https://gitcode.com/ai](https://gitcode.com/ai)

![](deepseek/06-post-16.png)

是否需要登录账号：是

是否支持联网搜索：是

速度：访问较慢,答复很快。
#### 问小白

网址：[https://www.wenxiaobai.com/](https://www.wenxiaobai.com/)

![](deepseek/06-post-09.png)

访问速度一般,答复速度较快

是否需要登陆账号：否

是否支持联网搜索：是

速度：访问一般,答复较快

#### 知乎直答

网址：[https://zhida.zhihu.com/](https://zhida.zhihu.com/)

![](deepseek/06-post-22.png)

### 几个搜索AI

#### 天工AI

网址：[https://www.tiangong.cn/](https://www.tiangong.cn/)

![](deepseek/06-post-10.png)

访问快,答复较快

查找资料方便快捷。

不登陆每日可以免费使用2次,所以还是建议登陆一下吧。

其他自行探索LOL

#### 秘塔AI

网址：[https://metaso.cn/](https://metaso.cn/)

![](deepseek/06-post-11.png)

需开启{% checkbox checked, 长文本·R1 %} 才能享受deepseek满血版哦(●'◡'●)


### API接入教程

#### 准备工作

下载cherry-studio,因为GUI好看.

下载链接:[https://www.cherry-ai.com/download](https://www.cherry-ai.com/download)

有点慢,但是不碍事,其他的就不用我多教了吧,安装,运行,一气呵成.(实在不会的可以在评论区问我)

#### 硅基流动

首先我们先打开这个网址:[https://cloud.siliconflow.cn/i/k8WH8eJ3](https://cloud.siliconflow.cn/i/k8WH8eJ3)

有我的邀请码,能不能别删掉呢lol😚,都可以获得2000万token哦.

咳咳,总之注册完成之后,我们再打开这个网页:[https://cloud.siliconflow.cn/account/ak](https://cloud.siliconflow.cn/account/ak)

新建一个API:
![](deepseek/06-post-18.png)
![](deepseek/06-post-19.png)
复制一下.
![](deepseek/06-post-20.png)
然后打开cherry-stduio的设置页面.

点击左下角小齿轮(高亮的那个),进入设置,选择硅基流动,填入我们的API密钥,新建一个对话,就可以欢快的聊天啦.

![](deepseek/06-post-21.png)



#### OpenRouter

首先先打开这个网址：[https://openrouter.ai/deepseek/deepseek-r1:free](https://openrouter.ai/deepseek/deepseek-r1:free)

注册一下,搞一个API密钥先：

![](deepseek/06-post-23.png)
点击蓝色按钮,跳转到另一界面：
![](deepseek/06-post-24.png)
给你的密钥取个名字,也可以跟我一样叫model's apikey：
![](deepseek/06-post-25.png)
点击确定,就创建完成啦！
![](deepseek/06-post-26.png)

再次打开cherry studio的设置界面,这次选中OpenRouter,把右上角切换按钮打开,填入API密钥。

![](deepseek/06-post-27.png)

往下滑找到添加按钮,点击,往里面添加模型ID：deepseek/deepseek-r1:free,其他的不变,保存即可。

![](deepseek/06-post-29.png)


返回聊天页面,点击最上边的一个切换模型框,选中deepseek-r1:free,就可以与满血版deepseek聊天啦。

![](deepseek/06-post-28.png)

![](deepseek/06-post-30.png)

截图：

![](deepseek/06-post-31.png)