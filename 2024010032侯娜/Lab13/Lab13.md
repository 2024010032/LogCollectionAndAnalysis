# Lab13：反向代理 502 故障定位与日志分析

> **前置实验**：Lab3（4W1R）、Lab5（Alloy、Loki 与 Grafana）、Lab6（nginx 访问日志与窗口统计）、Lab7（事件时间线）、Lab8（access.log 自定义格式分析）。  
> **建议用时**：90～120 分钟。  
> **提交材料**：1 份 Markdown 报告、3 张截图。  
> **截止时间**：**2026 年 12 月 17 日（星期四）24:00（北京时间）**，即 12 月 18 日 00:00。

---

## 一、实验背景与目标

### 1.1 实验问题

Lab12 处理的是本机访问外部域名时的 DNS 解析故障。进入 Web 服务场景后，请求往往不再直接到达业务程序，而是先经过反向代理（如 nginx），再由代理转发给上游后端。

当客户端收到 `502 Bad Gateway` 且响应头带有 `nginx` 时，容易把原因直接归结为 nginx 故障。实际上，能够返回 502 通常说明 nginx 仍在接收请求，问题往往出在代理到上游之间的连接或上游进程本身。反向代理链路包含两段独立的 TCP/HTTP 连接：

![反向代理两段连接与双路径排查对照](../../homework/Lab13/assets/lab13-proxy-chain.png)

单看某一份日志难以得到完整判断：`access.log` 记录对外返回的状态码和转发目标，`error.log` 记录连接上游失败时的具体内核错误，而后端服务日志则能说明请求是否曾经到达后端。

本次实验配置 nginx 在 `8084` 端口做反向代理，将请求转发至 `127.0.0.1:59999`，同时安装上游服务 `course-backend.service` 但暂不启动。通过实际命令和日志回答以下问题：

1. `502 Bad Gateway` 是由 nginx 生成的，还是由后端业务程序生成的？
2. 为什么 `access.log` 只记录了一行 `502`，而 `error.log` 能给出 `111: Connection refused` 与上游地址？
3. 如何通过“经代理访问”和“直连上游”两组请求区分代理层问题与上游问题？
4. 保持 nginx 配置不变，仅启动或停止上游服务，能否验证 `502` 与上游监听状态之间的因果关系？

实验采用**故障观察 → 启动上游修复 → 停上游反向验证**的方式。过程中保持 nginx 8084 配置不变，只改变上游服务的运行状态，比较前后的请求结果与日志变化。

### 1.2 学习目标

完成本实验后，应能够：

- 区分反向代理链路中的“客户端 → 代理”与“代理 → 上游”两段连接。
- 区分 `500`、`502`、`503`、`504` 四类状态码的常见生成方和排查方向。
- 使用 `nginx -T`、`ss -ltnp`、`systemctl` 和 `curl` 对比经代理与直连上游的请求结果。
- 结合 `/var/log/nginx/error.log`、自定义格式的 `/var/log/nginx/access.log` 以及后端 `journalctl` 确认故障原因。
- 在 Grafana/Loki 中使用 `nginx_error` 与 `nginx_access` 查询同一故障，并用 5 分钟窗口统计 502 次数。
- 在控制代理配置不变的前提下完成修复验证与反向验证，并写清结论的证据边界。

### 1.3 实验路线与证据要求

| 阶段 | 核心任务 | 必须取得的证据 |
| :--- | :--- | :--- |
| 任务一 | 部署反代配置，双路径复现 502 | 端口与配置基线、8084 反代配置、`ss` 对比、经 8084 与直连 59999 的 `curl` 输出 |
| 任务二 | 阅读本机三处日志，确认故障原因 | `error.log` 错误原文、`access.log` 502 原文、后端服务空日志记录 |
| 任务三 | 在集中平台核对故障并统计次数 | Grafana `nginx_error` / `nginx_access` 查询结果、5 分钟 502 统计读数 |
| 任务四 | 启动上游验证恢复，再停上游反向验证 | 启动后的监听与双路径 200、`access.log` 200 与后端日志、停后端后 502 复现、清理结果 |
| 任务五 | 整理完整证据链 | 事件时间线、4W1R、替代解释排除、结论与监控建议 |

**证据使用原则**：报告中的主机名、时间、PID、端口监听、退出码、日志原文和统计读数必须来自本人虚拟机的实际输出。文档中的示例时间、示例 PID 和预期值仅说明格式，不能替代实测结果。

### 1.4 文件与运行环境

本实验使用课程仓库 `homework/Lab13/` 中提供的四个文件：

| 文件 | 用途 | 是否需要修改 |
| :--- | :--- | :---: |
| `homework/Lab13/setup.sh` | 备份原状，部署 8084 反代配置，安装 `course-backend.service`（暂不启动）并自检 502 | 否 |
| `homework/Lab13/restore.sh` | 停止并移除 `course-backend.service` 与后端脚本，移除 8084 配置并重载 nginx | 否 |
| `homework/Lab13/backend.py` | 监听 `127.0.0.1:59999` 的轻量 HTTP 后端，返回 `200 OK` 与 `course backend ok` | 否 |
| `homework/Lab13/lablib.sh` | 为上述脚本提供权限检查、服务检查和备份恢复等公共函数 | 否 |

**本实验不要求新建或修改任何 `.sh`、`.py` 文件，也不要求将这些文件复制到个人提交目录。** 实验沿用 Lab1 的 Ubuntu 24.04 虚拟机及 Lab5 已配置的 nginx、Alloy、Loki 与 Grafana 环境。

---

## 二、实验准备

### 2.1 创建个人报告目录

**操作位置：Windows，课程仓库根目录的 Git Bash。**

将下面命令中的 `学号姓名` 替换为自己的个人目录名称，逐条执行：

```bash
cd 学号姓名
```

进入课程仓库中属于自己的个人提交目录；后续创建报告和保存截图都必须落在这个目录下，避免改动仓库中其他目录。正常执行后终端不会输出额外文字，命令提示符中的当前路径会切换到 `学号姓名`。

```bash
mkdir -p Lab13/imgs
```

在个人目录下递归创建 `Lab13` 目录以及存放截图的子目录 `Lab13/imgs`（`-p` 表示目录已存在时不报错）。之所以提前建好目录结构，是为了与课程自动审核要求的提交路径保持一致。执行成功后无文字输出。

```bash
cp ../homework/Lab13/Lab13.md Lab13/Lab13.md
```

将课程仓库中的实验模板复制一份到个人目录作为本次实验报告。单独复制副本填写可以避免误改 `homework/Lab13/Lab13.md` 原文件导致 PR 越界。执行成功后无文字输出，个人目录下会出现 `Lab13/Lab13.md`。

> **检查点**：个人目录中应存在 `Lab13/Lab13.md` 和空的 `Lab13/imgs/` 目录。

### 2.2 上传既有脚本

修改 nginx 配置前，先在 VMware 中为虚拟机创建一个快照，以便异常时恢复。

**操作位置：Ubuntu 虚拟机 SSH 终端。**

```bash
mkdir -p ~/Lab13
```

在虚拟机当前用户主目录下创建 `~/Lab13` 目录，用来单独存放本次实验脚本，避免与之前实验中同名的 `setup.sh`、`restore.sh` 混在一起。执行成功后无文字输出。

**操作位置：Windows，课程仓库根目录的 Git Bash。**

将 `用户名` 和 `虚拟机IP` 替换为实际值：

```bash
scp ./homework/Lab13/setup.sh ./homework/Lab13/restore.sh ./homework/Lab13/backend.py ./homework/Lab13/lablib.sh 用户名@虚拟机IP:~/Lab13/
```

通过 SSH 将课程仓库里的四个实验文件一次性传输到虚拟机的 `~/Lab13/` 目录。`setup.sh` 需要读取同目录下的 `lablib.sh` 和 `backend.py`，`restore.sh` 也依赖 `lablib.sh`，因此四个文件必须放在同一目录。输入虚拟机用户密码后，预期四个文件均显示传输进度 `100%`。

回到 **Ubuntu SSH 终端**确认文件完整：

```bash
cd ~/Lab13
```

切换当前工作目录到刚才接收脚本的 `~/Lab13`，确保后续执行查看和运行脚本命令时都位于正确路径。执行成功后无文字输出，提示符路径变为 `~/Lab13`。

```bash
ls -1
```

按每行一个文件名的格式列出当前目录中的所有文件，用来在运行脚本前核实四个文件没有漏传。预期依次显示 `backend.py`、`lablib.sh`、`restore.sh`、`setup.sh` 四行；若缺少文件，先检查 Windows 终端当前目录和 `scp` 路径后补传。

### 2.3 核对运行条件并记录部署前基线

在运行 `setup.sh` 之前，先在 **Ubuntu SSH 终端**逐条核对主机名、服务状态、采集配置、nginx 语法和端口占用情况：

```bash
hostname
```

