# RackNerd 如何安装 OneinStack：完整手把手教程，最低年付 $11.29 搞定建站环境

买了台 RackNerd 的 VPS，想搭建个网站，想着用 OneinStack 部署 LNMP 环境，然后发现网上的教程要么太老、要么太散、要么缺这少那……

这篇就是专门给这种情况写的。从买好 VPS 到 OneinStack 跑起来，一步步走完，命令都是现成的，直接复制粘贴就行。

---

## 为什么选 RackNerd + OneinStack 这个组合

先说 RackNerd 这边。它是一家美国主机商，KVM 架构，SSD RAID-10 存储，1Gbps 带宽，有美国洛杉矶、圣何塞、达拉斯、纽约、新泽西、芝加哥等多个机房，还有阿姆斯特丹节点。最关键的是价格，年付方案从 $11.29 起，折算下来一个月还不到一美元，工单客服平均响应 10 分钟以内。对于想折腾建站环境的人来说，这个成本进入门槛极低，搞坏了重装就是了，没什么心理负担。

OneinStack 这边，是一套开源的 Linux 一键安装脚本，支持 LNMP（Nginx + MySQL + PHP）、LAMP、LNMPA 等多种组合，还能装 Java/Tomcat 环境。相比宝塔面板，它不需要注册手机验证，更简洁也更透明。相比军哥 LNMP，OneinStack 更新更及时，每次组件有更新都会同步发版。对于 VPS 建站来说，是个很稳的选择。

两个结合在一起，就是：便宜的机器 + 成熟的建站环境，适合个人博客、小型企业站、WordPress 站、测试环境等各种场景。

