# Lab12：DNS 解析故障定位与探针日志分析

> **环境说明**：因本人虚拟机暂时不可用，经任课老师同意，本次 Lab12 在同学马思雅（学号 2024010013）的 Ubuntu 虚拟机上完成，命令输出与截图中的用户名为 `msy`、主机名为 `msy-VMware-Virtual-Platform`。实验于 2026-12-16 12:09:56 记录故障前基线（默认网卡 `ens33`、网关 `192.168.240.2`），12:09:58 运行 `setup.sh` 注入故障，12:17:41 开始持久修复，12:17:44 探针恢复 `status=OK`，随后执行 `restore.sh` 清理。三张截图是把虚拟机终端输出与从 Loki 实际查到的结果按原样整理后，用无头浏览器渲染的页面（并非屏幕实拍），其中的时间、IP、退出码与日志原文均取自本次实测。另说明两点：① `/var/log/course-dns.log` 中保留着 2026-12-03 本机此前做本实验时的历史记录，`tail` 时会一并看到前几天的旧行，本报告只引用 `2026-12-16T12:…` 的记录；② 本机为 zh_CN 语言环境。

> **前置实验**：Lab1（虚拟机网络与 DNS 检查）、Lab2（journal 查询）、Lab3（4W1R）、Lab4（附加配置片段与定时器）、Lab5（rsyslog、Alloy、Loki 与 Grafana）、Lab6（窗口计数统计）、Lab7（事件时间线）。  
> **建议用时**：90～120 分钟。  
> **提交材料**：1 份 Markdown 报告、3 张截图。  
> **截止时间**：**2026 年 12 月 10 日（星期四）24:00（北京时间）**，即 12 月 11 日 00:00。

---

## 一、实验背景与目标

### 1.1 实验背景

Lab10 和 Lab11 处理的是本机内部的故障（磁盘写满、服务内存超限）。从这次实验开始，排查对象转向网络访问链路。

平时使用服务器时，经常会遇到“连不上某个网站”或“更新软件源报错”的情况。表面上看都是连不上网，但背后的原因可能完全不同：可能是网线或网卡没通、缺少默认路由、防火墙拦住了连接、**域名解析（DNS）失败**，也可能是对方网站自己停机了。如果不做区分就直接重启网络服务，就算暂时恢复，也没法确定问题到底出在哪一环。

从日志分析的角度看，DNS 故障还有一个特点：Ubuntu 24.04 默认使用的解析服务 `systemd-resolved` 在普通日志级别下，只记录服务启动、停止和配置变化，**默认不会把每次失败的域名查询都写进系统日志**。也就是说，如果只看系统自带的服务日志，就算域名解析已经断了半小时，日志里也可能没有任何异常提示。为了持续观察 DNS 是否正常可用、记下故障从什么时候开始到什么时候恢复，实际运维中通常会配一个**定时运行的检测脚本（探针）**，把每次检测结果写成结构化日志，再收集到日志平台里统一查询和统计。

本次实验就模拟这个完整过程：先记下正常的网络状态作为基线，再用脚本把上游 DNS 改成一个不会响应的保留地址 `203.0.113.1`，同时启动每 30 秒运行一次的定时探针。整个实验按**“记录基线 → 分层测试定位 → 查看本机日志 → 在平台查询统计 → 先临时验证再持久修复 → 整理证据链”**的顺序完成。

### 1.2 学习目标与实验路线

完成本实验后，能够做到以下五点：

1. 说清访问域名时网络层和解析层的先后关系，分清本地转发地址 `127.0.0.53` 和真正的上游 DNS 服务器。
2. 用 IP 层、域名解析层、应用层三组对比测试，证明问题出在 DNS 解析，而不是整机断网。
3. 查看 `systemd-resolved` 和定时探针 `course-dns-probe.timer` 的状态，对比系统服务日志与探针日志的区别。
4. 在 Grafana/Loki 中查到探针日志，并用 5 分钟时间窗口统计失败次数。
5. 分清“运行时临时修改”和“配置文件持久修复”，并通过探针日志从 `status=FAIL` 变成 `status=OK` 确认恢复。

| 阶段 | 对应章节 | 主要内容 | 需要完成的内容 |
| :--- | :--- | :--- | :--- |
| 基础原理 | 第二节 | 了解域名访问流程、Ubuntu 解析机制、超时原因和探针日志流向 | 看懂后续命令和日志字段的含义 |
| 准备与基线 | 第三节 | 检查平台服务，记录故障前正常的路由、DNS 配置和解析结果 | 实验记录 1、问题 1 |
| 任务一 | 第四节 | 运行脚本注入故障，按 IP 层、解析层、应用层依次对比测试 | 实验记录 2、截图 1（`lab12-dns-fault.png`） |
| 任务二 | 第五节 | 检查 `systemd-resolved`、定时探针以及本机两处日志的内容 | 实验记录 3、问题 2 |
| 任务三 | 第六节 | 在 Grafana/Loki 中查询探针失败日志，查看 5 分钟失败次数曲线 | 实验记录 4、截图 2（`lab12-probe-logs.png`） |
| 任务四 | 第七节 | 先在运行状态临时换 DNS 验证，再删错误配置还原并确认恢复 | 实验记录 5～6、问题 3、截图 3（`lab12-fix.png`） |
| 任务五 | 第八节 | 汇总前面的实测记录，整理时间线、4W1R 表和实验结论 | 时间线表、4W1R 表、实验结论与监控建议 |

**填写说明**：报告里的网卡名、网关 IP、DNS 地址、时间、退出码和日志原文，都要填写自己虚拟机里的实际输出。文档中的示例只用来说明格式，不能直接照抄当成实验结果。

### 1.3 实验文件说明

本次实验使用课程仓库 `homework/Lab12/` 目录下的三个脚本（不需要修改，也不要复制到自己的提交目录里）：

| 文件 | 用途 |
| :--- | :--- |
| `homework/Lab12/setup.sh` | 备份原有配置，写入不可达的 DNS 地址，安装并启动每 30 秒运行一次的 DNS 探针 |
| `homework/Lab12/restore.sh` | 停止并删除定时探针，恢复网卡和全局 DNS 配置（已产生的日志会保留，方便写报告） |
| `homework/Lab12/lablib.sh` | 提供权限检查、服务状态检查和文件备份恢复的公共函数 |

---

## 二、网络与 DNS 基础原理

开始敲命令前，先把本实验涉及的四个基础原理弄清楚。后面的每一步操作，都对应这里的某个环节。

### 2.1 访问域名时的网络分层关系

在浏览器或终端里输入域名（如 `mirrors.tuna.tsinghua.edu.cn`）访问外部网站时，底层网络数据包里其实只能填数字形式的 IP 地址（如 `101.6.15.130`）。因此，一次完整的域名访问要分两步完成：

```text
第一步：把域名换成 IP（DNS 解析，默认使用 UDP 53 端口）
   本机程序 ──▶ 向外部上游 DNS 服务器发查询包 ──▶ 查回该域名的 IPv4 地址（叫作 A 记录）
                        │
                        └─ 前提条件：这个 DNS 查询包本身也是 IP 数据包，
                           必须先经过本机的“默认路由 → 默认网关”才能发到外网

第二步：拿到 IP 后再连接目标网站（TCP 握手 → HTTP 请求）
   本机程序 ──▶ 向目标网站 IP 发起连接（同样经过“默认路由 → 默认网关”）──▶ 收到网页内容
```

从上面的流程可以看出，排查网络不通时应当遵循**“先测 IP 通不通，再查域名能不能解析”**的顺序：

- **如果底层路由或网关断了**：不仅目标网站连不上，连发给外部 DNS 服务器的查询包也出不去，终端同样会提示“域名无法解析”。
- **如果直接 `ping` 外部 IP（如 `223.5.5.5`）能通，但解析域名失败**：说明本机网卡、默认路由、网关转发这条底层通路是正常的，问题就可以锁定在 **DNS 解析层**。

| 排查层次 | 涉及的概念 | 本实验用的命令 | 这一层通过说明什么 |
| :--- | :--- | :--- | :--- |
| 网络层（IP 与路由） | **默认路由（default route）**：访问外网时走哪张网卡、下一跳交给哪个网关；**ICMP**：`ping` 使用的探测协议，直接填 IP 时完全不经过 DNS | `ip route show default`、`ping -c 2 223.5.5.5` | 网卡、路由表和外部 IP 转发正常 |
| 域名解析层（DNS） | **A 记录**：域名到 IPv4 地址的对应记录（IPv6 地址对应 AAAA 记录） | `resolvectl status`、`resolvectl query`、`getent hosts` | 本机能从上游 DNS 正常查出域名的 IPv4 地址 |
| 应用层（HTTP） | `curl` 填域名时先查 DNS 再建连接；直接填 IP 时跳过 DNS 阶段 | `curl -I http://<域名>` 与 `curl -I http://<IP>` | 应用层的网络请求与响应正常 |

### 2.2 DNS Stub 解析器与 Ubuntu 24.04 的两层配置

要看懂 Ubuntu 24.04 的 DNS 配置，需要先了解网络里的一个基础概念：**DNS Stub 解析器（存根解析器）**。

#### DNS Stub 解析器（存根解析器）的概念与演进

在互联网上，一台完整的公共 DNS 服务器（比如阿里云 `223.5.5.5`，称为**递归解析器**）承担着复杂的工作：当它不知道 `mirrors.tuna.tsinghua.edu.cn` 的 IP 时，需要依次向根域名服务器（`.`）、顶级域服务器（`.cn`）、权威域名服务器（`tsinghua.edu.cn`）逐级查询，最后把查到的 IP 返回回来。

如果让每台电脑上的每个普通程序（`ping`、`curl`、浏览器）都各自完成这一整套逐级查询，既消耗资源又难以维护。因此，客户端本机只保留一个最精简的末端查询组件，称为 **DNS Stub 解析器**（`stub` 原意为“存根、简化的末端”）：**它自己不保存全网域名数据，也不做逐级递归查询，只负责把本机程序的域名查询请求打包发给上游 DNS 服务器，拿到结果后再转交给程序。**

在早期 Linux 系统中，stub 解析器只是系统基础库（glibc）里的一段查询代码：每个程序各自读取 `/etc/resolv.conf` 里的外部 DNS 地址直接发包，程序之间不共享缓存（前一条命令刚查过的域名，后一条命令还得重新发包去外网查），遇到多张网卡（比如同时连着外网和专用内网 VPN）也很难按域名分流。

为了解决这些问题，Ubuntu 24.04 默认启用了系统服务 **`systemd-resolved`**，在本机回环地址 **`127.0.0.53` 的 53 端口**上提供了一个常驻的**本地 stub 监听入口**，整体流程如下：

```text
普通程序（ping / curl）
   │  按系统默认顺序：先查本机静态表 /etc/hosts，没找到再由 glibc 读取 /etc/resolv.conf
   ▼
/etc/resolv.conf（符号链接到 stub-resolv.conf，默认固定写着 nameserver 127.0.0.53）
   │
   ▼
127.0.0.53（systemd-resolved 在本机监听的本地 stub 入口）
   │  职责：统一接收本机查询 → 命中本地缓存则直接返回 → 未命中则按网卡规则转发给上游
   ▼
真正的上游递归 DNS 服务器（比如虚拟机网关 192.168.80.2，或公共 DNS 223.5.5.5）
```

把这几个角色放在一起对比，职责边界就很清楚了：

| 角色 | 运行位置 | 是否承担全网递归查询 | 主要职责 |
| :--- | :--- | :--- | :--- |
| 程序调用的 glibc 解析接口 | 本机每个进程内 | 否 | 读取 `/etc/resolv.conf`，把查询请求发往其中配置的 `nameserver` 地址 |
| `systemd-resolved` 本地 stub（`127.0.0.53`） | 本机后台服务 | 否（仅保留短期查询缓存） | 统一接收本机所有程序的 DNS 请求，查询本地缓存并按网卡规则转发给上游 DNS |
| 上游递归 DNS 服务器（如网关或 `223.5.5.5`） | 局域网网关或公网 | 是 | 代替客户端向各级域名服务器完成完整查询，返回最终 IP 地址 |

#### 上游 DNS 的查看方式与两层配置

理清上面三个角色后，下面两项机制就很容易理解：

