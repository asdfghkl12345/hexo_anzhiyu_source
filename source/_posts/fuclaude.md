---
title: 秦始皇最新力作：fuclaude部署使用指南
tags: 科技
abbrlink: 21712
date: 2024-09-01 13:28:37
cover: https://images.wxiaow.top/hexo_cover/%E5%91%8A%E5%88%AB%E5%B0%81%E5%8F%B7.png
ai:
  - 这段内容描述了作者发现前GitHub用户秦始皇wozulong再次手搓玩具，并介绍了一个项目。该项目旨在解决国内无法直接访问claude ai的问题。他提供了准备工作和食用方法，包括使用watt toolkit加速、复制链接、创建Cloudflare worker等步骤。最后，他提到了一个始皇的demo网站供使用。整个过程涉及多个工具和步骤，以帮助用户访问claude ai。
# main_color: '#06ec02'
---

{% note 'fas fa-bullhorn' simple %}
我把图片找回来啦！
{% endnote %}

我是一个喜欢~~搞事~~上网冲浪的男孩

最近，我发现了之前的[秦始皇wozulong](https://github.com/wozulong)居然又在搓玩具了，fuclaude,意义我就不说了，字面意思。

因为国内不能直接访问claude ai,所以就出现了这个项目

1. 准备工作：
    - steam++(现已改名为[watt toolkit](https://steampp.net/))
    - 可以上网的浏览器
    - 一个huggingface账号
    - 一个cloudflare账号
2. 食用方法：
    1. 打开watt toolkit，点上github加速。

        ![加速！](https://post-file.wxiaow.top/02-post-01.png)

    2. 打开[这个链接](https://huggingface.co/spaces/wangxiaowang/fuclaude)，点击右上角三个点，然后点击duplicate this space，信息填一下，静待一会儿，等到像下图一样，有Running的绿字，就代表成功了

        ![复制空间](https://post-file.wxiaow.top/02-post-02.png)

    3. 复制有圈的这行链接，每个人的不一样，也可以复制我的:**wangxiaowang-fuclaude.hf.space**

    ![复制链接](https://post-file.wxiaow.top/02-post-03.png)

    d. 打开[cloudflare](https://dash.cloudflare.com/),没有账号的注册一下,注意哈，可能要等好久，实在不行就用点魔法吧。

    创建一个新的worker，名字为fuclaude。

    ![创建worker](https://post-file.wxiaow.top/02-post-04.png)

    点击编辑代码

    ![编辑代码](https://post-file.wxiaow.top/02-post-05.png)

    在里面填上

    ```jsx
    addEventListener(
      "fetch",event => {
         let url=new URL(event.request.url);
         url.hostname="wangxiaowang-fuclaude.hf.space"; // 修改成自己的huggingface复制下来的地址
         url.protocol='https'; 
         let request=new Request(url,event.request);
         event. respondWith(
           fetch(request)
         )
      }
    )
    ```

    然后再点击部署，绑定一下域名就ok了。建议白嫖党申请us.kg后缀域名,不建议申请cloudns域名,详见视频[2024最新免费域名教程，可托管CF，零失败率，解决所有坑点。](https://www.bilibili.com/video/BV1by411B7Ko/?spm_id_from=333.976.0.0&vd_source=9b7ef618693297e7c889951b2210fb89) 里面也有怎么绑定域名的方法，建议康康

    如果你都不想搞，那可以用始皇的demo网站:[https://demo.fuclaude.com/](https://demo.fuclaude.com/) ，注册一个就行了。