输出当前虚拟机的主机名。记录主机名是为了在后续 Grafana/Loki 查询时核对 `host` 标签，确保查到的是本人虚拟机的数据。预期输出一行主机名，请记入实验记录 1。

```bash
systemctl is-active nginx alloy loki grafana-server
```

一次性查询 `nginx`、`alloy`、`loki` 和 `grafana-server` 四个服务的活动状态。本次实验既需要 nginx 提供反代和写日志，又需要日志平台同步采集和查询，提前确认服务运行可避免中途排错混乱。预期连续输出四行 `active`；若有某项未运行，先按 Lab5 排查启动，不要继续执行准备脚本。

```bash
curl -sS http://127.0.0.1:3100/ready
```

向本机 Loki 的 `/ready` 健康检查接口发起请求（`-sS` 隐藏进度条但保留错误提示）。服务处于 `active` 仅表示进程存在，接口返回就绪才说明 Loki 已准备好接收和查询日志。预期输出 `ready`。

```bash
sudo grep -nE 'nginx/access\.log|nginx/error\.log' /etc/alloy/config.alloy
```

在 Alloy 配置文件中搜索 nginx 访问日志和错误日志路径，并显示匹配行号（`-n`）。任务三要在 Grafana 中同时查询 `nginx_access` 和 `nginx_error`，提前核对可确认两条采集规则均已配置。预期输出同时包含 `/var/log/nginx/access.log` 与 `/var/log/nginx/error.log` 对应的配置行。

```bash
sudo nginx -t
```

校验当前 nginx 全部配置文件的语法是否正确。先确认实验开始前 nginx 本身没有遗留语法错误，以便区分后续问题来源。预期输出 `syntax is ok` 和 `test is successful`。

```bash
sudo ss -ltnp | grep -E ':(8084|59999)\b' || echo '8084 与 59999 当前均无监听'
```

列出本机所有监听状态的 TCP 端口及对应进程（`-l` 监听、`-t` TCP、`-n` 数字端口、`-p` 进程信息，加 `sudo` 才能看到进程名和 PID），并筛选 `8084` 和 `59999`。提前确认这两个实验端口未被占用，建立部署前基线。预期输出 `8084 与 59999 当前均无监听`；若已有进程占用，先参考第九节确认是否为旧实验残留。

**实验记录 1：部署前基线**

| 检查项 | 本机实测值 |
| :--- | :--- |
| 本机主机名（`hostname` 输出） | `hn-VMware-Virtual-Platform` |
| `nginx`、`alloy`、`loki`、`grafana-server` 运行状态 | 四行依次为 `active`、`active`、`active`、`active` |
| Loki `/ready` 返回值 | `ready` |
| `/etc/alloy/config.alloy` 是否同时包含 `nginx/access.log` 与 `nginx/error.log` | 是。第 11 行为 `{"__path__" = "/var/log/nginx/access.log", "job" = "nginx_access", "host" = constants.hostname}`，第 12 行为 `{"__path__" = "/var/log/nginx/error.log", "job" = "nginx_error", "host" = constants.hostname}` |
| 部署前 `sudo nginx -t` 结果 | `nginx: the configuration file /etc/nginx/nginx.conf syntax is ok` / `nginx: configuration file /etc/nginx/nginx.conf test is successful` |
| 部署前 `8084` 与 `59999` 端口监听情况 | `8084 与 59999 当前均无监听`（`ss` 无匹配行，脚本走 `||` 分支输出该提示） |

在部署实验环境前，先结合已有知识回答：

**问题 1**：`500`、`502`、`503`、`504` 四类状态码分别表示哪一类错误？为什么代理返回 `502` 且底层报错为连接上游被拒时，可以判断请求没有进入后端业务代码？

> 答：四类状态码在反向代理链路中的含义与常见生成方如下。
>
> - `500 Internal Server Error`：语义是"服务器内部错误"，在反向代理场景中通常由**上游后端应用**生成，表示请求已经到达业务代码，但业务处理过程抛出异常或返回了无法完成的结果；排查入口是后端应用日志（本次为 `journalctl -u course-backend.service`）。
> - `502 Bad Gateway`：由**代理（nginx）**生成，表示代理作为网关向上游发起请求后，没有拿到一个合法的 HTTP 响应。典型情形是连不上上游（连接被拒、连接超时）、上游在响应过程中异常断开、上游返回了不符合 HTTP 规范的报文。它描述的是"代理 → 上游"这一段出了问题，而不是代理自身坏了。
> - `503 Service Unavailable`：表示服务当前不可用，常见于限流、维护、过载，或上游池中已无可用节点（`no live upstreams`）。生成方可能是代理，也可能是后端本身，上游是否收到请求并不确定。
> - `504 Gateway Timeout`：由**代理（nginx）**生成，表示代理等待上游建连或等待上游响应超过了 `proxy_connect_timeout` / `proxy_read_timeout` 阈值。与 502 的区别在于"等不到"而不是"连不上"，通常对应网络丢包、上游阻塞或上游响应过慢。
>
> 判断"请求没有进入后端业务代码"有两条互相独立的依据。第一，`error.log` 的失败阶段是 `connect() failed (111: Connection refused) while connecting to upstream`，`111` 即内核 `ECONNREFUSED`，说明失败发生在 TCP 三次握手阶段——目标主机的协议栈直接回了 `RST`，连传输层连接都没有建立，nginx 根本没有机会把 HTTP 请求字节写进上游套接字，后端自然不可能执行到 `do_GET`。第二，`Server: nginx/1.24.0 (Ubuntu)` 响应头和 nginx 自带 502 错误页说明这个 502 是代理生成的，而且 `course-backend.service` 处于 `inactive (dead)`、`journalctl` 为 `-- No entries --`，后端进程根本不存在，不存在"业务代码执行后报错"的可能。因此这不是 500 类的应用错误，而是上游不可达导致的 502。

记录基线后，再固定本次实验的时间起点并运行准备脚本：

```bash
START="$(date '+%F %T')"
```

按 `年-月-日 时:分:秒` 格式获取当前系统时间并保存到 Shell 变量 `START` 中，为后续 `journalctl --since "$START"` 限定查询范围，避免混入更早的历史日志。赋值命令本身无文字输出。

```bash
echo "$START"
```

将刚才保存的时间起点打印到终端屏幕上，便于立刻抄录到实验记录 2 中（若中途 SSH 断开重连导致变量丢失，可用抄录的时间重新赋值）。预期输出一行当前日期与时间，例如 `2026-12-17 14:20:00`。

```bash
cd ~/Lab13
```

确认当前终端位于存放实验脚本的 `~/Lab13` 目录，避免因路径不对导致找不到 `setup.sh`。执行成功后无文字输出。

```bash
sudo bash setup.sh
```

以管理员权限执行准备脚本：备份相关文件、写入 `/etc/nginx/sites-available/course-proxy.conf` 并重载 nginx、安装 `/usr/local/bin/course-backend.py` 与 `course-backend.service`（暂不启动），并自检一次 `8084` 端口。修改系统配置和重载服务需要 `sudo` 权限。预期输出 `[Lab13]` 系列提示，显示自检返回 `502（符合预期）` 并附带最近一条包含 `59999` 的错误日志。

> **检查点**：准备脚本运行成功，末尾提示自检返回 `502`，且 `course-backend.service` 尚未启动。若脚本报错，保留错误信息并参考第九节排查。

---

## 三、任务一：观察一次反向代理 502 现象

本任务先核对当前配置和端口状态，再通过两条请求路径取得故障现象，不急于下最终结论。

### 3.1 核对代理配置、端口监听与后端状态

**操作位置：Ubuntu SSH 终端。**

```bash
sudo nginx -T 2>/dev/null | grep -B 2 -A 15 'listen 8084;'
```

输出 nginx 实际加载的完整配置（`-T`），屏蔽标准错误中的常规提示，并通过 `grep -B 2 -A 15` 截取 `listen 8084;` 所在 `server` 块前后行。这样做可以从生效配置（而非仅看磁盘文件）核实 8084 站点已经加载且转发目标正确。预期可以看到 `listen 8084;`、`access_log /var/log/nginx/access.log course_proxy;`、`proxy_pass http://127.0.0.1:59999;` 及 `proxy_connect_timeout 2s;`。

```bash
sudo ss -ltnp | grep -E ':(8084|59999)\b'
```

再次查询 `8084` 和 `59999` 两个端口当前的监听进程，与部署前基线对比，确认反向代理端口和上游端口的实际状态。预期输出中能看到 `8084` 由 `nginx` 进程监听，但完全没有 `59999` 的监听行。

```bash
systemctl status course-backend.service --no-pager; echo "status_rc=$?"
```

查看上游后端服务 `course-backend.service` 的运行状态（`--no-pager` 避免进入分页），并紧接着打印 `systemctl` 的退出码。此步用来确认后端服务确实处于未启动状态。预期显示 `Active: inactive (dead)` 且 `status_rc=3`（服务未运行时退出码为 `3`，属正常现象）。