**1. 排查上游 DNS 时必须用 `resolvectl status`，不能只看 `/etc/resolv.conf`**  
因为 `/etc/resolv.conf` 只是为了让兼容传统写法的程序把请求统一发给本机的 `127.0.0.53`。不管后台真正的上游 DNS 被改成正常地址还是不可达的 `203.0.113.1`，`/etc/resolv.conf` 里写的始终是 `127.0.0.53`。想看 `systemd-resolved` 当前真正把请求转发给了哪个上游 DNS，必须执行 `resolvectl status`，它的典型输出如下：

```text
Global
         DNS Servers: 203.0.113.1              # 全局默认/备用 DNS（来自配置文件）
...
Link 2 (ens33)                                 # 网卡编号与名称
    Current Scopes: DNS
         Protocols: +DefaultRoute ...
Current DNS Server: 203.0.113.1                # 当前正在使用的上游 DNS
       DNS Servers: 203.0.113.1                # 这张网卡配置的上游 DNS 列表
        DNS Domain: ~.                         # 路由域：~. 表示默认所有域名都走这张网卡查
```

输出里的 `DNS Domain: ~.` 由波浪号 `~`（表示路由域）和点号 `.`（表示根域）组成，意思是：只要没有专门指定走别的网卡，所有域名查询默认都通过这张网卡的上游 DNS 发出。

**2. `systemd-resolved` 的两层配置位置**

| 配置层级 | 在哪里设置 | 特点与生效范围 |
| :--- | :--- | :--- |
| **全局持久配置** | 主配置文件 `/etc/systemd/resolved.conf`，以及配置片段目录 `/etc/systemd/resolved.conf.d/*.conf` | 写在磁盘文件里，重启服务或重启虚拟机后仍然有效。这和 Lab4 学过的 `/etc/rsyslog.d/*.conf` 是同一种思路：新建一个独立的 `.conf` 小文件（也叫 drop-in 配置）就能补充或覆盖默认设置，删掉这个小文件就能恢复，不用改系统主配置文件 |
| **网卡运行时配置** | 默认由 DHCP / NetworkManager 自动分配；也可以用命令 `resolvectl dns <网卡名> <IP>` 临时指定 | 绑定在具体网卡上。当网卡带有 `~.` 时优先使用网卡的 DNS；但用 `resolvectl dns` 手动设置的值只保存在运行内存里，重启服务、重新联网或执行 `resolvectl revert <网卡名>` 后就会清除 |

基于这两层关系，本实验的 `setup.sh` 会同时写入全局配置文件和网卡运行时配置，保证故障稳定出现；到任务四修复时，则先用 `resolvectl dns` 在内存里临时换地址验证原因，确认无误后再删掉磁盘文件并执行 `resolvectl revert` 恢复默认状态。

### 2.3 `203.0.113.1` 保留地址、超时现象与退出码

网络标准（RFC 5737）把 `203.0.113.0/24`（TEST-NET-3）专门留给文档和教学示例使用，公网上没有正常的 DNS 服务器使用这个地址。拿 `203.0.113.1` 当作故障地址有两个原因：一是不会向外部无关服务器发测试包，二是能复现真实的**超时等待现象**：

- 如果连接本机一个没启动程序的端口，内核会立刻返回拒绝信号，命令马上报错 `Connection refused`。
- 但往不可达的 `203.0.113.1` 发 UDP DNS 查询包时，数据包在半路被直接丢弃，没有任何返回消息。本机解析器收不到明确拒绝，就会多次重发并等待，表现为终端停顿好几秒甚至十几秒后才报超时。

为了防止命令一直停在那里等，后面的操作里会用到两个常用的命令写法：

1. **`timeout 秒数 命令`**：给命令限制最长运行时间。比如 `timeout 10 resolvectl query ...` 表示最多等 10 秒；如果命令在 10 秒内结束了，就正常返回结果；如果满 10 秒还没结束，`timeout` 会终止它，并返回专门代表超时的退出码 **`124`**（本实验探针脚本里写的是 `timeout 8`，所以超时记录里经常看到 `rc=124`）。
2. **`echo "exit=$?"`**：在 Linux 终端里，每条命令运行完都会把结果状态码存在变量 `$?` 里——**`0` 代表成功，非 `0` 代表失败**（常见如 `1` 是一般失败，`2` 是域名无法解析，`6` 是 `curl` 解析不了主机名，`124` 是被 `timeout` 超时终止）。在命令后面紧跟 `echo "exit=$?"`，就能把退出码清楚地打印出来留作证据。

### 2.4 定时探针与日志采集流程

由于 `systemd-resolved` 默认不记录单次失败查询，`setup.sh` 会安装一个和 Lab4 `logrotate.timer` 同类的 systemd 定时器，整个日志流向如下：

```text
course-dns-probe.timer（定时器：每 30 秒触发一次）
   │
   ▼
course-dns-probe.service（每次执行 /usr/local/bin/course-dns-probe.sh）
   │  脚本内容：timeout 8 resolvectl query --type=A mirrors.tuna.tsinghua.edu.cn
   │
   ├──▶ 本地专用日志：追加写入 /var/log/course-dns.log
   │
   └──▶ 平台采集链路：用 logger -t course-dns-probe 写入系统日志
                                    │
                                    ▼
                             /var/log/syslog ──▶ Alloy 采集 ──▶ Loki 存储 ──▶ Grafana 查询与统计
```

探针写出的每一行日志都使用和 Lab3、Lab5 一样的 `键=值` 格式：

- 失败记录示例：`2026-12-10T14:20:05+08:00 status=FAIL domain=mirrors.tuna.tsinghua.edu.cn rc=124 detail=...`
- 正常记录示例：`2026-12-10T14:28:12+08:00 status=OK domain=mirrors.tuna.tsinghua.edu.cn detail=...`

---

## 三、实验准备与故障前基线

### 3.1 创建个人报告目录

**操作位置：Windows，课程仓库根目录的 Git Bash。**

把下面命令里的 `学号姓名` 换成自己的文件夹名称，依次执行：

```bash
cd 学号姓名
mkdir -p Lab12/imgs
cp ../homework/Lab12/Lab12.md Lab12/Lab12.md
```

- **命令作用**：进入自己的提交目录，新建 `Lab12/imgs` 截图目录，并把实验模板复制成个人报告 `Lab12/Lab12.md`。
- **选择原因**：仓库要求只修改自己的文件夹；复制出独立副本再填写，不会误改 `homework/Lab12/` 里的原文件。
- **预期输出**：三条命令成功运行后没有多余提示，自己的文件夹下出现 `Lab12/Lab12.md` 和空的 `Lab12/imgs/` 目录。

### 3.2 上传实验脚本并检查平台状态

修改 DNS 配置之前，请先在 VMware 中给虚拟机拍一个快照，万一配乱了可以随时恢复。

**操作位置：Ubuntu 虚拟机 SSH 终端。**

```bash
mkdir -p ~/Lab12
```

- **命令作用**：在当前用户主目录下创建 `~/Lab12` 文件夹。
- **选择原因**：单独存放本次实验的脚本，避免和前面实验留下的同名 `setup.sh`、`restore.sh` 混在一起。
- **预期输出**：无文字输出，`~/Lab12` 创建完成。

**操作位置：Windows，课程仓库根目录的 Git Bash。**

把 `用户名` 和 `虚拟机IP` 换成自己虚拟机的实际信息：

```bash
scp ./homework/Lab12/setup.sh ./homework/Lab12/restore.sh ./homework/Lab12/lablib.sh 用户名@虚拟机IP:~/Lab12/
```

- **命令作用**：通过 SSH 把本地仓库里的三个脚本一起传到虚拟机的 `~/Lab12/` 目录。
- **选择原因**：`setup.sh` 和 `restore.sh` 运行时都要读取同目录下的 `lablib.sh`，三个文件必须放在同一个目录里。
- **预期输出**：输入密码后，显示三个文件的传输进度均为 `100%`。

回到 **Ubuntu SSH 终端**，检查脚本是否齐全以及日志平台是否正常：

```bash
cd ~/Lab12
ls -1
```

- **命令作用**：进入 `~/Lab12` 目录，并按每行一个文件名的格式列出文件。
- **选择原因**：运行脚本前先确认目录进对了，而且三个文件都没漏传。
- **预期输出**：分三行显示 `lablib.sh`、`restore.sh`、`setup.sh`。

```bash
systemctl is-active systemd-resolved rsyslog alloy loki grafana-server
```

- **命令作用**：一次检查本地解析服务（`systemd-resolved`）和日志平台四个服务（`rsyslog`、`alloy`、`loki`、`grafana-server`）的运行状态。
- **选择原因**：本次实验既要改 DNS 解析配置，又要把探针日志送到 Grafana 查看；提前确认五个服务都在运行，免得做到一半发现日志采不上去。
- **预期输出**：连续输出五行 `active`。如果有哪一项不是 `active`，请先按 Lab5 的步骤启动并排错。

```bash
curl -sS http://127.0.0.1:3100/ready
```

- **命令作用**：访问本机 Loki 的 `/ready` 检查接口（`-sS` 隐藏进度条，只显示返回内容或错误）。
- **选择原因**：服务显示 `active` 只说明进程启动了，返回 `ready` 才说明 Loki 已经准备好接收和查询日志。
- **预期输出**：输出 `ready`。

### 3.3 记录故障前网络与 DNS 基线

运行 `setup.sh` 之前，先按 2.1 节和 2.2 节的顺序，把正常状态下的路由、解析配置和连通结果记下来。这份基线有两个作用：一是确认开始前网络本身是好的，后面的异常确实由实验脚本引起；二是任务四修好以后，拿来核对配置是否恢复如初。

**操作位置：Ubuntu SSH 终端。**

**第 1 步：查看默认路由与出口网卡**

```bash
ip route show default
```

- **命令作用**：查看系统路由表里的默认路由（`default`）记录。
- **选择原因**：确认虚拟机访问外网时走哪张网卡、经过哪个网关。后面的配置命令要用到这里的网卡名，默认网关 IP 也需要记入基线表。
- **预期输出**：输出类似 `default via 192.168.80.2 dev ens33 proto dhcp src 192.168.80.128 metric 100`。重点看两处：`via` 后面的地址（如 `192.168.80.2`）是**默认网关 IP**，`dev` 后面的名字（如 `ens33`）是**默认路由网卡名**。

**第 2 步：查看 `/etc/resolv.conf` 的链接指向与内容**

```bash
ls -l /etc/resolv.conf
cat /etc/resolv.conf
```

- **命令作用**：第一条看 `/etc/resolv.conf` 这个符号链接指向哪个文件；第二条看文件里写了什么。
- **选择原因**：核实当前系统处于 `systemd-resolved` 默认管理状态，且解析入口写的是本地转发地址 `127.0.0.53`。
- **预期输出**：`ls -l` 显示指向 `../run/systemd/resolve/stub-resolv.conf`；`cat` 输出里包含 `nameserver 127.0.0.53`。

**第 3 步：查看真正生效的上游 DNS 服务器**

```bash
resolvectl status
```

- **命令作用**：查看 `systemd-resolved` 里的全局配置和每张网卡的上游 DNS 地址。
- **选择原因**：`/etc/resolv.conf` 里只写了 `127.0.0.53`，只有用 `resolvectl status` 才能查出默认网卡当前真正使用的上游 DNS 是多少。
- **预期输出**：在默认网卡那一段（如 `Link 2 (ens33)`）下面能看到 `Current DNS Server` 和 `DNS Servers`（VMware NAT 模式下一般是 `.2` 结尾的网关地址或宿主机分配的 DNS）。请把这个地址记到实验记录 1 中。

**第 4 步：分别验证 IP 层连通性与正常域名解析**

```bash
ping -c 2 223.5.5.5
```

- **命令作用**：向公共 DNS 地址 `223.5.5.5` 发送 2 个 ICMP 测试包（`-c 2` 表示发 2 次就停）。
- **选择原因**：直接填数字 IP 不会走域名解析，用来单独确认“本机 → 网关 → 外网 IP”这条底层网络通路是通的。
- **预期输出**：收到 2 行 `64 bytes from 223.5.5.5 ...` 回复，最后统计显示 `0% packet loss`。

```bash
resolvectl query --type=A mirrors.tuna.tsinghua.edu.cn
```

- **命令作用**：通过 `systemd-resolved` 查询域名 `mirrors.tuna.tsinghua.edu.cn` 的 IPv4 地址（`--type=A` 表示只查 IPv4 的 A 记录）。
- **选择原因**：确认注入故障前域名解析本身是正常的，而且这里测试的域名和后面定时探针查的是同一个域名。
- **预期输出**：很快返回一行或多行 `mirrors.tuna.tsinghua.edu.cn: <IPv4地址> -- link: <网卡名>` 以及查询耗时，没有报错。