👉 [立即选购 RackNerd VPS，年付最低 $11.29 起](https://my.racknerd.com/aff.php?aff=16470)

---

## 教程目标与预期成果

跟着这篇走下来，你会完成：

1. 购买并激活 RackNerd KVM VPS
2. 通过 SSH 连接上服务器
3. 安装 OneinStack（LNMP 环境，含 Nginx + MySQL + PHP）
4. 添加虚拟主机，绑定域名，配置 SSL（Let's Encrypt 免费证书）

整个流程如果机器性能正常、网络没问题，大概需要 30～60 分钟。

---

## 第一步：准备工作

**选套餐**

RackNerd 目前新年促销方案仍然有效，以下是主要的 KVM VPS 选择：

| 套餐 | vCPU | 内存 | SSD | 月流量 | 年付价格 | 购买链接 |
|------|------|------|-----|--------|----------|----------|
| 1 GB 入门款 | 1 核 | 1 GB | 24 GB | 2000 GB | $11.29/年 |  [立即购买](https://my.racknerd.com/cart.php?a=add&pid=903&aff=16470) |
| 2 GB 进阶款 | 1 核 | 2 GB | 40 GB | 3500 GB | $18.29/年 |  [立即购买](https://my.racknerd.com/cart.php?a=add&pid=904&aff=16470) |
| 3.5 GB 最热款 | 2 核 | 3.5 GB | 65 GB | 7000 GB | $32.49/年 |  [立即购买](https://my.racknerd.com/cart.php?a=add&pid=905&aff=16470) |
| 4 GB 中高款 | 3 核 | 4 GB | 105 GB | 9000 GB | $43.88/年 |  [立即购买](https://my.racknerd.com/cart.php?a=add&pid=906&aff=16470) |
| 6 GB 高配款 | 4 核 | 6 GB | 140 GB | 12000 GB | $59.99/年 |  [立即购买](https://my.racknerd.com/cart.php?a=add&pid=907&aff=16470) |

> 安装 OneinStack 建议内存至少 1 GB。跑 WordPress 等 PHP 程序，1 GB 勉强够，2 GB 比较舒服，3.5 GB 可以同时跑多个站。

在结账时可以尝试填入优惠码 `INTENSEINVESTOR`，可获得 KVM VPS 终身 7 折优惠（新购有效，具体以结账页显示为准）。

**选系统**

推荐选 **CentOS 7** 或 **Debian 11 / Ubuntu 20.04**。OneinStack 对这几个系统支持最好。本文以 CentOS 7 为例，Debian/Ubuntu 的命令会有小差异（主要是包管理器 yum 换 apt-get）。

**准备 SSH 工具**

- Windows 用户：[Xshell](https://www.netsarang.com/zh/xshell/)（个人版免费）或 PuTTY
- Mac / Linux 用户：系统自带终端，直接用

购买完成后，RackNerd 会发一封邮件到你注册的邮箱，邮件主题是 `KVM VPS Login Information`，里面有：服务器 IP、root 密码、SSH 端口（默认 22）。这三样东西是后面连接服务器用的，先保存好。

---

## 第二步：SSH 登录服务器

打开 Xshell 或终端，输入：

bash
ssh root@你的服务器IP -p 22


提示输入密码，把邮件里的 root 密码粘贴进去（注意 Linux 输入密码不显示任何内容，输完直接回车就行）。

登录成功后，先更新一下系统：

**CentOS / RedHat：**
bash
yum update -y


**Debian / Ubuntu：**
bash
apt-get update -y && apt-get upgrade -y


这步不是必须的，但养成习惯，更新一下可以减少后续的奇怪问题。

---

## 第三步：安装前置依赖工具

OneinStack 安装过程中需要 `wget` 和 `screen`，screen 的作用是保持安装窗口，就算 SSH 断了也不会中断安装进程。

**CentOS / RedHat：**
bash
yum -y install wget screen curl python


**Debian / Ubuntu：**
bash
apt-get -y install wget screen curl python3


---

## 第四步：下载 OneinStack 安装包

RackNerd 的 VPS 节点在海外，推荐用国际下载地址（不含源码，更轻量）：

bash
wget https://mirrors.linuxeye.com/oneinstack.tar.gz


如果你的 VPS 下载速度慢，也可以用含源码的完整包：

bash
wget https://mirrors.linuxeye.com/oneinstack-full.tar.gz


下载完成后解压：

bash
tar xzf oneinstack.tar.gz
cd oneinstack


---

## 第五步：开启 screen 窗口，启动安装

这一步很重要。用 screen 开一个会话，万一 SSH 连接中断，安装进程不会被杀掉：

bash
screen -S oneinstack


进入 screen 会话后，执行安装脚本：

bash
./install.sh


> ⚠️ 注意：不要用 `sh install.sh` 或 `bash install.sh`，会出问题，必须用 `./install.sh`。

如果 SSH 断线了，重新连接服务器后执行：

bash
screen -R oneinstack


就可以恢复到安装窗口，继续看安装进度。

---

## 第六步：交互式选择安装组件

脚本启动后会一步步问你要安装什么，下面是常见的选择思路：

**1. 是否修改 SSH 端口？**

建议改，把默认的 22 端口改成一个五位数端口，比如 `52222`，可以减少大量扫描攻击。

**2. 是否安装防火墙（iptables）？**

RackNerd VPS 没有内置的安全组，建议选 `y` 安装。

**3. Web 服务器选哪个？**

选 `1`（Nginx）。Nginx 性能更好，资源占用低，适合 VPS 建站。

**4. PHP 版本选哪个？**

选 PHP 8.1 或 PHP 7.4 都可以。如果你打算跑 WordPress，PHP 8.x 版本已经有很好的支持。

**5. PHP 缓存加速？**

选 `ZendOPcache`，这是目前最稳的方案。

**6. 数据库选哪个？**

日常建站选 MySQL 5.7 或 MySQL 8.0，内存 1 GB 的话 MySQL 5.7 更节省资源。

**7. 是否安装 phpMyAdmin？**

初学者建议装，方便图形化管理数据库。

选完后，脚本会显示你的配置列表，确认没问题后按回车，安装开始。根据 VPS 配置和网络情况，安装大概需要 20～60 分钟，去泡杯茶。

---

## 第七步：安装完成，记录关键信息

安装完成后，终端会显示一个总结界面，里面有：

- Nginx 状态、MySQL root 密码
- phpMyAdmin 访问地址
- 各个服务的配置文件路径

**一定要把 MySQL root 密码截图或复制保存好**，后续添加数据库要用。

验证安装是否成功：

bash
# 检查 Nginx 是否在跑
/etc/init.d/nginx status

# 检查 MySQL 是否在跑
/etc/init.d/mysqld status

# 检查 PHP-FPM 是否在跑
/etc/init.d/php-fpm status


用浏览器访问你的服务器 IP，如果看到 Nginx 的默认页面或者 OneinStack 的欢迎页，说明安装成功了。

---

## 第八步：添加虚拟主机，绑定域名

OneinStack 自带虚拟主机管理脚本，添加一个新站点只需要执行：

bash
cd ~/oneinstack
./vhost.sh


脚本会问你几个问题：

**1. HTTP 还是 HTTPS？**

- 选 `1`：仅 HTTP（不推荐，现在全站 HTTPS 是标配）
- 选 `2`：用自己已有的 SSL 证书
- 选 `3`：用 Let's Encrypt 自动申请免费 SSL 证书（强烈推荐）

> 选 Let's Encrypt 需要提前把域名 DNS 解析到 VPS 的 IP 上，等解析生效后再操作。

**2. 输入域名**

比如 `example.com`，根据提示还会问是否同时绑定 `www.example.com`。

**3. 网站根目录**

默认是 `/data/wwwroot/你的域名`，一般不用改。

**4. URL 重写规则（Rewrite）**

如果装 WordPress，选 WordPress 对应的规则；Typecho、DedeCMS 等也都有对应选项；普通静态站选 None。

配置完成后，OneinStack 会自动重载 Nginx，新站点就生效了。

把你的网站文件上传到 `/data/wwwroot/你的域名/` 目录下，就可以通过域名访问了。

---

## 进阶技巧：OneinStack 常用操作

**重启服务**

bash
/etc/init.d/nginx restart
/etc/init.d/mysqld restart
/etc/init.d/php-fpm restart


**添加/删除 PHP 扩展**

bash
cd ~/oneinstack
./install.sh   # 再次执行，选择需要的 PHP 扩展安装
./uninstall.sh # 卸载不需要的组件


**设置自动备份**

bash
cd ~/oneinstack
./backup_setup.sh


按提示可以配置备份到本地、阿里云 OSS、七牛云、Amazon S3、Dropbox 等多种目标，非常实用。

**脚本目录说明**

安装完成后 `oneinstack` 目录不要删，以后会经常用到：

- `vhost.sh`：添加/管理虚拟主机
- `addons.sh`：安装附加模块（如 Python3、WAF 防御等）
- `backup.sh`：执行备份
- `upgrade.sh`：升级软件版本
- `uninstall.sh`：卸载组件

---

## RackNerd 全套餐对比表格

| 套餐 | vCPU | 内存 | SSD 存储 | 月流量 | 带宽 | 年付价格 | 购买 |
|------|------|------|----------|--------|------|----------|------|
| KVM VPS 1 GB | 1 核 | 1 GB | 24 GB | 2000 GB | 1 Gbps | $11.29/年 |  [购买](https://my.racknerd.com/cart.php?a=add&pid=903&aff=16470) |
| KVM VPS 2 GB | 1 核 | 2 GB | 40 GB | 3500 GB | 1 Gbps | $18.29/年 |  [购买](https://my.racknerd.com/cart.php?a=add&pid=904&aff=16470) |
| KVM VPS 3.5 GB ⭐最热 | 2 核 | 3.5 GB | 65 GB | 7000 GB | 1 Gbps | $32.49/年 |  [购买](https://my.racknerd.com/cart.php?a=add&pid=905&aff=16470) |
| KVM VPS 4 GB | 3 核 | 4 GB | 105 GB | 9000 GB | 1 Gbps | $43.88/年 |  [购买](https://my.racknerd.com/cart.php?a=add&pid=906&aff=16470) |
| KVM VPS 6 GB | 4 核 | 6 GB | 140 GB | 12000 GB | 1 Gbps | $59.99/年 |  [购买](https://my.racknerd.com/cart.php?a=add&pid=907&aff=16470) |
| 独立服务器 E3-1240 V3 | 4 核 8 线程 | 32 GB | 1 TB SSD + 3 TB HDD | 不限流量 | 1 Gbps | $64.95/月 |  [购买](https://my.racknerd.com/cart.php?a=add&pid=908&aff=16470) |
| 独立服务器 Ryzen 7600 | 6 核 12 线程 | 64 GB | 1 TB NVMe | 不限流量 | 1 Gbps | $109.95/月 |  [购买](https://my.racknerd.com/cart.php?a=add&pid=909&aff=16470) |
| 独立服务器 Dual E5-2683 v4 | 32 核 64 线程 | 256 GB | 2 × 2 TB SSD | 不限流量 | 1 Gbps | $209.00/月 |  [购买](https://my.racknerd.com/cart.php?a=add&pid=910&aff=16470) |

> 所有 KVM VPS 套餐均包含：完整 root 权限、1 个独立 IPv4、KVM/SolusVM 控制面板、DDoS 防护、免费 Clientexec 授权。VPS 即时开通，独立服务器需要 24～72 小时手动配置。

---

## 常见报错与解决

**Q：安装过程中 SSH 断了，怎么恢复？**

重新 SSH 连接服务器，执行 `screen -R oneinstack`，就能恢复到安装窗口。

**Q：执行 `./install.sh` 报 Permission denied？**

执行 `chmod +x install.sh`，给脚本加上执行权限。

**Q：Let's Encrypt 申请证书失败？**

最常见原因是域名解析还没生效，或者 80/443 端口被防火墙挡住了。等解析生效后重试，或者先检查 iptables 规则：

bash
iptables -L -n | grep 80
iptables -L -n | grep 443


如果没有放行，手动加规则：

bash
iptables -I INPUT -p tcp --dport 80 -j ACCEPT
iptables -I INPUT -p tcp --dport 443 -j ACCEPT


**Q：内存只有 1 GB，安装时卡顿或报错？**

1 GB 内存有时候不够，可以先加一个临时的 Swap 虚拟内存：

bash
dd if=/dev/zero of=/swapfile bs=1M count=1024
chmod 600 /swapfile
mkswap /swapfile
swapon /swapfile


这会创建 1 GB 的 Swap，安装完可以保留也可以删掉。

---

## 总结

用 RackNerd VPS 跑 OneinStack，整个流程下来其实不复杂。最费时间的是等安装脚本跑完那段，其他都是一步步按提示操作。

费用方面，年付 $11.29 的 1 GB VPS 跑个人博客完全够用，$32.49 的 3.5 GB 套餐是目前性价比最高的选择，跑 WordPress + 多个站绰绰有余。这两个价位加起来也买不了一顿外卖，而且续费价格不涨，这是 RackNerd 被老用户反复提到的一个优点。

环境跑起来了，接下来就是把你想跑的程序往上放了。

👉 [点击这里查看 RackNerd 当前全部方案，选一台合适的 VPS 开始搭建](https://my.racknerd.com/aff.php?aff=16470)