### 3.2 对比经代理与直连上游的请求结果

对照 1.1 节的双路径排查示意图，下面分别通过 nginx `8084`（路径一）和直连 `59999`（路径二）发起请求，以区分“代理层是否存活”与“上游端口是否监听”。

```bash
curl -i --max-time 5 http://127.0.0.1:8084/; echo "exit=$?"
```

向 nginx 监听的 `8084` 端口发起 HTTP 请求，`-i` 同时输出响应头和正文，`--max-time 5` 限制最长等待 5 秒，末尾打印 `curl` 退出码。用于复现客户端实际看到的 `502` 响应并核对响应头中的 `Server` 字段。预期返回 `HTTP/1.1 502 Bad Gateway`、`Server: nginx/...` 和 502 错误页，由于客户端正常收到了 HTTP 响应，因此输出 `exit=0`。

```bash
for i in 1 2; do curl -sS -o /dev/null -w "第${i}次请求 HTTP=%{http_code}\n" --max-time 5 http://127.0.0.1:8084/; done
```

连续向 `8084` 补发两次 HTTP 请求，丢弃响应正文并仅打印每次的状态码。加上 `setup.sh` 自检和上一条请求，5 分钟内会产生至少 4 条 502 日志，便于任务三在 Grafana 曲线图中观察明显计数。预期连续打印两行 `HTTP=502`。

```bash
curl -i --max-time 3 http://127.0.0.1:59999/; echo "exit=$?"
```

绕过 nginx，直接向配置中的上游地址 `127.0.0.1:59999` 发起请求并打印退出码。通过与经 8084 的结果对照，可以直接验证问题出在上游端口本身而非代理层。预期立即报错 `Failed to connect to 127.0.0.1 port 59999 ... Connection refused`，并输出 `exit=7`（`curl` 退出码 `7` 表示无法建立连接）。

**实验记录 2：首次故障现象与双路径对比**

| 检查/测试项 | 执行命令 | 本机实测输出与状态码/退出码 | 说明的事实 |
| :--- | :--- | :--- | :--- |
| 查询起点 `START` | `echo "$START"` | `2026-12-10 08:18:50` | 标记本次故障复现起始时刻 |
| 反代配置 | `nginx -T`（8084 片段） | `server` 块内可见 `listen 8084;`、`server_name _;`、`access_log /var/log/nginx/access.log course_proxy;`、`proxy_pass http://127.0.0.1:59999;`、`proxy_connect_timeout 2s;`、`proxy_read_timeout 5s;` | 生效配置确认 8084 转发到 59999 |
| 端口监听 | `sudo ss -ltnp` | 仅一行：`LISTEN 0 511 0.0.0.0:8084 0.0.0.0:* users:(("nginx",pid=7967,fd=15),("nginx",pid=7966,fd=15),("nginx",pid=7535,fd=15))`，没有任何 59999 行 | 代理端口在监听，上游端口无进程监听 |
| 后端服务状态 | `systemctl status course-backend.service` | `Active: inactive (dead)`，`Loaded: ...; disabled`，`status_rc=3` | 上游服务确实未启动（退出码 3 属未运行时的正常返回） |
| 经代理访问 | `curl -i http://127.0.0.1:8084/` | `HTTP/1.1 502 Bad Gateway`、`Server: nginx/1.24.0 (Ubuntu)`、`Content-Length: 166`、正文为 nginx 的 `<center><h1>502 Bad Gateway</h1></center>` 页面、`exit=0` | 客户端拿到了由 nginx 生成的 502（第一段连接正常） |
| 直连上游 | `curl -i http://127.0.0.1:59999/` | `curl: (7) Failed to connect to 127.0.0.1 port 59999 after 0 ms: Couldn't connect to server`、`exit=7` | 上游端口无进程监听，第二段连接建立失败 |

**截图 1：502 故障复现与双路径对比证据。** 在一张图中呈现 8084 反代配置（含 `proxy_pass http://127.0.0.1:59999`）、`ss -ltnp` 端口监听对比（8084 有 `nginx`、59999 无监听）、经 8084 返回 `502 Bad Gateway`，以及直连 59999 报错 `Connection refused`（`exit=7`）；允许将多段终端输出拼为一张图。

![故障状态下的反代配置、端口监听与双路径对照](imgs/lab13-502-fault.png)

> **阶段结论要求**：本任务只记录观察到的配置、端口和响应事实，暂不启动后端服务，也不运行 `restore.sh`。

---

## 四、任务二：从配置与本机日志确定故障原因

任务一取得了客户端看到的 502 现象和端口状态。故障发生时，一次发往 `8084` 的请求会在本机三处留下相互印证的记录，并通过既有采集链路送入 Grafana / Loki：

![一次 502 请求的本机三处证据与 Grafana / Loki 双流采集链路](../../homework/Lab13/assets/lab13-log-flow.png)

接下来按 **error.log → access.log → 后端服务 journal** 的顺序，逐一提取原始证据。

### 4.1 从 `error.log` 提取上游连接失败原因

**操作位置：Ubuntu SSH 终端。**

```bash
sudo grep '59999' /var/log/nginx/error.log | tail -n 5
```

在 `/var/log/nginx/error.log` 中筛选包含 `59999` 的错误记录，并只取最后 5 条。这样做可以直接找出 nginx 向 `59999` 发起连接失败时写入的底层内核错误，避免被其他历史告警干扰。预期输出多条包含 `connect() failed (111: Connection refused) while connecting to upstream` 与 `upstream: "http://127.0.0.1:59999/"` 的错误行。

下面仅展示字段格式，**不是本次实验的答案**：

```text
2026/12/17 14:21:03 [error] 12345#12345: *7 connect() failed (111: Connection refused) while connecting to upstream, client: 127.0.0.1, server: _, request: "GET / HTTP/1.1", upstream: "http://127.0.0.1:59999/", host: "127.0.0.1:8084"
```

实际日志通常在一行内显示，重点核对以下字段：

| 字段 | 含义 |
| :--- | :--- |
| `connect() failed (111: Connection refused)` | nginx 尝试与上游建立 TCP 连接失败，内核返回错误码 `111 (ECONNREFUSED)` |
| `while connecting to upstream` | 失败发生在“连接上游”阶段，尚未进入发送请求或等待上游响应阶段 |
| `client: 127.0.0.1` | 发起请求的客户端地址 |
| `request: "GET / HTTP/1.1"` | 触发转发失败的具体请求行 |
| `upstream: "http://127.0.0.1:59999/"` | nginx 实际尝试连接的上游完整地址 |
| `host: "127.0.0.1:8084"` | 客户端访问的 Host 与端口 |

### 4.2 从 `access.log` 核对请求状态与上游字段

```bash
sudo grep 'server_port=8084' /var/log/nginx/access.log | tail -n 5
```

在 `/var/log/nginx/access.log` 中按 `server_port=8084` 筛选出本实验反代站点的访问记录，并显示最后 5 条。用于将对外返回的 `502` 状态码、转发目标字段与上一节 `error.log` 的时间戳一一对应（`setup.sh` 为 8084 站点定义了自定义格式 `course_proxy`，在标准格式末尾附加了 `server_port`、`upstream` 和 `us`）。预期输出若干条包含 `"GET / HTTP/1.1" 502`、`server_port=8084`、`upstream=127.0.0.1:59999` 和 `us=502`（或 `us=-`）的访问日志。

典型输出格式如下（**仅作格式说明，不要照抄示例时间**）：

```text
127.0.0.1 - - [17/Dec/2026:14:21:03 +0800] "GET / HTTP/1.1" 502 157 "-" "curl/8.5.0" server_port=8084 upstream=127.0.0.1:59999 us=502
```

对比 4.1 节与 4.2 节的时间戳，可以看到同一秒内 `error.log` 记下了连接被拒原因，`access.log` 记下了对外返回的 502 结果。

### 4.3 检查上游后端服务日志

```bash
sudo journalctl -b -u course-backend.service --since "$START" -o short-iso --no-pager
```

查询本次开机周期（`-b`）中、自实验起点 `START` 以来 `course-backend.service` 的 systemd journal 日志，并以带日期和时区的 `short-iso` 格式直接输出。这样做是为了从上游服务一侧做交叉核验，确认 502 期间后端是否启动或收到过请求。由于服务尚未启动，预期输出 `-- No entries --`。

**实验记录 3：本机日志与后端状态**