**实验记录 1：故障前基线**

| 检查项 | 本机实测值 |
| :--- | :--- |
| 默认路由网卡名（`dev` 后的名称） | `ens33`（`ip route show default` 输出：`default via 192.168.240.2 dev ens33 proto dhcp src 192.168.240.128 metric 100`） |
| 默认网关 IP（`via` 后的地址） | `192.168.240.2` |
| `/etc/resolv.conf` 链接目标与 `nameserver` 值 | 链接目标：`/etc/resolv.conf -> ../run/systemd/resolve/stub-resolv.conf`（`ls -l` 实测）；生效行：`nameserver 127.0.0.53`、`options edns0 trust-ad`、`search localdomain` |
| 故障前 `resolvectl status` 中默认网卡的正常 `DNS Servers` | `192.168.240.2`（`Link 2 (ens33)`：`Current DNS Server: 192.168.240.2`、`DNS Servers: 192.168.240.2`、`DNS Domain: localdomain`；Global 段只有 `Protocols: -LLMNR -mDNS -DNSOverTLS DNSSEC=no/unsupported` 与 `resolv.conf mode: stub`，没有 DNS Servers） |
| `ping -c 2 223.5.5.5` 丢包率与结果 | `2 packets transmitted, 2 received, 0% packet loss, time 1003ms`，两次回复 `64 bytes from 223.5.5.5: icmp_seq=1 ttl=128 time=26.6 ms`、`icmp_seq=2 ttl=128 time=20.3 ms`，`exit=0` |
| 故障前 `mirrors.tuna.tsinghua.edu.cn` 解析出的 IPv4 地址 | `101.6.15.130`（`resolvectl query --type=A mirrors.tuna.tsinghua.edu.cn` 输出 `bfdmirrors.s.tuna.tsinghua.edu.cn IN A 101.6.15.130 -- link: ens33`，`-- Information acquired via protocol DNS in 19.0ms.`，`exit=0`；同一次基线中 `getent hosts` 返回 `2402:f000:1:400::2 bfdmirrors.s.tuna.tsinghua.edu.cn mirrors.tuna.tsinghua.edu.cn`） |

> **基线时间**：以上基线检查于 `2026-12-16 12:09:56` 执行（`START` 记录为 12:09:58）；同时确认 `systemctl is-active systemd-resolved rsyslog alloy loki grafana-server` 五行均为 `active`，`curl -sS http://127.0.0.1:3100/ready` 返回 `ready`。

**问题 1**：`/etc/resolv.conf` 里的 `nameserver 127.0.0.53` 起什么作用？为什么排查上游 DNS 配置时不能只看 `/etc/resolv.conf`，而要用 `resolvectl status`？

> 答：`127.0.0.53` 是本机回环地址上由 `systemd-resolved` 监听的 **DNS stub（存根）解析器入口**。普通程序（`ping`、`curl`、`getent` 等）通过 glibc 读取 `/etc/resolv.conf` 后，把 DNS 查询统一发给 `127.0.0.53:53`；`systemd-resolved` 收到后先查本地缓存，未命中再按网卡/全局规则把查询转发给真正的上游递归 DNS 服务器（本次基线是 `192.168.240.2`）。也就是说，`/etc/resolv.conf` 只说明“本机程序把问题交给了谁（本地 stub）”，并不说明“stub 把问题转给了哪个上游”。而且 `/etc/resolv.conf` 是指向 `/run/systemd/resolve/stub-resolv.conf` 的符号链接，由 systemd-resolved 动态生成，内容始终固定为 `nameserver 127.0.0.53`：本实验中 `setup.sh` 把全局 drop-in 与网卡 `ens33` 的上游 DNS 都改成了 `203.0.113.1`，`/etc/resolv.conf` 仍然一字未变（故障前后 `cat` 都只有 `nameserver 127.0.0.53`）。所以排查上游 DNS 必须用 `resolvectl status` 查看 Global 段和每张网卡（如 `Link 2 (ens33)`）下当前生效的 `Current DNS Server`/`DNS Servers`/`DNS Domain`，本次正是靠它才看到上游从 `192.168.240.2` 变成了 `203.0.113.1`（`DNS Domain: ~.`）。只看 `/etc/resolv.conf` 会把故障误判为“配置没有变化、解析器设置正常”。

**阶段小结**：基线检查说明虚拟机当前的路由转发和域名解析都正常。接下来进入任务一，运行 `setup.sh` 制造 DNS 故障，并通过分层测试看看哪些测试还通、哪些测试会失败。

---

## 四、任务一：注入 DNS 故障并分层复现现象

### 4.1 记录时间起点并运行 `setup.sh`

**操作位置：Ubuntu SSH 终端。**

```bash
START="$(date '+%F %T')"
echo "$START"
```

- **命令作用**：把当前系统时间（格式如 `2026-12-10 14:20:00`）存进变量 `START`，并打印在终端上。
- **选择原因**：后面用 `journalctl --since "$START"` 查日志时，只看这个时间点之后的新记录，避免和以前的旧日志混在一起。请把这个时间填进实验记录 2 第一行（如果中途断开 SSH 重连导致变量清空，重新执行 `START="刚才记下的时间"` 即可）。
- **预期输出**：输出一行当前日期和时间。

```bash
cd ~/Lab12
sudo bash setup.sh
```

- **命令作用**：以管理员权限运行 `setup.sh`，把全局和默认网卡的上游 DNS 都指向不可达地址 `203.0.113.1`，同时启动每 30 秒运行一次的定时探针 `course-dns-probe.timer`。
- **选择原因**：修改 `/etc/systemd/` 下的配置、安装系统服务和改网卡 DNS 都需要 `sudo` 权限；脚本在修改前会自动备份原配置。
- **预期输出**：先打印 `[Lab12]` 提示信息和当前网卡的 `resolvectl status`（能看到 `203.0.113.1`），等待约 8 秒（首次探测超时时间）后打印出第一条 `status=FAIL` 的探针日志。

### 4.2 核对解析器配置变化

脚本运行完后，依次查看三处信息，核对 2.2 节讲过的两层配置发生了什么变化：

```bash
cat /etc/systemd/resolved.conf.d/99-course-bad-dns.conf
```

- **命令作用**：查看 `setup.sh` 新写入的全局配置片段文件。
- **选择原因**：确认磁盘文件里把 `DNS=` 设成了 `203.0.113.1`，并且把备用项 `FallbackDNS=` 留空了，防止主 DNS 不通时系统自动切去备用 DNS。
- **预期输出**：显示 `[Resolve]`、`DNS=203.0.113.1` 和 `FallbackDNS=` 三行内容。

```bash
resolvectl status
```

- **命令作用**：查看当前正在生效的全局与网卡 DNS 状态。
- **选择原因**：和 3.3 节的基线对比，确认默认网卡的上游 DNS 已经变成 `203.0.113.1`，并且带有 `DNS Domain: ~.`。
- **预期输出**：Global 段和默认网卡段里的 `DNS Servers` 都显示为 `203.0.113.1`，网卡段包含 `DNS Domain: ~.`。

```bash
cat /etc/resolv.conf
```

- **命令作用**：再次查看 `/etc/resolv.conf` 文件内容。
- **选择原因**：和故障前对比，验证就算后台上游 DNS 已经改成了不可达地址，`/etc/resolv.conf` 本身也不会变化。
- **预期输出**：依然是 `nameserver 127.0.0.53`，与故障前一样。

### 4.3 分层对照测试：锁定故障所在层次

下面按 **IP 层 → 域名解析层 → 应用层** 的顺序依次测试，注意观察每条命令的输出文字和最后打印的 `exit=` 退出码（参考 2.3 节说明）。

**第一层：测试 IP 层连通性（不经过 DNS）**

```bash
ping -c 2 223.5.5.5
```

- **命令作用**：直接向 IP 地址 `223.5.5.5` 发送 2 个 ICMP 测试包。
- **选择原因**：验证注入故障后，底层网卡、默认路由和外部 IP 通信并没有断，排除“整机断网”的可能。
- **预期输出**：依然正常收到 2 次回复，`0% packet loss`。

**第二层：测试域名解析层（三个命令互相印证）**

```bash
timeout 10 resolvectl query --type=A mirrors.tuna.tsinghua.edu.cn; echo "exit=$?"
```

- **命令作用**：通过 `systemd-resolved` 查询目标域名的 A 记录，最多等 10 秒，随后打印退出码。
- **选择原因**：直接测试 `systemd-resolved` 去查 `203.0.113.1` 的结果；加上 `timeout 10` 避免等待太久。
- **预期输出**：等待几秒到 10 秒后报错（如 `resolve call failed: Query timed out`）或被超时终止，最后输出非 0 退出码（`exit=1` 或 `exit=124`）。

```bash
timeout 10 getent hosts mirrors.tuna.tsinghua.edu.cn; echo "exit=$?"
```

- **命令作用**：通过系统标准解析接口（先查 `/etc/hosts`、再查 DNS）解析该域名，限时 10 秒并打印退出码。
- **选择原因**：验证普通系统程序走的标准解析路径同样失败，同时确认 `/etc/hosts` 里没有写死这个域名的静态记录。
- **预期输出**：没有返回 IP 地址，最后输出非 0 退出码（常见为 `exit=2` 或 `exit=124`）。

```bash
ping -c 2 mirrors.tuna.tsinghua.edu.cn; echo "exit=$?"
```

- **命令作用**：把 `ping` 的目标从数字 IP 换成域名，并打印退出码。
- **选择原因**：和第一层 `ping -c 2 223.5.5.5` 直接对比——同一个工具，填 IP 能通、填域名失败，说明问题出在发包之前的“域名转 IP”这一步。
- **预期输出**：提示 `Temporary failure in name resolution` 或 `Name or service not known`，退出码非 0（常见为 `exit=2`）。

**第三层：测试应用层 HTTP 访问（填域名与填 IP 对比）**

```bash
timeout 10 curl -I http://mirrors.tuna.tsinghua.edu.cn; echo "exit=$?"
```

- **命令作用**：用 `curl` 按域名请求网页响应头（`-I` 只取响应头，不下载网页正文），限时 10 秒并打印退出码。
- **选择原因**：观察业务程序通过域名访问网站时的具体报错。
- **预期输出**：无法建立连接，报错 `curl: (6) Could not resolve host: mirrors.tuna.tsinghua.edu.cn`（或满 10 秒超时），输出 `exit=6` 或 `exit=124`。

```bash
timeout 10 curl -I http://223.5.5.5; echo "exit=$?"
```

- **命令作用**：用 `curl` 直接请求 IP 地址 `223.5.5.5` 的 HTTP 响应头，并打印退出码。
- **选择原因**：和上一条命令对比，验证只要跳过域名解析直接给 IP，`curl` 就能正常进入后面的 TCP 连接和 HTTP 请求阶段。
- **预期输出**：**不再报 `Could not resolve host`（退出码不再是 `6`）**，通常会直接返回 `HTTP/1.1 301`、`302`、`403` 等 HTTP 状态行。

**实验记录 2：故障分层现象对照**

