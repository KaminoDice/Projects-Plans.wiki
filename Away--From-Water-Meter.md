
网络监控无非两种，流量拦截与客户端监控。

流量拦截不需要学生安装客户端就可以监控，然而学生可以比较容易地通过加密传输与连接代理绕过。

然而客户端就很可怕了，被盯上之后你的一举一动都会被监控，不过前提是需要在学生安装客户端。

我吉也是大名鼎鼎的[深信服上网行为管理](http://www.v2ex.com/t/160242)系统的客户，并不能保证Dr.COM认证客户端有没有被植入深信服的监控模块，

所以第一步就是要完全结束Dr.COM进程(用任务栏管理器吧)，中断IPv4连结。



## ！！！你设备的系统是Windows7以上 还有 iOS对吧！！！

#最简方案(热点+代理)

连接你室友的热点避免使用客户端，

再套层全局代理来加密访问防止网关拦截

最为简单方便。

电脑(Windows)可以使用Shadowsocks[下载链接](https://github.com/shadowsocks/shadowsocks-windows/releases/download/3.0/Shadowsocks-3.0.zip)

你的iPhone可以则可以用AnyConnect(Apple Store自己搜吧)

(我用QQ给你分享个帐号？)



--------------------------------------------------------------


如果你想找麻烦可以继续看下去。。。

***


#复杂方案
##第零步——————MAC Change
[参考百度经验吧。。。](http://jingyan.baidu.com/article/5bbb5a1b39321013eba179f3.html)

修改MAC地址后就与学校网络中心注册的信息不一样了，大概就不会知道你所在的寝室了。。。

[做完****的事情后别忘了换回来就是了不然不能用客户端了]

##第一步—————— First of All ----- IPv6Only
校园网可以直接访问 IPv6 网络。
于是查看网络状态并打开相关网络的属性，

![Net State](https://github.com/KaminoDice/Projects-Plans/blob/master/Screenshot%20-%202016%E5%B9%B404%E6%9C%8815%E6%97%A5%20-%2018%E6%97%B645%E5%88%8650%E7%A7%92.png)

之后取消勾选［Internet协议版本4（IPv4）］,

[做完****的事情后别忘了勾选回来就是了不然不能用客户端了]

然后勾选［Internet协议版本6（IPv6）］并修改其［属性］，

![TCP/IP](https://github.com/KaminoDice/Projects-Plans/blob/master/Screenshot%20-%202016%E5%B9%B404%E6%9C%8815%E6%97%A5%20-%2018%E6%97%B644%E5%88%8611%E7%A7%92.png)

在弹出的窗口中，选择［使用下面的 DNS 服务器地址］，
填入下面的 DNS 服务器地址：
    2001:778::37

![DNS/NAT64](https://github.com/KaminoDice/Projects-Plans/blob/master/Screenshot%20-%202016%E5%B9%B404%E6%9C%8815%E6%97%A5%20-%2018%E6%97%B644%E5%88%8650%E7%A7%92.png)


##方案1  DNS/NAT64中转
用百度测试一下IP

![IP](https://github.com/KaminoDice/Projects-Plans/blob/master/BAIDUIP.png)

如此一来，访问IPv4网站之时便会通过立陶宛网络中心的服务器进行中转，可以满足大部分情况的需求。

（局限性：IPv6的访问是裸连的,不过国内大部分网站并没有对IPv6开放滋磁所以并不会用IPv6直连，而且分配的IP是动态的学校的服务器应该没有记录）

~~##方案 2 XX-Net(GAE)~~
~~在方案一基础上参考项目 [XX-Net](https://github.com/XX-net/XX-Net)~~

~~中文文档[链接](https://github.com/XX-net/XX-Net/wiki/%E4%B8%AD%E6%96%87%E6%96%87%E6%A1%A3)~~

~~在设置里勾选教育网模式后便可以通过IPv6用GoogleAppEngine来中转访问([部署自己的appid](https://github.com/XX-net/XX-Net/wiki/how-to-create-my-appids)更加安全)~~

~~(局限性：Google的服务器访问某些大陆服务器会受限)~~

诶，诶诶！！oAgent貌似只有混淆没有加迷，好作死。。。

##方案 3 TOR（有些麻烦） 
网络匿名鼎鼎大名的TOR当然最安全然而我没试过，只是听说IPv6可以直接架网桥......

通过IPv6连接自建的VPN/SS再配合TOR多重更是万无一失，然而我没有支持IPv6的服务器...

不过有个物院唐班的大二学长有用服务器自建，你可以向他借借试试？

(只在Android上用过TOR所以并不熟悉)...

#客户端重新编译
Dr.COM认证客户端已被我吉软院某学长（毕业）破解，

按照本项目[主页](https://github.com/drcoms/jlu-drcom-client)（目前南湖校区某学长在维护）重新编译后便可以纯净的认证客户端，

之后在*使用代理*或者*传输加密*就可以避免监控了。

（好吧非常麻烦）
***

***