| 证据项 | 本机实测原文或结果 |
| :--- | :--- |
| `/var/log/nginx/error.log` 一条完整原文（含时间、`111: Connection refused` 与 `upstream`） | `2026/12/10 08:18:51 [error] 7967#7967: *1 connect() failed (111: Connection refused) while connecting to upstream, client: 127.0.0.1, server: _, request: "GET / HTTP/1.1", upstream: "http://127.0.0.1:59999/", host: "127.0.0.1:8084"` |
| `/var/log/nginx/access.log` 同一时刻的一条完整原文（含 `502`、`server_port=8084`、`upstream=`、`us=`） | `127.0.0.1 - - [10/Dec/2026:08:18:51 +0800] "GET / HTTP/1.1" 502 166 "-" "curl/8.5.0" server_port=8084 upstream=127.0.0.1:59999 us=502` |
| 两份日志的时间与上游地址是否对应 | 对应。两份日志都落在 `2026-12-10 08:18:51`（error.log 用 `2026/12/10 08:18:51` 本地时间，access.log 用 `10/Dec/2026:08:18:51 +0800`），上游地址同为 `127.0.0.1:59999`；`tail -n 5` 时 error.log 共 4 条 `*1/*3/*5/*7`、access.log 共 4 条 `502`，条数与 `setup.sh` 自检 1 次加 3.2 节 3 次手动请求完全对应 |
| `journalctl -u course-backend.service --since "$START"` 的实际输出 | `-- No entries --` |

**问题 2**：为什么 `access.log` 只能看到一行 `502`，而 `error.log` 能明确指出 `111: Connection refused` 和 `http://127.0.0.1:59999/`？排查 502 故障时，这两份日志分别用于回答什么问题？

> 答：两份日志的写入位置和职责不同。
>
> `access.log` 是**面向请求**的日志：nginx 每处理完一个请求写一行，字段由 `log_format` 固定（本次 8084 站点使用自定义格式 `course_proxy`），内容是 `$remote_addr`、`$time_local`、`$request`、`$status`、`$body_bytes_sent`、`$http_user_agent` 以及附加的 `server_port=$server_port upstream=$upstream_addr us=$upstream_status`。这些字段都是**结果性摘要**，其中没有任何一个字段用于承载"为什么失败"；`$upstream_addr` 只记录转发目标地址，`$upstream_status` 记录上游返回的状态码（连接都没建立、上游没有返回状态码时，nginx 用自己生成的 502 填充，本实验实测即为 `us=502`），内核 errno 无处存放。因此一个失败请求在 `access.log` 里只能是"一行 502"。
>
> `error.log` 是**面向 nginx 自身与上游通信**的日志：只有在 nginx 内部出现异常或与上游交互失败时才写，且会带上错误级别、进程 `pid#tid`、连接编号 `*N`、错误阶段短语和内核错误码，即 `connect() failed (111: Connection refused) while connecting to upstream`，并额外附上 `client:`、`request:`、`upstream:`、`host:` 四个上下文。所以它能直接指认"失败发生在连接阶段、原因是 `ECONNREFUSED`、尝试连接的是 `http://127.0.0.1:59999/`"。
>
> 排查时的分工是：`access.log` 回答**"对外发生了什么"**——哪些请求失败、失败比例、涉及哪个 Host / 端口 / 上游、影响的时间范围，适合做统计与告警（例如本实验 5 分钟 502 计数）；`error.log` 回答**"为什么失败"**——是连接被拒（502）、连接/响应超时（504），还是上游返回了非法响应，以及具体的内核错误码和上游地址。两者必须配合：只有 `access.log` 知道"有 502 但不知道为什么"，只有 `error.log` 知道"有拒绝但不知道影响了多少请求、持续多久"，再叠加后端 `journal` 才能确认请求是否到达业务代码。

> **阶段结论要求**：任务二完成后，应能够将“对外返回 502”“连接 59999 被拒”“后端服务无运行日志”三项独立证据对应到同一时间段，而不是仅凭其中一条下结论。

---

## 五、任务三：在集中平台核对同一次故障

任务二已经在本机完成了故障归因。本任务检验 Lab5 建立的采集链路是否同步收到了 nginx 的访问日志与错误日志，并练习按时间窗口统计 502 次数。

### 5.1 采集路径说明

本实验沿用第四节示意图中的双流采集路径：nginx `8084` 写入 `/var/log/nginx/access.log` 与 `/var/log/nginx/error.log`，由 Alloy 分别以 `job="nginx_access"` 和 `job="nginx_error"` 采集到 Loki，再通过 Grafana Explore 查询。

如果后文在 Grafana 中查不到某一个流，应按本机文件 → Alloy 服务状态与权限 → Loki 数据源与时间范围的顺序分段排查，不要直接认为本地没有写入日志。

### 5.2 在 Grafana 中查询 `nginx_error` 与 `nginx_access`

**操作位置：Windows 浏览器。**

打开 `http://虚拟机IP:3000` 登录 Grafana，进入 **Explore → Loki 数据源 → Code**，将右上角时间范围调整为 **Last 15 minutes**（或覆盖本次 `START` 的实际时段）。

```logql
{job="nginx_error"} |= "59999"
```

在 `nginx_error` 日志流中筛选包含 `59999` 的错误记录（也可用 `{job="nginx_error"} |= "connect() failed"` 交叉核对），用于验证本机 `/var/log/nginx/error.log` 的连接拒绝记录已成功采集到集中平台。预期查出与 4.1 节对应的错误日志，展开后标签显示 `job="nginx_error"`、`filename="/var/log/nginx/error.log"` 及本人 `host`。

```logql
{job="nginx_access"} |= "server_port=8084"
```

在 `nginx_access` 日志流中筛选 8084 反代站点的全部访问日志，用于核对 8084 站点的流量是否完整入库且与 Lab6、Lab8 的其他端口区分开。预期显示本次访问 8084 的所有记录，展开后可见 `job="nginx_access"`、`filename="/var/log/nginx/access.log"` 和本人 `host`。

```logql
{job="nginx_access"} |= "server_port=8084" |= " 502 "
```

在上一条查询基础上叠加正文过滤 `|= " 502 "`（前后保留空格，避免误匹配字节数或时间戳里的 `502`），只保留 8084 端口的 502 失败请求。预期结果仅包含状态码为 `502` 且带有 `upstream=127.0.0.1:59999` 的记录，时间与 4.2 节本机记录一致。

### 5.3 统计 5 分钟窗口内的 502 次数

在同一个 Explore 查询框中执行以下 Range 查询（在下方 **Options** 中确认 **Query type** 为 **Range**）：

```logql
sum(count_over_time({job="nginx_access"} |= "server_port=8084" |= " 502 " [5m]))
```

使用 `count_over_time(... [5m])` 统计图上每个时间点往前 5 分钟内 8084 端口命中的 502 日志条数，并用 `sum(...)` 汇总成一条时序曲线，用于观察 502 的集中爆发趋势并为后续告警阈值提供依据。结合 `setup.sh` 自检和 3.2 节的 3 次手动请求，故障时段曲线预期出现 4 左右的读数（若重复测过则数值更高，按实测记录即可）。

**实验记录 4：平台核对结果**

| 项目 | 实际结果 |
| :--- | :--- |
| Grafana 查询时间范围 | 最近 1 小时（覆盖 `START` = 08:18:50 起的整个故障时段，截图右上角时间选择器为 `Last 1 hour`） |
| 查询 `nginx_error` 使用的 LogQL 及一条真实原文 | `{job="nginx_error"} |= "59999"`，命中 7 条（`Total: 7`）。一条原文：`2026-12-10 08:18:51.629 ERROR 2026/12/10 08:18:51 [error] 7967#7967: *7 connect() failed (111: Connection refused) while connecting to upstream, client: 127.0.0.1, server: _, request: "GET / HTTP/1.1", upstream: "http://127.0.0.1:59999/", host: "127.0.0.1:8084"` |
| 展开 `nginx_error` 与 `nginx_access` 日志看到的 `job`、`filename`、`host` 标签 | `nginx_error`：`job="nginx_error"`、`filename="/var/log/nginx/error.log"`、`host="hn-VMware-Virtual-Platform"`、`service_name="nginx_error"`、`detected_level="error"`；`nginx_access`：`job="nginx_access"`、`filename="/var/log/nginx/access.log"`、`host="hn-VMware-Virtual-Platform"`、`service_name="nginx_access"` |
| 筛选 8084 的 502 记录使用的完整 LogQL | `{job="nginx_access"} |= "server_port=8084" |= " 502 "`（返回 4 条 `us=502`、`upstream=127.0.0.1:59999` 的记录，时间均为 08:18:51） |
| `count_over_time(... [5m])` 曲线读数与对应时间 | `sum(count_over_time({job="nginx_access"} |= "server_port=8084" |= " 502 " [5m]))`。故障复现阶段在 08:19:00 读数为 **4**（`setup.sh` 自检 1 次 + 3.2 节 3 次手动请求），与预期一致；随后任务四的验证请求使同一 5 分钟窗口在 08:20:00 升到 6、08:20:30 升到 7，之后随窗口滑动依次回落为 3、3、1 |

如果查询结果为空，应如实记录本机文件是否存在对应行、Alloy 权限与状态以及排查到的环节，不得编造平台查询结果。