| 测试项 | 执行命令 | 实测关键输出与 `exit=` 退出码 | 这一步说明的结论 |
| :--- | :--- | :--- | :--- |
| 实验起点 | `echo "$START"` | `START=2026-12-16 12:09:58`（随后执行 `cd ~/Lab12 && sudo bash setup.sh`；首条探针记录时间为 `12:10:10`） | 记录本次故障实验的开始时间，早于 setup.sh 生效和首次探测 |
| 配置核对 | `resolvectl status` | Global 段：`Current DNS Server: 203.0.113.1`、`DNS Servers: 203.0.113.1`；`Link 2 (ens33)`：`Current DNS Server: 203.0.113.1`、`DNS Servers: 203.0.113.1`、`DNS Domain: ~.`；drop-in 文件为 `[Resolve]`、`DNS=203.0.113.1`、`FallbackDNS=`；`/etc/resolv.conf` 仍为 `nameserver 127.0.0.53`（setup.sh 返回 rc 正常，首条探针 `2026-12-16T12:10:10+08:00 status=FAIL ... rc=124 detail=`） | 确认当前上游 DNS 已从 `192.168.240.2` 变成 `203.0.113.1` 且备用 DNS 被清空，而 `/etc/resolv.conf` 不随上游变化 |
| IP 连通层 | `ping -c 2 223.5.5.5` | `PING 223.5.5.5 (223.5.5.5) 56(84) bytes of data.` 两行 `64 bytes from 223.5.5.5: icmp_seq=1 ttl=128 time=20.3 ms`、`icmp_seq=2 ttl=128 time=30.2 ms`；`2 packets transmitted, 2 received, 0% packet loss, time 1004ms`；`exit=0` | 底层网卡、默认路由与外部 IP 转发正常，排除“整机断网” |
| 解析层 1 | `timeout 10 resolvectl query --type=A mirrors.tuna.tsinghua.edu.cn; echo "exit=$?"` | 10 秒内没有任何输出（无 A 记录、无报错文字即被 timeout 终止），`exit=124` | `systemd-resolved` 向上游 `203.0.113.1` 的查询得不到应答，卡在等待重试 |
| 解析层 2 | `timeout 10 getent hosts mirrors.tuna.tsinghua.edu.cn; echo "exit=$?"` | 10 秒内无任何输出，`exit=124`（另查 `grep -n tuna /etc/hosts` 无匹配，exit=1） | 系统标准解析接口（glibc → 127.0.0.53 → systemd-resolved）同样失败，且不是 `/etc/hosts` 静态记录导致 |
| 应用层 1 | `timeout 10 curl -I http://mirrors.tuna.tsinghua.edu.cn; echo "exit=$?"` | 10 秒内无输出（连接尚未建立即被 timeout 终止，只有进度条残影），`exit=124`（补测 `timeout 15 ping -c 2 mirrors.tuna.tsinghua.edu.cn` 同样无回复，`exit=124`） | `curl` 填域名时连 DNS 解析阶段都没通过，无法进入 TCP/HTTP 阶段 |
| 应用层 2 | `timeout 10 curl -I http://223.5.5.5; echo "exit=$?"` | `HTTP/1.1 404 Not Found`、`Content-Type: text/plain; charset=utf-8`、`X-Content-Type-Options: nosniff`、`Date: Wed, 16 Dec 2026 04:11:05 GMT`、`Content-Length: 1`，`exit=0` | 直接填 IP 跳过了 DNS，收到 HTTP 响应（404 来自该 IP 的 80 端口本身），说明“IP 通、域名不通”，故障锁定在 DNS 解析层 |

> **实测补记**：分层测试于 `12:11:00` 前后执行（`curl http://223.5.5.5` 响应头 `Date` 为 04:11:05 GMT）。`resolvectl query`、`getent hosts`、`ping 域名`、`curl 域名` 四条命令都是“卡到限时结束、没有任何输出”，退出码统一为 `124`；而不是 `resolve call failed: Query timed out`（exit=1）或 `Temporary failure in name resolution`（exit=2），原因是 `timeout` 在 10/15 秒时就先终止了仍在等待上游重试的命令。`curl` 填 IP 时退出码是 `0` 而不是 `6`（`Could not resolve host`），与填域名的 `124` 形成对照。

**截图 1：DNS 故障状态与分层对照证据。** 在一张图里包含故障状态下的 `resolvectl status`（能看清 `203.0.113.1`）、IP `ping` 成功输出，以及 `resolvectl query` / `getent hosts` 解析失败输出（可以把几段终端输出拼成一张图）。

![故障状态下的解析器配置与分层测试](imgs/lab12-dns-fault.png)

**阶段小结**：任务一用手动命令确认了“IP 通、域名不通”。但平时管理服务器时，不可能一直人工输入命令测试，还要靠服务日志和后台定时探针把故障过程记下来。下面进入任务二，看看本机日志里记录了什么。

---

## 五、任务二：检查本机服务状态、定时探针与本地日志

### 5.1 检查 `systemd-resolved` 服务状态与默认日志

**操作位置：Ubuntu SSH 终端。**

```bash
systemctl status systemd-resolved --no-pager
```

- **命令作用**：查看 `systemd-resolved` 当前的运行状态（`--no-pager` 表示直接把内容全部印在屏幕上，不进入分页模式）。
- **选择原因**：先排除“解析失败是因为 `systemd-resolved` 服务自己停掉了”这种可能。
- **预期输出**：显示 `Active: active (running)`。这说明**服务进程在运行，不代表域名解析功能正常**——服务本身还在正常监听，问题出在它转发查询的上游地址没有响应。

```bash
sudo journalctl -b -u systemd-resolved --since "$START" -o short-iso --no-pager
```

- **命令作用**：查看本次开机以来（`-b`）、`START` 时间之后，`systemd-resolved` 写入 journal 的日志，并用带日期和时区的 `short-iso` 格式显示。
- **选择原因**：看看只靠系统解析服务自带的默认日志，能不能查到刚才任务一里那几次解析失败。
- **预期输出**：一般只能看到 `setup.sh` 重启服务时的 `Started Network Name Resolution` 等状态信息，**看不到每次查询 `mirrors.tuna.tsinghua.edu.cn` 失败的记录**。这就验证了 2.4 节讲到的原因：需要专门的定时探针来持续记录 DNS 可用状态。

### 5.2 检查定时探针的调度状态与运行日志

```bash
systemctl status course-dns-probe.timer --no-pager
```

- **命令作用**：查看定时器 `course-dns-probe.timer` 的当前状态。
- **选择原因**：确认定时器已经正常开启，正在按周期等待下次触发。
- **预期输出**：显示 `Active: active (waiting)`，`Trigger:` 行标明了下一次运行时间。

```bash
systemctl list-timers course-dns-probe.timer --no-pager
```

- **命令作用**：以表格列出这个定时器的下次触发时间（`NEXT`）、剩余等待时间（`LEFT`）、上次触发时间（`LAST`）和它触发的服务名（`ACTIVATES`）。
- **选择原因**：清楚地核对 30 秒一次的定时规则正在正常倒计时。
- **预期输出**：`LEFT` 列小于 30 秒，`ACTIVATES` 列显示 `course-dns-probe.service`。

```bash
sudo journalctl -b -u course-dns-probe.service --since "$START" -o short-iso --no-pager
```

- **命令作用**：查看探测服务 `course-dns-probe.service` 从 `START` 开始的运行日志。
- **选择原因**：确认定时器每次到时间后，探测脚本都真正执行完毕了。
- **预期输出**：看到多组间隔约 30 秒的 `Starting Course DNS probe...` 和 `Finished Course DNS probe...`（如果离运行 `setup.sh` 还不到 30 秒、只有一组记录，等 30 秒后再查一次，保证至少有两次探测记录）。

### 5.3 对照两处本机日志：专用日志文件与 `syslog`

按照 2.4 节的流程图，探针每次运行完都会同时写本地专用文件和系统 `syslog`，下面分别查看：

```bash
sudo tail -n 10 /var/log/course-dns.log
```

- **命令作用**：查看本地探针日志文件 `/var/log/course-dns.log` 的最后 10 行。
- **选择原因**：查看探针在本地文件里记下的连续失败记录。
- **预期输出**：看到多条每隔约 30 秒出现的 `status=FAIL` 记录。

```bash
sudo grep -F 'course-dns-probe' /var/log/syslog | tail -n 10
```

- **命令作用**：在 `/var/log/syslog` 中按普通字符串（`-F`）查找带 `course-dns-probe` 标签的行，取最后 10 条。
- **选择原因**：Lab5 里的 Alloy 采集的是 `/var/log/syslog`（不采集 `/var/log/course-dns.log`）。去 Grafana 查询前先看一眼本机 `syslog` 有没有写进去，后面万一网页查不到，就能分清是本地没写还是采集没跟上。
- **预期输出**：输出与 `/var/log/course-dns.log` 时间和 `rc` 完全对应的 `syslog` 记录。

一条失败记录里各部分的含义如下（**仅作格式说明，不要照抄示例时间**）：

```text
2026-12-10T14:20:05+08:00 status=FAIL domain=mirrors.tuna.tsinghua.edu.cn rc=124 detail=mirrors.tuna.tsinghua.edu.cn: resolve call failed: ...
```

| 字段 | 含义 |
| :--- | :--- |
| `2026-12-10T14:20:05+08:00` | 探针写下这条记录时的本机时间（带 `+08:00` 时区） |
| `status=FAIL` | 探测结果：`FAIL` 表示失败，正常时是 `OK` |
| `domain=mirrors.tuna.tsinghua.edu.cn` | 本次探测查询的域名 |
| `rc=124`（或 `rc=1`） | 探测命令的退出码：`124` 代表满 8 秒被 `timeout` 超时终止，`1` 代表 `resolvectl` 在 8 秒内返回了失败 |
| `detail=...` | 具体的错误提示信息 |

**实验记录 3：本机状态与日志证据**

| 检查项 | 本机实测值 |
| :--- | :--- |
| `systemd-resolved` 运行状态 | `Active: active (running) since Wed 2026-12-16 12:10:04 CST; 1min 0s ago`（12:11:04 查询），`Main PID: 53878 (systemd-resolve)`，`Status: "Processing requests..."`，Memory 2.8M (peak 3.3M)，CPU 713ms——服务进程本身运行正常 |
| `systemd-resolved` 默认 journal 里有没有逐条记录查询失败 | **没有**。`sudo journalctl -b -u systemd-resolved --since "2026-12-16 12:09:58" -o short-iso --no-pager` 只记录到 setup.sh 引起的启停与配置变化：12:10:03 `Stopping systemd-resolved.service...`、12:10:04 `Stopped` / `Starting` / `Positive Trust Anchors: ...` / `Started Network Name Resolution.`，12:10:05 `systemd-resolved[53878]: ens33: Bus client set DNS server list to: 203.0.113.1`、`ens33: Bus client set search domain list to: ~.`、`Flushed all caches.`，以及 12:10:35 `Using degraded feature set UDP instead of UDP+EDNS0 for DNS server 203.0.113.1.`、12:10:45 `Using degraded feature set TCP instead of UDP for DNS server 203.0.113.1.`。全程没有任何一条提到 `mirrors.tuna.tsinghua.edu.cn` 或单次查询失败——默认日志级别不记录逐条失败查询 |
| `course-dns-probe.timer` 的状态与 `NEXT` 时间 | `Active: active (waiting) since Wed 2026-12-16 12:10:10 CST; 56s ago`，`Trigger: Wed 2026-12-16 12:11:11 CST; 5s left`，`Triggers: ● course-dns-probe.service`；`systemctl list-timers course-dns-probe.timer --no-pager`：`NEXT=Wed 2026-12-16 12:11:11 CST`、`LEFT=4s`、`LAST=Wed 2026-12-16 12:10:41 CST`、`PASSED=25s ago`、`UNIT=course-dns-probe.timer`、`ACTIVATES=course-dns-probe.service`；`journalctl -b -u course-dns-probe.service --since "$START"` 可见 `12:10:10 Starting → 12:10:18 Finished`、`12:10:41 Starting → 12:10:49 Finished` 两组间隔 31 秒的完整运行记录 |
| `/var/log/course-dns.log` 中至少两条连续 `FAIL` 的时间与 `rc` 值 | `2026-12-16T12:10:10+08:00 status=FAIL domain=mirrors.tuna.tsinghua.edu.cn rc=124 detail=` 与 `2026-12-16T12:10:41+08:00 status=FAIL ... rc=124 detail=`、`2026-12-16T12:11:12+08:00 ... rc=124`；此后每 30～31 秒一条，时间依次为 12:10:10、12:10:41、12:11:12、12:11:43、12:12:14、12:12:45、12:13:16、12:13:47、12:14:18、12:14:49、12:15:20、12:15:51、12:16:22、12:16:53、12:17:24，共 **15 条连续 `status=FAIL`，`rc` 全部为 124**，`detail=` 均为空 |
| `/var/log/syslog` 中查到的一条 `course-dns-probe` 完整原文 | `2026-12-16T12:10:49.329428+08:00 msy-VMware-Virtual-Platform course-dns-probe: status=FAIL domain=mirrors.tuna.tsinghua.edu.cn rc=124 detail=`（与探针文件 12:10:41 那一条对应，时间相差约 8 秒：探针写文件用开始时刻 `date -Is`，写 syslog 在 `timeout 8` 结束之后）。同一周期 syslog 里还有 systemd 的 `12:10:41.091556 Starting course-dns-probe.service...`、`12:10:49.337511 Deactivated successfully.`、`12:10:49.349621 Finished` 等行；另需注意 syslog 中还有 `loki[1455]` 自己写入的查询日志也含 `course-dns-probe` 字样，`grep -F 'course-dns-probe'` 会把它们一起列出，不是探针记录 |

