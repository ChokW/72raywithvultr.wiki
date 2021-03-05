## VPS 服务器搭建流程

### 首先登录  [https://my.vultr.com/](https://www.vultr.com/?ref=7138391) ; <br>

* 确认 "[Billing](https://www.vultr.com/?ref=7138391)" 内是否有余额, 然后选择 "[Deploy](https://www.vultr.com/?ref=7138391)"; <br>

  [Deploy](https://www.vultr.com/?ref=8374363-6G)  一个服务器: <br>

    1. -> Choose Server: Cloud Compute <br>

    2. -> Server Location: 任意一个地区即可 <br>

    3. -> Server Type: Ubuntu 16+ / Debian 8+ / CentOS 7+ (均可)   **_!! 划重点不要选成别的哈 !!_** <br>

    4. -> Server Size: /mo 选没有 iPv6 且最便宜的辣个   **_!! 划重点不要选错 !!_** <br>

    5. -> Additional Features: 空  不需要选 <br>

    6. -> Startup Script: 空 <br>

    7. -> SSH Keys: 空 <br>

    8. -> Server Hostname & Label: 可选项 填写自己服务器的名称 <br>

    9. -> 确认无误点击 "[Deploy Now](https://www.vultr.com/?ref=7138391)" <br>    **_!! 划重点确认无误再点击 !!_**

 
* 等待服务器创建, 静等 "[Status](https://www.vultr.com/?ref=7138391)" 变更为 Running , 刷新页面,可以看到 IP 地址; 同时打开新网页 http://coolaf.com/tool/port , 填写系统分配的 IP 地址, 验证服务器可用性, 端口状态为可用便可进行下一步骤, 否则需要重新创建服务器(循环之前流程, 当前服务器暂时先不要销毁)<br>

------------------
# 恰饭区域
*  Vultr 限定活动 <br>

**注册就送 $ 100, 数量有限先到先得**

[![](https://s2.ax1x.com/2020/01/16/lvTHMt.png)](https://www.vultr.com/?ref=7138391)<br>

------------------

### V2ray 搭建流程
* 服务器创建完成后, 打开电脑终端 (Terminal), 在终端内输入  `ssh root@你的 ip 地址` , 回车, 有提示 "yes/no" 内容时输入 `yes` ; <br>
输入 `source <(curl -sL https://multi.netlify.app/v2ray.sh) --zh`
` 回车, 然后根据提示操作即可, <br>

* 运行结束保存展示的信息<br>
![](https://camo.githubusercontent.com/4b5edd6d5048ea62e90bb25fe3313d018afc73a53a639ad5b2f6e88d87dba029/68747470733a2f2f63646e2e6a7364656c6976722e6e65742f67682f416c76696e393939392f5041432f76327261792f76327261792d322d322e504e47)
<br>

* 安装完 v2ray 后输入代码安装加速插件 `wget -N --no-check-certificate "https://raw.githubusercontent.com/chiakge/Linux-NetSpeed/master/tcp.sh" ` 
<br> `chmod +x tcp.sh` <br> `./tcp.sh` <br>回车, 运行脚本. <br>
![](https://camo.githubusercontent.com/e6d49f52edd130193d5f52e1da0ca2052ab56fa0091b04531645b38246f31459/68747470733a2f2f63646e2e6a7364656c6976722e6e65742f67682f416c76696e393939392f706163322f76756c74722f6e6577626272312e6a7067)

------------------

### 使用 V2ray 
[点击此处选择对应客户端下载](https://github.com/Alvin9999/new-pac/wiki/v2ray%E5%90%84%E5%B9%B3%E5%8F%B0%E5%9B%BE%E6%96%87%E4%BD%BF%E7%94%A8%E6%95%99%E7%A8%8B)