**截图 2：本机双日志与集中平台查询证据。** 在一张图中展示本机 `/var/log/nginx/error.log` 中的 `connect() failed (111: Connection refused)` 与 `/var/log/nginx/access.log` 中的 `502` 记录，以及 Grafana Explore 查询 `nginx_error` 或 `nginx_access`（可见查询语句、时间范围和结果）的画面；允许将终端和浏览器拼为一张图。

![本机 nginx 双日志与 Grafana/Loki 联动查询结果](imgs/lab13-logs-loki.png)

---

## 六、任务四：保持代理配置不变，启动上游并完成正反验证

### 6.1 确定对照条件

前面的证据指向“上游 `127.0.0.1:59999` 未监听”。为了确认这就是导致 502 的直接原因，验证过程中保持以下条件不变：

- nginx 配置文件 `/etc/nginx/sites-available/course-proxy.conf` 不做任何修改；
- `listen 8084`、`proxy_pass http://127.0.0.1:59999` 和各项超时参数保持不变；
- 不重启或重载 nginx。

**本次只改变上游服务 `course-backend.service` 的运行状态**，按以下三态对照完成验证：

![任务四控制变量三态验证](../../homework/Lab13/assets/lab13-control-verify.png)

验证前请确认任务一至任务三的记录和前两张截图已保存完整。

### 6.2 启动上游服务并验证 200 恢复

**操作位置：Ubuntu SSH 终端。**

在同一个 SSH 会话中逐条执行以下命令：

```bash
FIX_START="$(date '+%F %T')"
```

记录开始修复的时间起点并存入变量 `FIX_START`，用于把修复验证阶段与前文故障阶段（`START`）在日志查询和时间线上明确分开。赋值命令无文字输出。

```bash
echo "$FIX_START"
```

打印 `FIX_START` 的具体值以便抄录进实验记录 5。预期输出一行当前日期与时间。

```bash
sudo systemctl start course-backend.service
```

以管理员权限启动上游 HTTP 后端服务 `course-backend.service`。这是本次控制变量验证中唯一改变的条件，不动 nginx 任何配置。启动成功后无文字输出。

```bash
systemctl status course-backend.service --no-pager
```

检查 `course-backend.service` 启动后的运行状态，确认后端进程没有启动即崩溃。预期显示 `Active: active (running)`，主进程为 `/usr/bin/python3 /usr/local/bin/course-backend.py`。

```bash
sudo ss -ltnp | grep -E ':(8084|59999)\b'
```

复查 `8084` 和 `59999` 两个端口的监听情况，验证后端服务已经真实绑定在 `127.0.0.1:59999` 上。预期同时看到 `8084`（`nginx`）和 `127.0.0.1:59999`（`python3`）两行 `LISTEN` 记录。

```bash
curl -i --max-time 3 http://127.0.0.1:59999/
```

先绕过 nginx 直接请求上游 `59999` 端口，按照线上排查顺序先确认上游自身能够正常返回响应，再验证代理转发。预期返回 `HTTP/1.0 200 OK` 和正文 `course backend ok`。

```bash
curl -i --max-time 5 http://127.0.0.1:8084/
```

再经过 nginx `8084` 反向代理发起相同请求，验证在不改代理配置的前提下整条反向代理链路已经恢复。预期返回 `HTTP/1.1 200 OK`、`Server: nginx/...` 以及正文 `course backend ok`。

```bash
sudo grep 'server_port=8084' /var/log/nginx/access.log | tail -n 5
```

查看 `access.log` 中最近 5 条 8084 站点记录，核对修复后的访问日志状态码与上游状态字段变化。预期末尾出现新行，包含 `"GET / HTTP/1.1" 200`、`server_port=8084` 和 `upstream=127.0.0.1:59999 us=200`。

```bash
sudo grep '59999' /var/log/nginx/error.log | tail -n 3
```

查看 `error.log` 中最近 3 条含 `59999` 的记录，确认启动后端后不再产生新的连接拒绝报错。预期只保留 `FIX_START` 之前的旧错误记录（历史证据不要删除），没有新增 `FIX_START` 之后的 `connect() failed`。

```bash
sudo journalctl -b -u course-backend.service --since "$FIX_START" -o short-iso --no-pager
```

读取 `FIX_START` 之后上游后端服务的 journal 输出，与 4.3 节故障时的空日志形成前后对照，证实后端确实收到了请求。预期看到 `listening on 127.0.0.1:59999` 以及对应 `GET /` 的 `status=200` 记录。

回到 Grafana Explore 重新运行 `{job="nginx_access"} |= "server_port=8084"`，等待 10～15 秒后也会看到最新的 `200` 记录。

### 6.3 停止上游服务，确认 502 复现

只验证“启动后变 200”还不足以排除偶然因素。继续保持 nginx 配置不变，逐条执行以下命令完成反向验证：

```bash
sudo systemctl stop course-backend.service
```

主动停止上游后端服务 `course-backend.service`，将唯一变量还原为“上游未运行”，以便检验故障是否随之复现。执行成功后无文字输出。

```bash
sudo ss -ltnp | grep 59999 || echo '59999 已停止监听'
```

检查 `59999` 端口是否已随服务停止而释放，确保没有残留进程继续监听。预期输出 `59999 已停止监听`。

```bash
curl -i --max-time 5 http://127.0.0.1:8084/
```

再次经 nginx `8084` 端口发起请求，验证后端停止后 502 是否立刻回来。预期再次返回 `HTTP/1.1 502 Bad Gateway`；正反两次变化都在代理配置不变的条件下发生，说明 `502` 与上游端口是否监听存在直接因果关系。

**实验记录 5：修复前后与反向验证对照**

| 对照项 | 故障期间实测 | 启动后端修复后实测 | 停后端反向验证实测 |
| :--- | :--- | :--- | :--- |
| 对应时间点（`START` / `FIX_START` / 反向验证时刻） | `2026-12-10 08:18:50`（`START`） | `2026-12-10 08:20:23`（`FIX_START`） | `2026-12-10 08:20:25` |
| `course-backend.service` 状态 | `inactive (dead)` | `active (running)`，`Main PID: 8776 (python3)`，`ExecStart=/usr/bin/python3 /usr/local/bin/course-backend.py` | `inactive (dead)`（`systemctl stop` 后） |
| `ss -ltnp` 中 `59999` 端口监听情况 | 无监听（仅有 8084 的 `nginx` 行） | `LISTEN 0 5 127.0.0.1:59999 0.0.0.0:* users:(("python3",pid=8776,fd=3))` | `59999 已停止监听` |
| 直连 `http://127.0.0.1:59999/` 结果 | `curl: (7) Failed to connect ... Connection refused`（`exit=7`） | `HTTP/1.0 200 OK`，`Server: BaseHTTP/0.6 Python/3.12.3`，正文 `course backend ok` | 不适用 |
| 经 `http://127.0.0.1:8084/` 状态行与正文 | `HTTP/1.1 502 Bad Gateway`（nginx 502 页面） | `HTTP/1.1 200 OK`，`Server: nginx/1.24.0 (Ubuntu)`，正文 `course backend ok` | `HTTP/1.1 502 Bad Gateway`（`Date: Thu, 10 Dec 2026 00:20:26 GMT`） |
| `access.log` 对应状态码与 `us=` 值 | `502` / `us=502`（`166` 字节） | `200` / `us=200`（`18` 字节，`upstream=127.0.0.1:59999`） | `502` / `us=502`（`166` 字节） |
| `course-backend.service` journal 是否记到请求 | 无记录（`-- No entries --`） | 记到 `listening on 127.0.0.1:59999` 以及两条 `client=127.0.0.1 request="GET /" status=200` | 不适用 |

> **补充说明（实测细节）**：第一次执行 `sudo systemctl start` 后立刻发起 `curl` 时仍得到了一次 `502`（08:19:39、`*9`）。原因是 `course-backend.py` 从进程创建到真正 `bind(127.0.0.1:59999)` 约有 1 秒的解释器启动时间，`Type=simple` 的服务在 `fork` 后即返回，此刻端口尚未监听。用 `systemctl status` 确认 `active (running)` 并等端口就绪后重测即返回 `200`。这条现象本身也印证了结论：**502 只取决于 59999 是否已经处于 `LISTEN` 状态**，与 nginx 配置无关；生产环境因此需要"就绪探针"而不是"进程存在"作为发布判断依据。

**问题 3**：如果排查中确认后端进程正在运行，但经过 nginx 访问仍然返回 `502 Bad Gateway`，可能有哪些原因？至少列出两种，并说明各自的检查方法。