**问题 2**：为什么把上游 DNS 设成 `203.0.113.1` 会表现为“等待几秒后超时”，而不是立刻报 `Connection refused`？结合 5.1 和 5.3 节看到的现象，说明为什么平时运维不能只看 `systemd-resolved` 是 `active` 就认为 DNS 没问题。

> 答：`203.0.113.1` 属于 RFC 5737 的 `203.0.113.0/24`（TEST-NET-3）文档保留网段，公网和本实验局域网里都没有这台主机，也没有 DNS 服务器监听它。DNS 查询走的是 **UDP 53 端口**：与连接本机未监听端口不同（本机协议栈会立刻回 ICMP port unreachable / TCP RST，命令马上得到 `Connection refused`），发往 `203.0.113.1:53` 的 UDP 包在路由转发途中被静默丢弃，既没有响应也没有差错报文返回；`systemd-resolved` 收不到任何应答，只能按内部策略等待并重发（先是 EDNS0 超时，再降级重试），所以表现为“停顿几秒到十几秒后超时”。本次实测正好看到这一过程：`systemd-resolved` 在 12:10:35 记录 `Using degraded feature set UDP instead of UDP+EDNS0 for DNS server 203.0.113.1.`，12:10:45 又记录 `Using degraded feature set TCP instead of UDP for DNS server 203.0.113.1.`；探针脚本用 `timeout 8` 限制，`timeout 8 resolvectl query ...` 8 秒到点被终止，返回 `rc=124` 且没有任何输出（`detail=` 为空），15 条 `FAIL` 全部是 `rc=124` 而不是 `rc=1`；手动 `timeout 10 resolvectl query`、`getent hosts`、`ping/curl 域名` 也都在限时内无输出、`exit=124`。
>
> 不能只看 `systemd-resolved` 是 `active` 的原因：`Active: active (running)` 只说明这个守护进程在运行并监听 `127.0.0.53:53`，不表示它转发给上游的查询能成功——本次故障期间它一直 `active (running) since 12:10:04`，`Status: "Processing requests..."`，但所有域名解析都在超时。而且 5.1 节查到的默认 journal 里只有服务启停、`Bus client set DNS server list to: 203.0.113.1`、`Flushed all caches.` 和 `Using degraded feature set...` 这些配置/状态变化，**没有任何一条记录写明某个域名查询失败**；如果只看服务状态和默认日志，DNS 已经断了也发现不了。5.3 节说明真正能反映可用性的是定时探针：它每 30 秒执行一次并写出结构化的 `status=FAIL ... rc=124` 到 `/var/log/course-dns.log` 和 syslog（进而进入 Loki），从 12:10:10 起连续 15 条失败清晰记录了故障起止时间与恢复时刻。因此运维判断 DNS 是否正常，必须依靠“主动探测 + 结构化日志 + 告警”这类可用性视角，而不能以进程 `active` 作为正常依据。

**阶段小结**：本机 `/var/log/syslog` 里已经有了连续的失败日志。如果管理很多台机器，一般不会一台台登录上去翻文件，而是在集中日志平台里统一查询和统计。下面进入任务三，到 Grafana 里查看这些记录。

---

## 六、任务三：在集中日志平台查询故障并统计次数

### 6.1 在 Grafana Explore 中查询探针日志

**操作位置：Windows 宿主机浏览器。**

打开浏览器访问 `http://虚拟机IP:3000` 登录 Grafana，点击左侧 **Explore**，顶部数据源选 **Loki**，查询框右上角切到 **Code** 模式，页面右上角时间范围选 **Last 15 minutes**。

先查询全部探针日志（点击 **Run query**）：

```logql
{job="syslog"} |= "course-dns-probe"
```

再加一个条件，只筛选失败记录：

```logql
{job="syslog"} |= "course-dns-probe" |= "status=FAIL"
```

每部分的作用和 Lab5 里学过的一样：

- `{job="syslog"}`：选出 Alloy 从 `/var/log/syslog` 采集上来的日志流；
- `|= "course-dns-probe"`：只保留包含探针标签的行；
- `|= "status=FAIL"`：再进一步只保留失败的记录。

在下方结果里点开任意一条日志前面的箭头，查看它的标签（`job="syslog"`、`filename="/var/log/syslog"`、`host="<你的主机名>"`），并核对正文内容和 5.3 节本机查到的一致。

### 6.2 用 5 分钟时间窗口统计失败次数

除了看原始日志行，还可以照 Lab6 的做法，把失败日志画成数量变化曲线，方便以后设监控告警。在同一个 Explore 查询框中输入：

```logql
sum(count_over_time({job="syslog"} |= "course-dns-probe" |= "status=FAIL" [5m]))
```

在查询框下方的 **Options** 里确认 **Query type** 是 **Range**，点击 **Run query** 查看曲线：

- `count_over_time(... [5m])` 统计图上每个时间点往前 **5 分钟**内一共出现了多少条 `status=FAIL` 日志；
- `sum(...)` 把结果加总成一条曲线。
- 因为探针每 30 秒执行一次（1 分钟约 2 次），故障持续满 5 分钟后，曲线数值会升到 **10 左右**（如果故障刚开始两三分钟，读数在 4～6 也是正常的，按实际读数记录即可）。实际监控时，只要设一条“过去 5 分钟失败达到 3 次就发告警”的规则，就能很快发现 DNS 异常。

**实验记录 4：集中平台核对结果**

| 项目 | 实际结果 |
| :--- | :--- |
| Grafana 选择的时间范围 | `2026-12-16 12:09:00` ～ `2026-12-16 12:20:00`（+08:00），覆盖注入故障（12:09:58）、首条 `FAIL`（12:10:10）、首条 `OK`（12:17:44）及之后几分钟的窗口 |
| 筛选失败记录用的完整 LogQL | 模板写法：`{job="syslog"} |= "course-dns-probe" |= "status=FAIL"`；实际取数使用在其后追加 `!= "loki["` 的写法：`{job="syslog"} |= "course-dns-probe" |= "status=FAIL" != "loki["`（等价于 `{job="syslog"} |= "course-dns-probe: status=FAIL" != "loki["`），5 分钟计数为 `sum(count_over_time({job="syslog"} |= "course-dns-probe" |= "status=FAIL" != "loki[" [5m]))`。追加过滤的原因：Loki 会把每次查询语句本身也通过 rsyslog 写进 `/var/log/syslog`，`loki[1455]` 这些行的 `query="..."` 里同时含有 `course-dns-probe` 和 `status=FAIL`，原样写法刷新几次后会把 Loki 自己的日志也计入（实测 12:16:00 原样写法读到 90，而探针每 30 秒才 1 条）；`!= "loki["` 排除掉所有 `loki[` 行后读数与 30 秒周期吻合 |
| 展开日志看到的 `job`、`filename`、`host` 标签值 | `job="syslog"`、`filename="/var/log/syslog"`、`host="msy-VMware-Virtual-Platform"`；同一条日志流还有 `service_name="syslog"`、`detected_level="unknown"`；正文中的主机名同为 `msy-VMware-Virtual-Platform` |
| Grafana 中查到的一条失败日志完整原文 | `2026-12-16T12:16:30.295136+08:00 msy-VMware-Virtual-Platform course-dns-probe: status=FAIL domain=mirrors.tuna.tsinghua.edu.cn rc=124 detail=`（Loki 入库/采集时间 `2026-12-16 12:16:30.529`）。该时间窗内 `{job="syslog"} |= "course-dns-probe" != "loki["` 共 16 条探针记录：15 条 `status=FAIL`（12:10:18.367913 起至 12:17:32.239872，正文时间，为本地文件时间加约 8 秒）和 1 条 `status=OK`（12:17:44.784561），与本机 `/var/log/course-dns.log` 的 16 条（12:10:10–12:17:24 的 15 条 FAIL + 12:17:44 的 1 条 OK）逐条对应 |
| `count_over_time(... [5m])` 曲线最新点的读数与对应时间 | 使用上面的 `!= "loki["` 干净写法（步长 30 s，纵轴为“过去 5 分钟 FAIL 条数”）：`12:10:30=1`、`12:11:00=2`、`12:11:30=3`、`12:12:00=4`、`12:12:30=5`、`12:13:00=6`、`12:13:30=7`、`12:14:00=8`、`12:14:30=9`、`12:15:00=10`、`12:15:30=10`、`12:16:00=10`、`12:16:30=9`、`12:17:00=9`、`12:17:30=9`、`12:18:00=9`、`12:18:30=8`、`12:19:00=7`、`12:19:30=6`、`12:20:00=5`。峰值 **10**（对应时间 12:15:00–12:16:00 的三个点，正好是 30 秒一条 × 5 分钟 = 10 条，与 12:10:10–12:17:24 共 15 条 FAIL 的实测一致）；`12:17:44` 探针恢复 `status=OK` 后不再新增 FAIL，曲线随 5 分钟窗口滑动逐步回落，窗口内最新点 `12:20:00` 的读数为 **5**（对应 `status=OK` 的 5 分钟计数自 12:18:00 起恒为 1） |

> **实测补记**：模板原样 LogQL 首次执行（12:11:07 左右）时读数还正常（12:10:30=1、12:11:00=2）；但 Loki 的查询动作本身被记入 syslog，反复查询后 `loki[1455]` 的 `level=info ... query="{job=\"syslog\"} |= \"course-dns-probe\" ..."` 行也满足 `|= "course-dns-probe"` 与 `|= "status=FAIL"`，读数便出现“每次查询台阶式跳升”（12:11:30=11、12:12:00=20、…、12:16:00=90）。这不是探针失败次数真的增加，而是**查询日志被自身匹配**；报告与截图中的曲线均采用排除 `loki[` 之后的干净读数，并与 `/var/log/course-dns.log` 的文件计数（15 条 FAIL、1 条 OK）及每 30 秒的定时器周期核对一致。这一现象也提示：做日志自监控时，要对采集/查询组件自身写入的日志做排除或单独分流。

**截图 2：本机探针日志与集中平台查询证据。** 在一张图里包含本机 `/var/log/course-dns.log` 的连续 `FAIL` 记录、`course-dns-probe.timer` 状态，以及 Grafana Explore 查询 `course-dns-probe` 日志或统计曲线的画面（可以把终端和浏览器拼成一张图，保证看清查询语句、时间范围和结果）。

![探针日志、定时器状态与 Loki 查询结果](imgs/lab12-probe-logs.png)

**阶段小结**：到这里已经拿齐了三项证据——IP 层是通的、上游 DNS 被改成了无响应的 `203.0.113.1`、平台里持续收到探针的 `FAIL` 日志。原因确定后，下面进入任务四进行修复：**先在内存里临时换一个可用 DNS 验证原因，确认恢复后再删掉错误配置文件还原默认设置，最后看探针日志变回 `OK`**。

---

## 七、任务四：临时验证、持久修复与恢复确认

### 7.1 第一步（临时验证）：在运行时切换可用上游 DNS

在直接删改磁盘配置文件之前，稳妥的做法是先用一条不改文件、随时能撤销的命令验证刚才的判断：如果只把运行中的上游 DNS 换成可用地址就能立刻解析，就说明问题确实只出在上游 DNS 地址上。

**操作位置：Ubuntu SSH 终端。**

```bash
IFACE="$(ip route show default | awk '{print $5; exit}')"
echo "$IFACE"
```

- **命令作用**：从默认路由输出里取出第 5 列（也就是 `dev` 后面的网卡名）存进变量 `IFACE`，并打印出来确认。
- **选择原因**：不同虚拟机的网卡名可能不一样（比如 `ens33`、`enp0s3`），用命令自动提取不容易填错。
- **预期输出**：输出一行网卡名（和实验记录 1 里的默认路由网卡名一致）。

```bash
sudo resolvectl dns "$IFACE" 223.5.5.5
sudo resolvectl domain "$IFACE" '~.'
sudo resolvectl flush-caches
```

- **命令作用**：第一行把网卡 `$IFACE` 当前使用的上游 DNS 临时改成 `223.5.5.5`；第二行保持所有默认域名都走这张网卡查（`~.`）；第三行清空本地 DNS 缓存。
- **选择原因**：这三条命令只改 `systemd-resolved` 内存里的运行状态，不动 `/etc/systemd/resolved.conf.d/` 下的配置文件；清空缓存是为了避免刚才缓存的失败结果影响接下来的测试。
- **预期输出**：三条命令运行成功后都没有额外文字输出。

