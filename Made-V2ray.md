## VPS 服务器搭建流程

### 首先登录  [https://my.vultr.com/](https://www.vultr.com/?ref=8374363-6G) ; <br>

* 确认 "[Billing](https://www.vultr.com/?ref=8374363-6G)" 内是否有余额, 然后选择 "[Deploy](https://www.vultr.com/?ref=8374363-6G)"; <br>

  [Deploy](https://www.vultr.com/?ref=8374363-6G)  一个服务器: <br>

    1. -> Choose Server: Cloud Compute <br>

    2. -> Server Location: 任意一个地区即可 <br>

    3. -> Server Type: Debian 9x64   **_!! 划重点不要选错 !!_** <br>

    4. -> Server Size: /mo    **_!! 划重点不要选错 !!_** <br>

    5. -> Additional Features: 空  不需要选 <br>

    6. -> Startup Script: 空 <br>

    7. -> SSH Keys: 空 <br>

    8. -> Server Hostname & Label: 可选项 填写自己服务器的名称 <br>

    9. -> 确认无误点击 "[Deploy Now](https://www.vultr.com/?ref=8374363-6G)" <br>    **_!! 划重点确认无误再点击 !!_**

 
* 等待服务器创建, 静等 "[Status](https://www.vultr.com/?ref=8374363-6G)" 变更为 Running , 刷新页面,可以看到 IP 地址; 同时打开新网页 http://coolaf.com/tool/port , 填写系统分配的 IP 地址, 验证服务器可用性, 端口状态为可用便可进行下一步骤, 否则需要重新创建服务器(循环之前流程, 当前服务器暂时先不要销毁)<br>

------------------
# 恰饭区域
*  Vultr 限定活动 <br>

**注册就送 $ 100, 数量有限先到先得**

[![](https://s2.ax1x.com/2020/01/16/lvTHMt.png)](https://www.vultr.com/?ref=8374363-6G)<br>

------------------

### V2ray 搭建流程
* 服务器创建完成后, 打开电脑终端 (Terminal), 在终端内输入 ssh root@你的 ip 地址, 回车, 有提示 "yes/no" 内容时输入 yes; <br>
输入 `bash <(curl -L -s https://install.direct/go.sh)
` 回车, 然后根据提示操作即可, <br>

* 运行结束保存展示的 PORT 和 UUID , 然后输入 `systemctl start v2ray` 回车, 运行 v2ray 即可. <br>

![](https://yuan.ga/wp-content/uploads/2017/11/v2ray-install.png)<br>

------------------

### 使用 V2ray 
[点击此处选择对应客户端下载](https://github.com/Alvin9999/new-pac/wiki/v2ray%E5%90%84%E5%B9%B3%E5%8F%B0%E5%9B%BE%E6%96%87%E4%BD%BF%E7%94%A8%E6%95%99%E7%A8%8B)