> 答：进程存在于进程表，只说明"进程活着"，不等于"端口在监听且能正常对话"。以下四类原因都能在进程还在的情况下产生 502，且都发生在"代理 → 上游"这一段。
>
> **① 监听地址/协议族与 `proxy_pass` 不匹配。** 后端可能只绑定了 `::1`（IPv6 回环）或某个具体网卡地址，而 `proxy_pass` 指向 `127.0.0.1`；也可能端口号改过，而 nginx 仍指向旧端口。此时进程正常运行，但对 `127.0.0.1:59999` 的连接仍会被 `RST`。
> 检查方法：`sudo ss -ltnp | grep <端口>` 看 `Local Address:Port` 究竟绑在哪个地址（是 `127.0.0.1:59999`、`[::1]:59999` 还是 `0.0.0.0:59999`）；再用 `curl -i --max-time 3 http://127.0.0.1:59999/` 和 `curl -i --max-time 3 http://[::1]:59999/` 分别直连对比，哪个通就说明绑定地址问题；同时用 `sudo nginx -T | grep proxy_pass` 复核上游目标是否与实际监听一致。
>
> **② 进程在但尚未 bind 完成（假活/启动中）。** 进程刚被拉起、还在初始化（加载依赖、连接数据库、预热缓存），端口尚未 `listen`；systemd `Type=simple` 又会在 `fork` 后立即把服务标记为 `active (running)`。本实验 08:19:39 那次 `502` 就是这个情形。
> 检查方法：`systemctl status` 看 `Active` 只是必要非充分条件，必须配合 `ss -ltnp | grep 59999` 确认已出现 `LISTEN`，并用 `curl -i http://127.0.0.1:59999/` 直连确认能返回 200；`sudo journalctl -b -u course-backend.service -n 50 -o short-iso` 看应用是否打印了"listening on ..."之类的就绪日志。
>
> **③ 端口在监听，但上游返回非法响应或中途断开。** 后端监听正常，但响应不是合法的 HTTP 报文（例如误把 HTTP 端口做成了裸 TCP 服务、返回残缺的响应头），或者处理请求过程中崩溃/被 `kill`，连接被 `reset`。这类 502 的上游是"连上了但没谈成"。
> 检查方法：`sudo grep -E 'upstream prematurely closed connection|invalid header|reset by peer|upstream sent' /var/log/nginx/error.log | tail -n 5`，错误短语会是 `while reading response header from upstream` 或 `upstream prematurely closed connection` 而不是 `while connecting to upstream`；同时直连上游用 `curl -v` 看响应是否完整，并对照后端 journal 是否有异常堆栈或 oom/重启记录（`systemctl show -p NRestarts course-backend.service`）。
>
> **④ 代理侧解析或权限问题导致连不上。** 若 `proxy_pass` 写的是域名，可能 DNS 解析失败或解析到错误地址；若上游在另一台主机，可能被防火墙/安全组拦截，或本机 SELinux/AppArmor 拒绝 nginx 建立出站连接（此时 `error.log` 常见 `(13: Permission denied)`）。
> 检查方法：`sudo nginx -T | grep -n proxy_pass` 核对目标写法；`getent hosts <域名>` 验证解析；`sudo grep -E 'no live upstreams|host not found|Permission denied|timed out' /var/log/nginx/error.log | tail -n 5` 区分"解析失败 / 被拒 / 超时"；跨主机场景再用 `nc -vz <上游IP> <端口>` 从 nginx 所在主机验证连通性。
>
> 归纳一句：**502 的定位顺序应当是"先直连上游确认上游自身是否 200，再看 error.log 的失败阶段短语（connecting / reading response header），最后核对 proxy_pass 的目标与监听地址是否一致"**，而不是先怀疑 nginx 配置写错。

**截图 3：修复验证与反向验证证据。** 在一张图中呈现启动 `course-backend.service` 后 `ss -ltnp` 显示 `59999` 由 `python3` 监听、直连 59999 与经 8084 均返回 `200 OK`（`course backend ok`）、`access.log` 出现 `200` 记录，以及停掉后端后 8084 重新返回 `502 Bad Gateway` 的输出；允许拼图。

![启动后端恢复 200 及停后端反向验证 502 证据](imgs/lab13-fix.png)

### 6.4 清理环境

确认三张截图和所有实验记录已保存后，逐条执行以下命令清理实验配置和服务：

```bash
cd ~/Lab13
```

切换到存放恢复脚本的 `~/Lab13` 目录，确保能够正确找到同目录下的 `restore.sh` 和 `lablib.sh`。执行成功后无文字输出。

```bash
sudo bash restore.sh
```

以管理员权限执行恢复脚本：停止并删除 `course-backend.service` 与 `/usr/local/bin/course-backend.py`，移除 8084 反向代理配置并重载 nginx，同时保留 `/var/log/nginx/access.log`、`error.log` 和 Loki 中的历史记录以便复盘。预期输出 `[Lab13]` 清理完成提示，不报错。

```bash
systemctl is-active nginx
```

核查清理并重载配置后主 `nginx` 服务是否仍处于正常运行状态，确保本次清理没有影响虚拟机原有的 Web 服务。预期输出 `active`。

```bash
sudo ss -ltnp | grep -E ':(8084|59999)\b' || echo '8084 与 59999 已释放'
```

检查 `8084` 和 `59999` 两个实验端口是否均已不再监听，确认环境已恢复到实验前基线状态。预期输出 `8084 与 59999 已释放`。

**实验记录 6：清理结果**

> `restore.sh` 的执行输出（`2026-12-10 08:27:19`）：
>
> ```text
> [Lab13] 已删除实验新建的 /etc/nginx/sites-available/course-proxy.conf
> [Lab13] 已删除实验新建的 /etc/nginx/sites-enabled/course-proxy.conf
> [Lab13] 已删除实验新建的 /usr/local/bin/course-backend.py
> [Lab13] 已删除实验新建的 /etc/systemd/system/course-backend.service
> nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
> nginx: configuration file /etc/nginx/nginx.conf test is successful
> [Lab13] 已停止并移除 course-backend.service，已移除 8084 反向代理配置并重载 nginx。
> [Lab13] 保留 /var/log/nginx/access.log、/var/log/nginx/error.log 及 Loki 中的历史日志。
> ```
>
> 清理后 `nginx` 状态与 `8084`/`59999` 端口检查结果：
>
> ```text
> $ systemctl is-active nginx
> active
> $ sudo ss -ltnp | grep -E ':(8084|59999)\b' || echo '8084 与 59999 已释放'
> 8084 与 59999 已释放
> ```
>
> 说明：`restore.sh` 执行当下的 `ss` 仍能看到 `0.0.0.0:8084`，因为 `systemctl reload nginx` 后旧的 worker 进程（`pid=7967`、`7966`）会继续服务已建立的连接，等其优雅退出后才释放监听套接字。`2026-12-10 08:27:42` 复查时 8084 已无监听、`nginx -T` 中也不再出现 8084 站点，主 `nginx` 服务保持 `active`，环境回到实验前基线。

---

## 七、任务五：整理事件时间线与完整证据链

本任务不再执行新测试，使用任务一至任务四已经取得的实测记录进行整理。

### 7.1 按时间线组织故障与验证过程

按实际发生顺序填写下表；每行时间取日志或终端记录中的真实时刻，不要照抄文档示例。

| 顺序 | 实际时刻 | 证据来源 | 关键原文或实测摘要（保留端口、状态码、错误码或计数） |
| :--- | :--- | :--- | :--- |
| 1 | 2026-12-10 08:17–08:18（部署前基线） | 部署前基线（实验记录 1） | `hostname` = `hn-VMware-Virtual-Platform`；四个服务均 `active`；Loki `/ready` = `ready`；`nginx -t` 通过；`8084 与 59999 当前均无监听` |
| 2 | 2026-12-10 08:18:50–08:18:51 | `setup.sh` 与双路径测试（实验记录 2） | `START=2026-12-10 08:18:50`；`setup.sh` 写入 `course-proxy.conf` 并自检 `502（符合预期）`；8084 由 `nginx(pid=7967)` 监听、59999 无监听；经 8084 返回 `HTTP/1.1 502 Bad Gateway`、`Server: nginx/1.24.0`、`exit=0`；直连 59999 报 `Failed to connect ... Connection refused`、`exit=7` |
| 3 | 日志事件时刻 2026-12-10 08:18:51（本机与平台核对在 08:19–08:22 之间完成） | `error.log` / `access.log` / Loki（实验记录 3、4） | `error.log` 4 条 `connect() failed (111: Connection refused) while connecting to upstream`，`upstream: "http://127.0.0.1:59999/"`；`access.log` 4 条 `502 166 ... server_port=8084 upstream=127.0.0.1:59999 us=502`；后端 journal `-- No entries --`；Grafana `{job="nginx_error"} |= "59999"` 命中 `Total: 7`，5 分钟 502 计数在 08:19:00 读到 **4** |
| 4 | 2026-12-10 08:20:23–08:20:25 | 启动后端修复验证（实验记录 5） | `FIX_START=2026-12-10 08:20:23`；`course-backend.service` → `active (running)`，`Main PID: 8776 (python3)`；59999 出现 `LISTEN ... users:(("python3",pid=8776,fd=3))`；直连 59999 `HTTP/1.0 200 OK` + `course backend ok`；经 8084 `HTTP/1.1 200 OK` + `course backend ok`；`access.log` 记 `200 18 ... us=200`；后端 journal 记到 `listening on 127.0.0.1:59999` 与 `status=200` |
| 5 | 2026-12-10 08:20:25–08:20:26 | 停后端反向验证（实验记录 5） | 08:20:25 执行 `stop`，随后 `59999 已停止监听`；经 8084 再次返回 `HTTP/1.1 502 Bad Gateway`（`Date: ... 00:20:26 GMT`）；`access.log` 新增 `502 166 ... us=502`；整个过程中 `/etc/nginx/sites-available/course-proxy.conf` 未被修改、未 reload nginx |