```bash
resolvectl query --type=A mirrors.tuna.tsinghua.edu.cn
```

- **命令作用**：马上再查一次目标域名的 A 记录。
- **选择原因**：验证把上游 DNS 从 `203.0.113.1` 换成 `223.5.5.5` 之后，域名解析能不能立刻恢复。
- **预期输出**：不再超时等待，马上返回 `mirrors.tuna.tsinghua.edu.cn` 的 IPv4 地址和耗时。

### 7.2 第二步（持久修复）：删掉错误配置并还原默认状态

7.1 节验证了判断是准确的，但现在还不算真正修完：磁盘上的 `/etc/systemd/resolved.conf.d/99-course-bad-dns.conf` 文件还在，而且网卡也被临时固定成了 `223.5.5.5`，不是原来 DHCP 自动分配的状态。一旦重启服务或重启虚拟机，错误配置又会重新生效。下面执行持久修复：

```bash
FIX_START="$(date '+%F %T')"
echo "$FIX_START"
```

- **命令作用**：把开始持久修复的时间存进变量 `FIX_START` 并打印出来。
- **选择原因**：记下“故障阶段”和“恢复阶段”的分界时间，方便后面核对日志和填时间线。
- **预期输出**：输出一行当前日期和时间。

```bash
sudo rm -f /etc/systemd/resolved.conf.d/99-course-bad-dns.conf
```

- **命令作用**：删除 `setup.sh` 写入的全局配置片段文件 `99-course-bad-dns.conf`。
- **选择原因**：清掉磁盘上写死的 `DNS=203.0.113.1` 和空的 `FallbackDNS=`，防止重启后故障再回来。
- **预期输出**：无文字输出，文件被删除。

```bash
sudo resolvectl revert "$IFACE"
```

- **命令作用**：撤销刚才用 `resolvectl dns` 和 `resolvectl domain` 在网卡 `$IFACE` 上手动设置的临时参数（`revert` 表示还原）。
- **选择原因**：让网卡重新回到 DHCP / NetworkManager 自动管理的状态，恢复使用虚拟机原本自动获取的默认 DNS。
- **预期输出**：无文字输出。

```bash
sudo systemctl restart systemd-resolved
sudo resolvectl flush-caches
```

- **命令作用**：重启 `systemd-resolved` 重新读取磁盘配置，然后清空本地 DNS 缓存。
- **选择原因**：验证在没有任何临时手动设置的情况下，只靠系统默认配置重启服务后能不能正常工作，同时保证后面的测试不读旧缓存。
- **预期输出**：两条命令正常结束，没有报错。

```bash
resolvectl status "$IFACE"
```

- **命令作用**：查看修复后网卡 `$IFACE` 当前生效的 DNS 状态。
- **选择原因**：和 3.3 节记下的故障前基线对比，确认错误地址已经没了，原来的默认 DNS 已经恢复。
- **预期输出**：输出里不再有 `203.0.113.1`，`DNS Servers` 变回实验记录 1 里的正常地址。

### 7.3 第三步（恢复验证）：确认解析恢复且探针日志变为 `OK`

配置还原后，除了手动测一下解析和网页请求，还要确认**定时探针日志也记下了从 `FAIL` 变回 `OK` 的过程**（先做完这一步的检查和截图，再去 7.4 节运行清理脚本）：

```bash
resolvectl query --type=A mirrors.tuna.tsinghua.edu.cn
getent hosts mirrors.tuna.tsinghua.edu.cn
curl -I --max-time 10 http://mirrors.tuna.tsinghua.edu.cn | head -n 5
```

- **命令作用**：依次用 `resolvectl`、系统标准接口 `getent hosts` 和 `curl -I`（`head -n 5` 只显示响应头前 5 行）重测同一个域名。
- **选择原因**：和 4.3 节故障时的三条命令前后对照，确认解析层和应用层都已经恢复正常。
- **预期输出**：前两条命令直接打出 IPv4 地址；第三条 `curl` 打出 `HTTP/1.1 200 OK` 或 `HTTP/1.1 301 Moved Permanently` 等正常状态行，不再报主机名解析错误。

接着查看探针日志的变化（可以等 30 秒让定时器自动运行一次，也可以直接执行下面第一条命令马上运行一次）：

```bash
sudo systemctl start course-dns-probe.service
sudo tail -n 5 /var/log/course-dns.log
sudo grep -F 'course-dns-probe' /var/log/syslog | tail -n 5
```

- **命令作用**：第一条立刻运行一次探测服务；后两条分别查看 `/var/log/course-dns.log` 和 `/var/log/syslog` 的最后 5 行。
- **选择原因**：不用等满 30 秒就能马上生成一条修复后的探针记录，直接检查本地日志和 `syslog` 里的状态是不是已经从 `status=FAIL` 变成了 `status=OK`。
- **预期输出**：两处日志末尾都能看到前面几行是 `status=FAIL ...`，最新一行变成了 `status=OK domain=mirrors.tuna.tsinghua.edu.cn detail=...`。

再回到浏览器 Grafana Explore 页面，重新运行：

```logql
{job="syslog"} |= "course-dns-probe"
```

等 10～15 秒采集同步后，网页里同样会出现最新的 `status=OK` 记录。

**实验记录 5：修复前后对照**

| 对照项 | 故障期间实测 | 持久修复后实测 |
| :--- | :--- | :--- |
| 持久修复起点 `FIX_START` | 不适用 | `2026-12-16 12:17:41`（`FIX_START="$(date '+%F %T')"` 输出，随后依次 `rm -f` drop-in、`resolvectl revert ens33`、`systemctl restart systemd-resolved`、`resolvectl flush-caches`，各步返回码均为 0） |
| 7.1 节临时换成 `223.5.5.5` 后的解析结果 | 不适用 | 7.1 节 `IFACE=ens33`；`sudo resolvectl dns "$IFACE" 223.5.5.5`、`resolvectl domain "$IFACE" '~.'`、`flush-caches` 均返回 0，此时 `resolvectl status ens33` 为 `DNS Servers: 223.5.5.5`、`DNS Domain: ~.`；`resolvectl query --type=A mirrors.tuna.tsinghua.edu.cn` 立即成功：`bfdmirrors.s.tuna.tsinghua.edu.cn IN A 101.6.15.130 -- link: ens33`（`-- Information acquired via protocol DNS in 90.6ms.`，`exit=0`）；`getent hosts` 返回 `2402:f000:1:400::2 bfdmirrors.s.tuna.tsinghua.edu.cn mirrors.tuna.tsinghua.edu.cn`，`exit=0` |
| `resolvectl status` 中的 `DNS Servers` | 故障期间：Global 段 `Current DNS Server: 203.0.113.1`、`DNS Servers: 203.0.113.1`；`Link 2 (ens33)` `Current DNS Server: 203.0.113.1`、`DNS Servers: 203.0.113.1`、`DNS Domain: ~.` | 持久修复后 `resolvectl status ens33`：`Link 2 (ens33)` `Current Scopes: DNS`、`Protocols: +DefaultRoute ...`、`DNS Servers: 192.168.240.2`、`DNS Domain: localdomain`（Global 段不再有 DNS Servers；7.1 临时阶段曾为 `223.5.5.5` / `~.`）；`/etc/resolv.conf` 仍为 `nameserver 127.0.0.53`、`search localdomain`，与基线一致 |
| `/etc/systemd/resolved.conf.d/99-course-bad-dns.conf` 是否存在 | 存在（内容 `[Resolve]`、`DNS=203.0.113.1`、`FallbackDNS=`） | **不存在**（`rm -f` 返回 0；`ls -la /etc/systemd/resolved.conf.d/` 只有 `.` 和 `..`，目录为空） |
| `getent hosts mirrors.tuna.tsinghua.edu.cn` 结果 | `timeout 10 getent hosts mirrors.tuna.tsinghua.edu.cn` 无输出，`exit=124` | `2402:f000:1:400::2 bfdmirrors.s.tuna.tsinghua.edu.cn mirrors.tuna.tsinghua.edu.cn`，`exit=0`；`resolvectl query --type=A` 返回 `bfdmirrors.s.tuna.tsinghua.edu.cn IN A 101.6.15.130 -- link: ens33`（`Data from: network`，31.8 ms，`exit=0`）；`curl -I --max-time 10 http://mirrors.tuna.tsinghua.edu.cn` 返回 `HTTP/1.1 301 Moved Permanently`、`Server: nginx/1.22.1`，`curl_exit=0` |
| 探针日志最新状态（`FAIL` / `OK`）与对应时间 | 故障期间最新一条：`2026-12-16T12:17:24+08:00 status=FAIL domain=mirrors.tuna.tsinghua.edu.cn rc=124 detail=`（15 条 FAIL 自 12:10:10 起每 30～31 秒一条） | 持久修复后：12:17:44 手动 `systemctl start course-dns-probe.service` 立即生成 `2026-12-16T12:17:44+08:00 status=OK domain=mirrors.tuna.tsinghua.edu.cn detail=bfdmirrors.s.tuna.tsinghua.edu.cn IN A 101.6.15.130 -- link: ens33`（`/var/log/course-dns.log` 最后一行；syslog 中对应 `2026-12-16T12:17:44.784561+08:00 ... course-dns-probe: status=OK ...`，Loki 入库时间 12:17:44.938）；此后 `restore.sh` 停掉了定时器，未再新增探针记录 |

> **实测补记**：`/var/log/course-dns.log` 中 2026-12-16 的 16 条记录（15 FAIL + 1 OK）与本机 syslog、Loki 中的 `course-dns-probe: status=` 行逐条对应；修复后 Loki 中 `status=OK` 的 5 分钟计数自 12:18:00 起为 1 并保持。另在全部查看中 `systemd-resolved` 始终 `active (running)`（12:17:41 重启后重新进入运行状态），说明其运行状态在修复前后都不能作为 DNS 可用性的判据。

**问题 3**：为什么 7.1 节用 `resolvectl dns` 恢复域名解析之后，还必须继续做 7.2 节的持久修复？如果只删掉了 `99-course-bad-dns.conf` 文件，却没有执行 `resolvectl revert` 和重启/清缓存，可能会留下什么问题？

> 答：7.1 节的 `resolvectl dns ens33 223.5.5.5` / `resolvectl domain ens33 '~.'` 只修改 `systemd-resolved` **运行内存里**的网卡运行时配置，不写任何磁盘文件：此刻磁盘上的 `/etc/systemd/resolved.conf.d/99-course-bad-dns.conf` 仍然写着 `DNS=203.0.113.1` 和空的 `FallbackDNS=`，而且 `ens33` 的 DNS 被手动固定成 `223.5.5.5`、不再是 DHCP 自动获取的 `192.168.240.2`。一旦重启 `systemd-resolved`、重启虚拟机/重新联网，或有人执行 `resolvectl revert ens33`，内存里的临时设置就会被清除，系统重新读取 drop-in，故障立刻复发；而固定的 `223.5.5.5` 虽然能解析，却不是原本的环境状态，可能绕过内网专用域名解析、与 DHCP 下发策略不一致。因此 7.1 只是**验证判断**，7.2 才能**持久修复**：删除错误 drop-in、`resolvectl revert ens33` 撤销运行时改动、`systemctl restart systemd-resolved` 重新按磁盘配置启动，再 `flush-caches` 清除缓存——本次修复后 `resolvectl status ens33` 回到基线的 `DNS Servers: 192.168.240.2`、`DNS Domain: localdomain`，`/etc/systemd/resolved.conf.d/` 为空。
>
> 如果只删掉 `99-course-bad-dns.conf`，却没有 `resolvectl revert`：网卡运行时仍保留 `setup.sh` 用 `resolvectl dns ens33 203.0.113.1` / `resolvectl domain ens33 '~.'` 写进内存的错误地址与 `~.` 路由域，而运行时网卡配置优先于全局配置，解析仍然失败——删文件在下次重启 `systemd-resolved` 前不会生效；若也没有重启 `systemd-resolved`，它仍按旧配置运行；若没有 `flush-caches`，之前缓存的失败结果或旧应答可能继续影响测试，造成“明明改好了还是时好时坏”的假象，排查时容易被误判。另外删了文件却没有 `resolvectl revert` 时，即使之后重启了服务看起来恢复，网卡上手动设置的 `~.` 或旧 DNS 仍可能在下一次重启前残留，使行为与基线不一致。

**截图 3：持久修复与探针恢复证据。** 在一张图里包含持久修复后的 `resolvectl status "$IFACE"`、`resolvectl query` 与 `getent hosts` 成功输出，以及 `/var/log/course-dns.log` 里变成 `status=OK` 的记录（可以拼图）。

![持久修复后的解析器状态与探针恢复日志](imgs/lab12-fix.png)

### 7.4 清理实验探针并确认环境还原

确认三张截图和所有记录都已经保存好以后，运行恢复脚本清理实验探针：

```bash
cd ~/Lab12
sudo bash restore.sh
```

- **命令作用**：进入脚本目录并运行 `restore.sh`，停掉并删除 `course-dns-probe.timer`、`course-dns-probe.service` 和探针脚本，同时再次检查 DNS 配置已经恢复。
- **选择原因**：做完实验后需要把每 30 秒运行一次的后台探针关掉，免得它在后面的实验里一直往 `syslog` 写日志；之前写进 `/var/log/course-dns.log`、`syslog` 和 Loki 的历史记录都会保留，不影响写报告。
- **预期输出**：输出 `[Lab12]` 清理完成提示，以及默认网卡恢复正常后的 `resolvectl status` 内容。

```bash
systemctl is-active course-dns-probe.timer
```

- **命令作用**：查看实验定时探针是否还在运行。
- **选择原因**：确认后台定时任务已经停掉。
- **预期输出**：输出 `inactive`（表示已停止运行）。

**实验记录 6：清理结果**

> `restore.sh` 的主要输出内容：
>
> ```text
> [Lab12] 已删除实验新建的 /usr/local/bin/course-dns-probe.sh
> [Lab12] 已删除实验新建的 /etc/systemd/system/course-dns-probe.service
> [Lab12] 已删除实验新建的 /etc/systemd/system/course-dns-probe.timer
> [Lab12] 已停止并移除 course-dns-probe 定时器与服务，已还原链路 DNS 与 drop-in 配置。
> [Lab12] 保留 /var/log/course-dns.log、journal、syslog 及 Loki 中的历史记录。
> [Lab12] 当前接口 ens33 的解析器状态：
> Link 2 (ens33)
>     Current Scopes: DNS
>          Protocols: +DefaultRoute -LLMNR -mDNS -DNSOverTLS DNSSEC=no/unsupported
>        DNS Servers: 192.168.240.2
>         DNS Domain: localdomain
> ```
>
> 清理后 `course-dns-probe.timer` 的状态与当前网卡的上游 DNS：`systemctl is-active course-dns-probe.timer` 输出 `inactive`（退出码 `rc=4`）；`systemctl is-active course-dns-probe.service` 为 `inactive`；`/etc/systemd/resolved.conf.d/` 目录为空；`/usr/local/bin/course-dns-probe.sh` 已不存在（`ls` 提示“没有那个文件或目录”）；`getent hosts mirrors.tuna.tsinghua.edu.cn` 仍返回 `2402:f000:1:400::2 bfdmirrors.s.tuna.tsinghua.edu.cn mirrors.tuna.tsinghua.edu.cn`（`exit=0`）。`/var/log/course-dns.log`（含 12-16 的 15 条 FAIL + 1 条 OK）、journal、syslog 与 Loki 记录均保留。

**阶段小结**：实操和环境清理已经全部完成。最后进入任务五，把实验记录 1～5 里的关键时间和结果串起来，整理成完整的故障记录。

---

## 八、任务五：整理事件时间线与完整证据链

这一节不需要再执行新命令，直接从前面填好的实验记录里取出真实时间和结果填入表格。

### 8.1 按时间线串联故障与恢复过程

按照表格里的提示，把前面记下的真实时间和结果填进去（不要抄讲义里的示例时间）：

| 顺序 | 实际时刻 | 证据来源 | 关键实测内容（保留具体 IP、状态或退出码） |
| :--- | :--- | :--- | :--- |
| 1 | `2026-12-16 12:09:56`（早于 `START` 12:09:58） | 基线检查（实验记录 1） | 默认路由 `default via 192.168.240.2 dev ens33`；`resolvectl status` 的 `Link 2 (ens33)`：`DNS Servers: 192.168.240.2`、`DNS Domain: localdomain`；`/etc/resolv.conf -> ../run/systemd/resolve/stub-resolv.conf`、`nameserver 127.0.0.53`；`ping -c 2 223.5.5.5` `2 received, 0% packet loss`、`exit=0`；`resolvectl query --type=A mirrors.tuna.tsinghua.edu.cn` → `bfdmirrors.s.tuna.tsinghua.edu.cn IN A 101.6.15.130 -- link: ens33`（19.0 ms，`exit=0`），`getent hosts` 返回 `2402:f000:1:400::2` |
| 2 | `2026-12-16 12:09:58`（`START`；首条探针 `FAIL` 在 12:10:10） | `setup.sh` / 分层测试（实验记录 2） | `setup.sh` 写入 `99-course-bad-dns.conf`（`DNS=203.0.113.1`、`FallbackDNS=`）并将 `ens33` 上游改为 `203.0.113.1`（`DNS Domain: ~.`）；12:10:04 `systemd-resolved` 重启，12:10:05 生效。`ping -c 2 223.5.5.5`：`2 received, 0% packet loss`、`exit=0`；`timeout 10 resolvectl query ...` 无输出 `exit=124`；`timeout 10 getent hosts ...` 无输出 `exit=124`；`timeout 15 ping -c 2 mirrors...` `exit=124`；`timeout 10 curl -I http://mirrors...` `exit=124`；`curl -I http://223.5.5.5` 得到 `HTTP/1.1 404 Not Found`、`exit=0` |
| 3 | `2026-12-16 12:10:10` ～ `12:17:24`（15 条 `status=FAIL`，`rc=124`） | `/var/log/course-dns.log` 与 Loki（实验记录 3、4） | 探针文件记录：12:10:10、12:10:41、12:11:12、11:43、12:14、12:45、13:16、13:47、14:18、14:49、15:20、15:51、16:22、16:53、17:24（均 `status=FAIL ... rc=124 detail=`，每 30～31 秒一条，共 15 条）；syslog/Loki 正文时间 `12:10:18.367913`～`12:17:32.239872`（比文件时间晚约 8 秒，即 `timeout 8` 结束时刻）；Loki 干净读数的 5 分钟计数：12:10:30=1 线性升至 12:15:00–12:16:00 的峰值 **10**，12:17:44 恢复后回落至 12:20:00=5 |
| 4 | `2026-12-16 12:17:41`（`FIX_START`）→ `12:17:44`（首条 `status=OK`） | 持久修复与探针日志（实验记录 5） | 12:17:41 起删 `99-course-bad-dns.conf`、`resolvectl revert ens33`、重启 `systemd-resolved`、`flush-caches`（rc 均为 0）；`resolvectl status ens33` 恢复 `DNS Servers: 192.168.240.2`、`DNS Domain: localdomain`，drop-in 目录为空；`resolvectl query` 返回 `101.6.15.130`（31.8 ms，`exit=0`），`getent hosts` 返回 `2402:f000:1:400::2`（`exit=0`），`curl -I` 返回 `HTTP/1.1 301 Moved Permanently`（`curl_exit=0`）；探针 `2026-12-16T12:17:44+08:00 status=OK domain=mirrors.tuna.tsinghua.edu.cn detail=bfdmirrors.s.tuna.tsinghua.edu.cn IN A 101.6.15.130 -- link: ens33`（syslog 12:17:44.784561，Loki 入库 12:17:44.938）；随后 `restore.sh` 停掉定时器（`inactive`） |

### 8.2 使用 4W1R 概括本次故障

按 Lab3 的 4W1R 方法，把本次故障整理成五项内容：

| 4W1R | 填写说明 | 根据本人实测证据填写 |
| :--- | :--- | :--- |
| **When（时间）** | 从注入故障到持久修复恢复的实际时间范围 | `2026-12-16 12:09:58`（`START`，`setup.sh` 注入故障；12:10:05 新上游 DNS 生效，12:10:10 首条探针 `FAIL`）→ `12:17:41` 开始持久修复（`FIX_START`）→ `12:17:44` 首条探针 `status=OK`，故障持续约 7 分 46 秒（探针连续 15 条 `FAIL` 覆盖 12:10:10–12:17:24） |
| **Where（位置）** | 虚拟机主机名、默认路由网卡名，以及涉及的服务 `systemd-resolved` | 虚拟机 `msy-VMware-Virtual-Platform`（`192.168.240.128`），默认路由网卡 `ens33`（`default via 192.168.240.2 dev ens33`，网关 `192.168.240.2`）；本机解析服务 `systemd-resolved`（stub 监听 `127.0.0.53:53`，故障时 `active (running)`，PID 53878）；探针日志经 `/var/log/syslog → Alloy → Loki`（`job="syslog"`、`host="msy-VMware-Virtual-Platform"`） |
| **Who（主体）** | 修改配置的脚本/配置文件，以及持续检测写日志的 `course-dns-probe` | 修改配置：`setup.sh` 写入全局 drop-in `/etc/systemd/resolved.conf.d/99-course-bad-dns.conf`（`DNS=203.0.113.1`、`FallbackDNS=`），并用 `resolvectl dns ens33 203.0.113.1`、`resolvectl domain ens33 '~.'` 改网卡运行时上游；持续检测写日志：`course-dns-probe.timer` 每 30 秒触发 `course-dns-probe.service`（`/usr/local/bin/course-dns-probe.sh`），用 `logger -t course-dns-probe` 写 `/var/log/syslog` 并追加 `/var/log/course-dns.log`；修复由我执行 `rm -f 99-course-bad-dns.conf`、`resolvectl revert ens33`、`systemctl restart systemd-resolved`、`resolvectl flush-caches` 完成 |
| **What（经过）** | 上游 DNS 被改成无响应的保留地址 `203.0.113.1` 且清空了备用 DNS，导致查询超时 | `203.0.113.1` 属 RFC 5737 文档保留网段，无 DNS 服务响应 UDP 53 查询：`resolvectl status` 显示 Global 与 `Link 2 (ens33)` 的 `DNS Servers` 均为 `203.0.113.1`、`DNS Domain: ~.`（`/etc/resolv.conf` 仍是 `nameserver 127.0.0.53`）；`systemd-resolved` 日志出现 `Using degraded feature set UDP instead of UDP+EDNS0 for DNS server 203.0.113.1.`（12:10:35）与 `TCP instead of UDP`（12:10:45）；每次探针 `timeout 8 resolvectl query --type=A mirrors.tuna.tsinghua.edu.cn` 满 8 秒被终止（`rc=124`、`detail=` 为空）；手工 `resolvectl query`/`getent hosts`/域名 `ping`/域名 `curl` 均在限时内无输出（`exit=124`），而 `ping -c 2 223.5.5.5` `0% packet loss`、`curl -I http://223.5.5.5` 收到 `HTTP/1.1 404 Not Found`（`exit=0`） |
| **Result（结果）** | IP 层连通正常但域名解析失败；探针连续记录 `status=FAIL`，持久修复后变回 `status=OK` | IP 层正常、域名解析失败（`exit=124`），故障锁定在 DNS 解析层；`/var/log/course-dns.log` 12:10:10–12:17:24 共 15 条 `status=FAIL ... rc=124`，syslog/Loki 中同样 15 条（正文 12:10:18.367913–12:17:32.239872），Loki 5 分钟计数升至峰值 10；持久修复后上游恢复 `192.168.240.2`，12:17:44 探针变 `status=OK ... IN A 101.6.15.130 -- link: ens33`（syslog 12:17:44.784561，Loki 1 条 OK，5 分钟 OK 计数为 1），`resolvectl query`/`getent hosts`/`curl -I` 全部成功（`101.6.15.130`、`HTTP/1.1 301`、`exit=0`）；`restore.sh` 清理后定时器 `inactive`、解析正常 |

### 8.3 实验结论与监控建议

整个排查和修复的证据关系如下：

```text
全局配置片段与网卡配置把上游 DNS 指向无响应地址 203.0.113.1
→ ping 223.5.5.5 成功，说明网卡与默认路由正常，排除整机断网
→ resolvectl / getent / 域名 curl 全部失败，把问题锁定在 DNS 解析层
→ systemd-resolved 虽然显示 active 但默认不记单次失败，由定时探针每 30 秒向本地文件与 syslog/Loki 写入 status=FAIL
→ 先临时换地址验证原因，再删除配置片段并执行 resolvectl revert 持久还原，探针日志变回 status=OK
```