### 7.2 使用 4W1R 概括本次故障

沿用 Lab3 的 4W1R 方法，将故障阶段的核心事实压缩为一行摘要，每一格都应能在前面的实验记录中找到原始依据：

- **When**：填写故障复现到修复前的实际时间范围，不直接用示例时间替代。
- **Where**：填写本人虚拟机主机名、nginx 代理端口 `8084` 及上游目标地址 `127.0.0.1:59999`。
- **Who**：区分发起请求的客户端（`127.0.0.1` / `curl`）、反向代理 `nginx` 和未启动的上游 `course-backend.service`。
- **What**：概括客户端请求 8084 后，nginx 按 `proxy_pass` 连接 `127.0.0.1:59999` 时被内核拒绝的过程。
- **Result**：填写对外返回的 `502`、`error.log` 中的 `111: Connection refused`，以及启动和停止上游后的对照结果。

| When（时间） | Where（主机、代理与上游） | Who（客户端、代理与上游） | What（请求与连接失败经过） | Result（状态码与对照结果） |
| :--- | :--- | :--- | :--- | :--- |
| 故障复现 2026-12-10 08:18:50 → 修复前 08:20:23（北京时区 UTC+8） | 主机 `hn-VMware-Virtual-Platform`；代理 `nginx` 监听 `0.0.0.0:8084`；上游目标 `127.0.0.1:59999`（本机回环，不经过 DNS） | 客户端 `curl/8.5.0`（源地址 `127.0.0.1`）→ 反向代理 `nginx`（`pid 7967/7966`）→ 未启动的上游 `course-backend.service` | 客户端请求 `GET / HTTP/1.1` 到 `127.0.0.1:8084`，第一段连接正常建立；nginx 按 `proxy_pass http://127.0.0.1:59999` 发起第二段连接，`59999` 无进程监听，内核立即回 `RST`，nginx 在 `while connecting to upstream` 阶段失败并生成 502 返回客户端 | 对外 `502`（4 条，`166` 字节）；`error.log` 4 条 `111: Connection refused`；`access.log` 4 条 `us=502`；后端 journal `-- No entries --`；Loki 5 分钟计数 4；启动上游后直连与经代理均 `200`（`us=200`），停上游后 502 立即复现 |

### 7.3 排除替代解释并给出完整结论

在得出最终归因前，先对照本次实测记录核查其他常见假设是如何被排除的：

| 替代假设 | 排除依据 |
| :--- | :--- |
| nginx 未运行或未监听 8084 | `ss -ltnp` 显示 8084 由 `nginx` 监听；`curl` 收到带 `Server: nginx` 头的 `502` 响应 |
| nginx 配置存在语法错误 | `sudo nginx -t` 通过，`nginx -T` 可见生效的 8084 配置块 |
| DNS 解析失败 | 客户端与 `proxy_pass` 均直接使用 `127.0.0.1`，不经过域名解析 |
| 防火墙丢包导致超时 | 本机回环通信；报错为立即返回的 `111: Connection refused`（502），而非等待超时（504） |
| 后端业务逻辑内部报错（500） | `course-backend.service` 未运行，journal 无任何请求记录，`error.log` 明确失败于 `connecting to upstream` |

本次调查的完整证据链如下：

```text
经 8084 访问返回 502（Server: nginx/1.24.0）且 8084 处于监听状态（nginx pid 7967）
→ 直连 59999 报 Connection refused（exit=7）且 59999 无进程监听
→ error.log 记录 connect() failed (111)、access.log 记录 502 与 upstream=127.0.0.1:59999 us=502、后端 journal 为空
→ 保持 nginx 配置不变，启动后端恢复 200 OK（us=200），停止后端 502 复现（08:20:26）
```

请结合自己的实测数据，用一段完整的文字回答两件事：① 本次 502 故障的根因与责任方是什么，靠哪些证据排除了 nginx 自身故障和后端 500；② 针对生产环境，给出至少三条防止“上游异常退出无人发现”或“代理先上线、后端未就绪”的具体措施。

**实验结论与监控建议**

> 答：
>
> **① 根因与责任方。** 本次 502 的根因是**上游服务未运行**：`course-backend.service` 处于 `inactive (dead)`，`127.0.0.1:59999` 没有任何进程监听，而 nginx 的 8084 站点按 `proxy_pass http://127.0.0.1:59999` 正常转发，于是第二段连接在 TCP 握手阶段被内核以 `RST` 拒绝（`ECONNREFUSED`，错误码 `111`），nginx 随后自行生成 `502 Bad Gateway` 返回给客户端。责任方是上游服务的部署与运行状态（进程没起来），**不是 nginx**，也不是后端业务逻辑。
>
> **② 排除 nginx 自身故障的依据。** 三重证据：其一，`sudo ss -ltnp` 显示 `0.0.0.0:8084` 由 `nginx`（pid 7967/7966/7535）监听，`curl` 也能拿到完整的 HTTP 响应（`exit=0`），说明第一段"客户端 → 代理"连接完全正常；其二，`sudo nginx -t` 为 `syntax is ok / test is successful`，`nginx -T` 中 8084 的 `server` 块与 `proxy_pass` 目标均符合预期，配置无误；其三，`error.log` 的失败阶段是 `while connecting to upstream`（连接上游阶段），而不是 worker 崩溃、配置解析错误或 `no live upstreams` 之类的代理内部错误，说明 nginx 正常工作并"如实报告"了连不上上游。
>
> **③ 排除"后端 500（业务报错）"的依据。** 500 的前提是请求已经进入业务代码，而这里：`course-backend.service` 状态为 `inactive (dead)`，`journalctl -b -u course-backend.service --since "$START"` 输出 `-- No entries --`，即后端从未启动、更没有收到过请求；同时 `access.log` 中 `us=502` 表示上游连状态码都没有返回（连接未建立），`error.log` 也只到 `connecting to upstream` 阶段，没有任何"响应头非法/上游提前断开"的记录。响应头 `Server: nginx/1.24.0 (Ubuntu)` 与 nginx 自带 502 页面进一步确认 502 由代理生成。最后用控制变量法闭环：全程不改 nginx 配置、不 reload，只把上游服务 `start`，直连与经代理立即变为 `200`＋`us=200`、后端 journal 出现 `status=200`；再把上游 `stop`，8084 立刻回到 `502`＋`us=502`。正向与反向两次变化都在代理配置不变的条件下发生，因果成立。
>
> **④ 面向生产的措施（针对"上游异常退出无人发现"与"代理先上线、后端未就绪"）。**
>
> 1. **用"就绪探针"而不是"进程存在"判断可用性，并接入编排。** 后端暴露 `/healthz`（返回 200 且校验关键依赖），systemd 用 `ExecStartPost` 轮询就绪或改用 `Type=notify`（应用 `sd_notify(READY=1)` 后才算 active），Kubernetes 场景配置 `readinessProbe`。本次实测已证明：进程 `active (running)` 但端口未 `bind` 的约 1 秒内，请求依然 502——仅看进程状态会漏判。
> 2. **发布顺序上"先探活直连、后切代理"，并把代理变更做成原子操作。** 变更流程中先 `curl -i http://127.0.0.1:59999/` 直连确认 200，再 reload nginx 或切流量；用 `proxy_next_upstream error timeout http_502;` 配合多实例与 `max_fails`/`fail_timeout` 做被动摘除（仅对幂等请求重试），避免单实例成为单点。
> 3. **把 5xx 变成可告警指标，而不是等用户投诉。** 基于 `nginx_access` 做 5 分钟 502 计数与 5xx 占比告警（本次 `sum(count_over_time(... |= " 502 " [5m]))` 读数从 0 跳到 4 就是可用的触发信号），并叠加 `nginx_error` 中 `connect() failed`（连接拒绝类，对应 502）与 `upstream timed out`（超时类，对应 504）的分类告警，让"是上游没起来"和"上游太慢"在告警标题上就能区分。
> 4. **服务自愈与最小可用性。** 给上游配置 `Restart=on-failure` 与 `RestartSec`（本次脚本刻意用 `Restart=no` 以便稳定复现，生产不应如此），并对关键服务加 `WatchdogSec` 心跳；同时用 `systemd` 的 `Requires=`/`After=` 或编排层的启动顺序约束，保证"代理对外可见"之前上游已就绪。
> 5. **保留可复核的日志证据链。** 让 `access.log` 使用带 `upstream`/`us` 的自定义格式（本实验的 `course_proxy`），并保证 Alloy 同时采集 `access.log` 与 `error.log`、`host` 标签可定位到具体实例；这样任意一次 502 都能在"对外结果（access）—内部原因（error）—业务是否收到（后端 journal）"三处交叉印证，避免把 502 笼统归因为"nginx 坏了"。