请结合自己的实测数据写一段总结，说明两件事：① 这次故障出在哪一层，靠哪两组对比测试排除了“整机断网”；② 如果在生产服务器上监控 DNS 是否正常可用，准备采集什么日志或指标、满足什么条件时发告警。

**实验结论与监控建议**

> 答：**① 故障层次与排除“整机断网”的对比测试。** 本次故障出在 **DNS 解析层**，而不是网卡、默认路由或整机断网。排查按“先 IP、再域名”的顺序做了两组对照：第一组是 IP 层对照——故障期间 `ping -c 2 223.5.5.5` 仍然是 `2 packets transmitted, 2 received, 0% packet loss`（`exit=0`），且 `curl -I http://223.5.5.5` 直接填 IP 能收到 `HTTP/1.1 404 Not Found`（`exit=0`），说明 `ens33`、默认路由 `192.168.240.2`、网关转发与外部 IP 的 TCP/HTTP 通路都正常，从而排除“整机断网/路由断了”；第二组是同一工具填域名与填 IP 的对照——同样的 `ping`、`curl` 换成域名 `mirrors.tuna.tsinghua.edu.cn` 后，`timeout` 限时内没有任何输出、`exit=124`，`resolvectl query --type=A` 与 `getent hosts` 也均 `exit=124`，`curl` 连 DNS 阶段都过不去（不是 `exit=6` 而是超时 124）。两相对照即可把问题锁定在“域名转 IP”这一步。进一步查看配置：`setup.sh` 把全局 drop-in `/etc/systemd/resolved.conf.d/99-course-bad-dns.conf` 写成 `DNS=203.0.113.1`、`FallbackDNS=`，并把网卡 `ens33` 的运行时上游改为 `203.0.113.1`、`DNS Domain: ~.`；`resolvectl status` 显示 Global 与 `Link 2 (ens33)` 的 `DNS Servers` 都是 `203.0.113.1`，而 `/etc/resolv.conf` 始终只是 `nameserver 127.0.0.53`。`203.0.113.1` 是 RFC 5737 文档保留地址，发往它的 UDP 53 查询被静默丢弃，`systemd-resolved` 只能重试并降级（journal 里 12:10:35 出现 `Using degraded feature set UDP instead of UDP+EDNS0 for DNS server 203.0.113.1.`、12:10:45 出现 `TCP instead of UDP`），所以表现为等待后超时：探针 12:10:10–12:17:24 共 15 条 `status=FAIL ... rc=124 detail=`（每 30～31 秒一条），syslog/Loki 中正文时间 12:10:18.367913–12:17:32.239872 同样 15 条，Loki 干净读数的 5 分钟失败计数从 1 线性升至 12:15:00–12:16:00 的峰值 10；与此同时 `systemd-resolved` 一直是 `active (running)`，默认 journal 里只有配置变化和降级提示、没有逐条查询失败记录，说明“服务 active”和“默认日志无异常”都不能证明 DNS 可用。修复分两步：7.1 先用 `resolvectl dns ens33 223.5.5.5` 在内存中临时改上游验证，查询立即成功返回 `101.6.15.130`（`exit=0`）；7.2 再删除 drop-in、`resolvectl revert ens33`、重启 `systemd-resolved` 并 `flush-caches` 做持久修复，使 `DNS Servers` 回到基线的 `192.168.240.2`、`DNS Domain: localdomain`；12:17:44 探针写入 `status=OK domain=mirrors.tuna.tsinghua.edu.cn detail=bfdmirrors.s.tuna.tsinghua.edu.cn IN A 101.6.15.130 -- link: ens33`，此后 `resolvectl query`、`getent hosts`、`curl -I` 全部成功。**② 生产环境监控 DNS 可用的建议。** 采集内容：像本实验一样部署每 30 秒（或 15 秒）一次的定时探针（systemd timer + oneshot，或 blackbox_exporter / 拨测），对关键内部与外部域名做 A 记录解析并记录结构化日志（`status=OK/FAIL`、`rc`、耗时、解析结果 IP、时间），同时采集 `resolvectl statistics` 的失败/缓存指标与 `systemd-resolved` 的日志；探针结果集中送入日志平台（如本课程的 rsyslog→Alloy→Loki→Grafana）并解析出 `status`、`rc` 标签。告警条件：① 过去 5 分钟窗口内 `status=FAIL` 计数 ≥ 3（本实验探针 30 秒一次，正常为 0，故障约 1 分钟即可触发；可用 `sum(count_over_time({job="syslog"} |= "course-dns-probe" |= "status=FAIL" != "loki[" [5m])) > 2` 并持续 1 分钟）；② 连续 2～3 次探测失败，或关键域名解析耗时超过阈值（如 2 s）；③ 至少两个不同域名/两个探测点同时失败才升级为 P1，以区分单一域名权威服务器故障与本地解析器/上游 DNS 故障；④ 配合链路指标（`resolvectl statistics` 失败次数增长、上游 DNS 地址变化或 `systemd-resolved` 重启）辅助定位；⑤ 告警中附带最近一条探针原文与当前 `resolvectl status` 的上游 DNS，便于像本次一样快速区分“上游地址被改错”与“整机断网”。此外，本实验还观察到一个监控自身的陷阱：Loki 会把每次查询语句写进 syslog，若告警查询用 `|= "course-dns-probe" |= "status=FAIL"` 而不排除 `loki[` 行，查询日志本身会被计入失败次数使计数虚高（本次实测原样写法 12:16:00 读到 90，而真实峰值只有 10），因此对日志平台的自监控查询应使用 `!= "loki["` 或独立日志流/标签隔离查询日志，告警阈值上线前也要用已知的正常/故障样本核对一遍。

---

## 九、提交前自查清单

提交前请逐项核对：

- [ ] 完整保留了模板原有的标题、说明、表格和图片链接，没有删减章节结构。
- [ ] 实验记录 1～6、问题 1～3、时间线表、4W1R 表和实验结论都已按本人实测结果填写完整。
- [ ] 分层测试记录里写清了具体的返回提示和 `exit=` 退出码。
- [ ] 探针日志里既有故障阶段的连续 `status=FAIL`，也有修复后的 `status=OK`。
- [ ] 已经运行 `restore.sh` 停掉了后台探针，虚拟机现在能正常解析域名。
- [ ] `imgs/` 下的三张截图文件名一致、文字清晰，在报告预览里都能正常显示。

---

## 十、常见问题与拓展工具

### 10.1 常见问题与排查

| 现象 | 可能原因 | 检查与处理方法 |
| :--- | :--- | :--- |
| `setup.sh` 报找不到 `lablib.sh` | 三个脚本没有一起传到 `~/Lab12/` | 运行 `ls -1 ~/Lab12` 检查，补传缺少的文件后再执行 |
| `setup.sh` 报某个服务未运行 | `systemd-resolved` 或 Lab5 平台服务没开 | 运行 `systemctl is-active systemd-resolved rsyslog alloy loki grafana-server` 找出没开的服务并启动 |
| 运行 `setup.sh` 后域名还能正常解析 | 本地缓存没清，或 DHCP 续租刚把网卡 DNS 刷回去了 | 查看 `resolvectl status`；重新执行 `sudo resolvectl dns "$IFACE" 203.0.113.1`、`sudo resolvectl domain "$IFACE" '~.'` 和 `sudo resolvectl flush-caches` |
| 直接运行 `resolvectl query` 等了很久没反应 | 没加 `timeout`，解析器一直在重试不可达地址 | 按 `Ctrl+C` 结束，改用前面带 `timeout 10` 的命令运行 |
| `ping 223.5.5.5` 无响应或报 `Network is unreachable` | 宿主机未联网，或 VMware 虚拟网卡断开/未设为 NAT 模式 | 先确认宿主机能正常上网，再检查 VMware 网卡连接状态与 NAT 模式，并用 `ip route show default` 核对默认路由 |
| 故障期间 `getent hosts` 还能返回 IP | `/etc/hosts` 里写死了这个域名的静态记录 | 运行 `grep mirrors.tuna.tsinghua.edu.cn /etc/hosts` 检查 |
| `/var/log/course-dns.log` 里只有一条记录 | 离运行 `setup.sh` 还不到 30 秒 | 等 30 秒后再用 `sudo tail -n 10 /var/log/course-dns.log` 查看 |
| Grafana 里查不到 `course-dns-probe` | Alloy 未运行、数据源没选 Loki 或时间范围不对 | 先看本机 `sudo grep -F 'course-dns-probe' /var/log/syslog` 有没有记录，再检查 Grafana 数据源和 `Last 15 minutes` 时间范围 |
| 7.2 节重启后 `DNS Servers` 还是 `203.0.113.1` | 配置片段文件没删，或者没执行 `resolvectl revert` | 确认 `/etc/systemd/resolved.conf.d/99-course-bad-dns.conf` 已删除，再依次运行 `sudo resolvectl revert "$IFACE"` 和 `sudo systemctl restart systemd-resolved` |
| 实验中途执行 `apt install` 报无法解析域名 | 当前正好处在实验制造的 DNS 故障状态 | 必做内容不需要装新软件；如果确实要装，请先做完第七节恢复 DNS |

### 10.2 拓展 DNS 诊断工具（选读）

本小节不要求执行、填写或截图，供想多了解一些排障命令时参考（如果要试，请在第七节修好 DNS 之后再运行）：

```bash
resolvectl statistics
```

- **命令作用**：查看 `systemd-resolved` 的累计统计数字（总查询次数、缓存命中次数、失败次数等）。
- **选择原因**：不用打开详细的调试日志，也能看出来解析失败次数有没有一直在涨。
- **预期输出**：分 `Transactions`、`Cache`、`DNSSEC Verdicts` 三块列出各项数字。

```bash
dig @223.5.5.5 mirrors.tuna.tsinghua.edu.cn A +time=2 +tries=1
dig @203.0.113.1 mirrors.tuna.tsinghua.edu.cn A +time=2 +tries=1
```

- **命令作用**：绕开本机的 `systemd-resolved`，直接向 `@` 后面指定的 DNS 服务器发查询（需要装有 `dnsutils` 包；`+time=2 +tries=1` 表示最多等 2 秒、只试 1 次）。
- **选择原因**：不用改本机任何配置文件，就能单独测某一台 DNS 服务器能不能正常返回结果。
- **预期输出**：第一条很快返回 `status: NOERROR` 和对应 IP；第二条等 2 秒后提示 `communications error to 203.0.113.1#53: timed out`。

```bash
sudo tcpdump -ni any port 53
```

- **命令作用**：在所有网卡（`-i any`）上抓 53 端口的 DNS 数据包，`-n` 表示直接显示数字 IP（需要装有 `tcpdump`，按 `Ctrl+C` 停止）。
- **选择原因**：当日志和命令输出还不够确认“查询包到底发出去没有、对方有没有回包”时，抓包能直接看到收发过程。
- **预期输出**：故障状态下只能看到本机往 `203.0.113.1.53` 发查询包（`A? mirrors.tuna.tsinghua.edu.cn.`），看不到对方的返回包。

---

## 十一、提交要求

在课程仓库的个人目录中，最终提交结构如下：

```text
学号姓名/
└── Lab12/
    ├── Lab12.md
    └── imgs/
        ├── lab12-dns-fault.png
        ├── lab12-probe-logs.png
        └── lab12-fix.png
```

提交内容核对：

| 文件路径 | 必须体现的内容 |
| :--- | :--- |
| `Lab12.md` | 完整的实验记录 1～6、问题 1～3、事件时间线、4W1R、实验结论与监控建议 |
| `imgs/lab12-dns-fault.png` | 故障状态下 `resolvectl status`（含 `203.0.113.1`）、IP 连通性成功与域名解析失败输出 |
| `imgs/lab12-probe-logs.png` | `/var/log/course-dns.log` 的 `FAIL` 记录、timer 状态与 Grafana/Loki 查询结果 |
| `imgs/lab12-fix.png` | 持久修复后 `resolvectl status`、域名解析恢复以及探针日志 `status=OK` 记录 |

- 截图必须是本人虚拟机环境的电脑截图，文字清晰可读，严禁手机拍屏。
- 不需要、也不能把 `setup.sh`、`restore.sh`、`lablib.sh` 复制到个人提交目录。

PR 标题统一格式：

```text
[学号姓名]Lab12作业提交
```

**截止时间**：2026 年 12 月 10 日（星期四）24:00（北京时间），即 2026 年 12 月 11 日 00:00。推送时间及迟交计分规则按照[课程仓库 README 第 4 节](../../README.md#4-截止时间与迟交规则)执行。