---

## 八、报告质量要求

本实验主要评价是否建立了**可复核的证据链**，而不是命令执行次数。

提交前逐项检查：

- [ ] 完整保留了模板原有的章节、表格、问答题和图片链接，没有删减结构。
- [ ] 部署前基线、双路径测试、本机双日志、后端日志、Grafana 查询和清理结果均填写本人实测值。
- [ ] `error.log` 与 `access.log` 的原文时间戳、端口和上游地址能够互相对应。
- [ ] 明确区分了 `500`、`502`、`503`、`504`，没有把 502 笼统归因为 nginx 故障。
- [ ] 修复验证与反向验证均在保持 nginx 配置不变的条件下完成，并有实际输出记录。
- [ ] 三张截图均来自本人虚拟机，文件名正确，关键字段清晰可读。
- [ ] 已执行 `restore.sh` 清理实验配置和服务，`nginx` 仍为 `active`，8084 与 59999 已释放。

**报告中不应使用文档示例代替实测结果。** 如某项在本人环境中未取得，应如实写明原因和排查过程，不补写未观察到的日志或数值。

---

## 九、常见问题与排查

| 现象 | 优先排查步骤 |
| :--- | :--- |
| `setup.sh` 提示找不到 `lablib.sh` 或 `backend.py` | 运行 `ls -1 ~/Lab13`，确认四个文件都在同一目录下后再执行。 |
| `setup.sh` 报 8084 或 59999 已被占用 | 执行 `sudo ss -ltnp \| grep -E ':(8084\|59999)\b'` 查看占用进程；若是旧实验残留，先执行 `sudo bash restore.sh` 再重跑。 |
| `curl http://127.0.0.1:8084/` 报 `Connection refused` 而非 502 | 依次检查 `sudo nginx -t`、`systemctl status nginx`、`sudo ss -ltnp \| grep 8084`，确认无误后重跑 `sudo bash setup.sh`。 |
| 启动 `course-backend.service` 后仍返回 502 | 检查 `systemctl status course-backend.service`、`sudo journalctl -u course-backend.service -n 20`、`sudo ss -ltnp \| grep 59999` 和直连 `curl -i http://127.0.0.1:59999/`。 |
| `nginx -t` 报 `duplicate "course_proxy"` | 执行 `sudo nginx -T 2>/dev/null \| grep -n 'log_format course_proxy'`，排查是否存在重复配置文件后重新测试。 |
| `access.log` 中缺少 `upstream=` 字段 | 检查 `/etc/nginx/sites-available/course-proxy.conf` 中的 `access_log` 是否使用了 `course_proxy` 格式，并确认已 `systemctl reload nginx`。 |
| Grafana 中查不到 `nginx_error` 或 `nginx_access` | 先核对本机 `/var/log/nginx/error.log` 和 `access.log` 是否有新行，再检查 `systemctl status alloy`、`sudo -u alloy head -n 1 /var/log/nginx/error.log` 以及 Grafana 时间范围。 |
| 停掉后端后 8084 没有变回 502 | 执行 `sudo ss -ltnp \| grep 59999` 和 `pgrep -af course-backend`，检查是否存在手动启动的残留进程。 |
| `START` 或 `FIX_START` 变为空 | SSH 重连后 Shell 变量会丢失，使用报告中保存的实际时间重新赋值，例如 `START="2026-12-17 14:20:00"`（仅格式示例）。 |

---

## 十、原理补充（操作完成后阅读）

### 10.1 反向代理的两段连接

在反向代理结构中，一次请求由两段独立的 TCP/HTTP 连接组成：

```text
客户端 curl ↔ nginx :8084 ↔ 上游 127.0.0.1:59999 (course-backend.py)
```

客户端只与 `8084` 建立连接；nginx 收到请求后，再作为客户端向 `proxy_pass` 指定的 `127.0.0.1:59999` 发起第二条连接。因此，只要客户端拿到带 `Server: nginx` 的 `502`，第一段连接就是通的；排查重点应放在第二段连接及上游进程本身。

### 10.2 `500`、`502`、`503`、`504` 的区别

四类 5xx 状态码在反向代理链路中的典型发生位置如下：

![500/502/503/504 在反向代理链路中的典型发生位置](../../homework/Lab13/assets/lab13-5xx-map.png)

| 状态码 | 常见生成方 | 上游是否收到请求 | 常见含义 |
| :--- | :--- | :--- | :--- |
| `500 Internal Server Error` | 上游后端 | 已收到 | 后端应用内部处理异常，应优先排查业务日志 |
| `502 Bad Gateway` | 反向代理（nginx） | 未收到，或返回了非法响应 | 代理连不上上游，或上游中途异常断开、返回无效 HTTP 响应 |
| `503 Service Unavailable` | 代理或后端 | 不一定 | 限流、维护、过载，或上游池中已无可用节点 |
| `504 Gateway Timeout` | 反向代理（nginx） | 通常已收到，或网络丢包 | 代理等待上游建连或返回响应超过超时阈值 |

### 10.3 `access.log`、`error.log` 与 `111: Connection refused`

`access.log` 面向每个 HTTP 请求记录一行结果摘要，适合统计状态码分布、来源、路径和上游地址；`error.log` 记录 nginx 内部错误与上游通信失败原因，适合查明为什么返回 502 或 504。

Linux 内核错误码 `111` 对应 `ECONNREFUSED`。与发往不可达地址或被防火墙丢包时出现的等待超时不同，`Connection refused` 是目标主机的协议栈立即发回 TCP `RST` 报文的结果，通常表示目标端口没有进程监听，或进程监听了其他网卡/协议族地址（例如只监听 IPv6 `::1` 而代理连接 `127.0.0.1`）。

### 10.4 上游健康检查与 502 告警（选读）

本小节不要求执行、作答或截图，供理解生产环境常见做法：

1. **主动健康检查**：负载均衡器或网关定期请求上游的 `/healthz` 接口，连续失败时自动将该节点从上游池摘除，减少真实请求命中异常实例。
2. **被动摘除与重试**：当 `upstream` 块配置了多个后端实例时，可配合 `max_fails`、`fail_timeout` 与 `proxy_next_upstream error timeout http_502;` 在健康节点间切换。重试通常只适合幂等请求（如 `GET`），非幂等写请求盲目重试可能造成重复操作；且单实例部署无法靠重试替代冗余。
3. **日志指标与告警**：可以基于 `nginx_access` 统计 5xx 比例或 5 分钟 502 次数，并结合 `nginx_error` 中 `connect() failed` 与 `upstream timed out` 的出现频次区分连接拒绝（502）与响应超时（504）。
4. **发布前探活**：变更流程中先直连新版本上游验证健康接口返回 200，再切换或重载代理配置，避免配置先生效而后端尚未就绪。

---

## 十一、提交要求

在课程仓库的个人目录中，最终提交结构必须为：

```text
学号姓名/
└── Lab13/
    ├── Lab13.md
    └── imgs/
        ├── lab13-502-fault.png
        ├── lab13-logs-loki.png
        └── lab13-fix.png
```

提交内容包括：

1. **`Lab13.md`**：填写任务一至任务五的全部实验记录（实验记录 1～6）、问题 1～3、时间线、4W1R、替代解释排除及实验结论与监控建议。
2. **`imgs/lab13-502-fault.png`**：展示 8084 反代配置（含 `127.0.0.1:59999`）、`ss` 端口监听对比、经 8084 返回 `502` 及直连 59999 报 `Connection refused`（`exit=7`）。
3. **`imgs/lab13-logs-loki.png`**：展示本机 `error.log` 的 `connect() failed (111: Connection refused)`、`access.log` 的 `502` 记录，以及 Grafana/Loki 查询结果。
4. **`imgs/lab13-fix.png`**：展示启动后端后的 `ss` 监听、直连与经 8084 返回 `200 OK`、`access.log` 的 `200` 记录，以及停后端后 8084 再次返回 `502` 的反向验证输出。

截图须为本人虚拟机环境的电脑截图，文字清晰可读，严禁手机拍屏。不需要、也不能将 `setup.sh`、`restore.sh`、`backend.py`、`lablib.sh` 或 `homework/Lab13/assets/` 中的文档示意图复制到个人提交目录。

PR 标题统一使用：

```text
[学号姓名]Lab13作业提交
```

**截止时间**：2026 年 12 月 17 日（星期四）24:00（北京时间），即 2026 年 12 月 18 日 00:00。推送时间及迟交计分规则按照[课程仓库 README 第 4 节](../../README.md#4-截止时间与迟交规则)执行。
