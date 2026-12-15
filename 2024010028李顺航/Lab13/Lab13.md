# Lab13：反向代理 502 故障定位与日志分析

> **班级**：24信息安全　**学号**：2024010028　**姓名**：李顺航
> **虚拟机主机名**：`lsh-VMware-Virtual-Platform`　**虚拟机 IP**：`192.168.164.128`　**Grafana**：`http://192.168.164.128:3000/`
> **前置实验**：Lab3（4W1R）、Lab5（Alloy、Loki 与 Grafana）、Lab6（nginx 访问日志与窗口统计）、Lab7（事件时间线）、Lab8（access.log 自定义格式分析）。
> **提交材料**：1 份 Markdown 报告、3 张截图。

---

## 一、实验背景与目标

### 1.1 实验问题

Lab12 处理的是本机访问外部域名时的 DNS 解析故障。进入 Web 服务场景后，请求往往不再直接到达业务程序，而是先经过反向代理（如 nginx），再由代理转发给上游后端。

当客户端收到 `502 Bad Gateway` 且响应头带有 `nginx` 时，容易把原因直接归结为 nginx 故障。实际上，能够返回 502 通常说明 nginx 仍在接收请求，问题往往出在代理到上游之间的连接或上游进程本身。反向代理链路包含两段独立的 TCP/HTTP 连接。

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

**证据使用原则**：报告中的主机名、时间、PID、端口监听、退出码、日志原文和统计读数均来自本人虚拟机的实际输出。

### 1.4 文件与运行环境

| 文件 | 用途 | 是否需要修改 |
| :--- | :--- | :---: |
| `setup.sh` | 备份原状，部署 8084 反代配置，安装 `course-backend.service`（暂不启动）并自检 502 | 否 |
| `restore.sh` | 停止并移除 `course-backend.service` 与后端脚本，移除 8084 配置并重载 nginx | 否 |
| `backend.py` | 监听 `127.0.0.1:59999` 的轻量 HTTP 后端，返回 `200 OK` 与 `course backend ok` | 否 |
| `lablib.sh` | 为上述脚本提供权限检查、服务检查和备份恢复等公共函数 | 否 |

四个文件已放置在虚拟机 `~/Lab13/` 目录下。

---

## 二、实验准备

### 2.1 创建个人报告目录

本机提交目录为 `桌面/Lab13/`，报告 `Lab13.md` 与截图目录 `imgs/` 均已在该目录下创建。

### 2.2 上传既有脚本

四个实验文件 `backend.py`、`lablib.sh`、`restore.sh`、`setup.sh` 已置于虚拟机 `~/Lab13/`，`ls -1` 可核对四件齐全。

### 2.3 核对运行条件并记录部署前基线

**实验记录 1：部署前基线**

| 检查项 | 本机实测值 |
| :--- | :--- |
| 本机主机名（`hostname` 输出） | `lsh-VMware-Virtual-Platform` |
| `nginx`、`alloy`、`loki`、`grafana-server` 运行状态 | 四项均为 `active` |
| Loki `/ready` 返回值 | `ready` |
| `/etc/alloy/config.alloy` 是否同时包含 `nginx/access.log` 与 `nginx/error.log` | 是；`access.log` 采集为 `nginx_access`，`error.log` 采集为 `nginx_error` |
| 部署前 `sudo nginx -t` 结果 | `syntax is ok`、`test is successful` |
| 部署前 `8084` 与 `59999` 端口监听情况 | 两个端口均无监听 |

**问题 1**：`500`、`502`、`503`、`504` 四类状态码分别表示哪一类错误？为什么代理返回 `502` 且底层报错为连接上游被拒时，可以判断请求没有进入后端业务代码？

> 答：
> - **500 Internal Server Error**：上游后端应用内部处理异常，请求通常已经到达后端，应优先排查业务日志。
> - **502 Bad Gateway**：反向代理（nginx）在作为客户端连接上游时失败，或上游返回了非法响应；上游一般尚未处理业务请求。
> - **503 Service Unavailable**：服务不可用，常见于限流、维护、过载或上游池中已无可用节点，代理或后端都可能产生。
> - **504 Gateway Timeout**：代理等待上游建连或等待响应超过超时阈值，上游通常已收到请求或网络存在丢包。
>
> 本次底层报错为 `connect() failed (111: Connection refused)`，发生在 nginx 与上游 **建立 TCP 连接** 的阶段，连接尚未建立，后端进程根本没有被唤醒，请求不可能进入后端业务代码；且 `course-backend.service` 处于 `inactive (dead)`，其 journal 无任何请求记录，进一步佐证请求未到达后端。

记录基线后，固定本次实验的时间起点并运行准备脚本：

- `START = 2026-12-15 21:18:04`
- 执行 `sudo bash setup.sh`：备份相关文件、写入 `/etc/nginx/sites-available/course-proxy.conf` 并重载 nginx、安装 `course-backend.service`（暂不启动），自检经 `8084` 返回 `502（符合预期）`，并附带一条含 `59999` 的错误日志。

> **检查点**：准备脚本运行成功，末尾自检返回 `502`，且 `course-backend.service` 尚未启动。

---

## 三、任务一：观察一次反向代理 502 现象

### 3.1 核对代理配置、端口监听与后端状态

`nginx -T` 中 8084 站点生效配置片段：

```nginx
listen 8084;
access_log /var/log/nginx/access.log course_proxy;
proxy_pass http://127.0.0.1:59999;
proxy_connect_timeout 2s;
proxy_read_timeout 5s;
proxy_send_timeout 5s;
```

端口监听：`8084` 由 `nginx` 进程监听（`users:("nginx",pid=4189,...)`、`("nginx",pid=4187,...)`、`("nginx",pid=1801,...)`）；`59999` 没有任何监听行。

`systemctl status course-backend.service`：`Active: inactive (dead)`，退出码 `status_rc=3`（服务未运行，属正常现象）。

### 3.2 对比经代理与直连上游的请求结果

**经 nginx `8084`（路径一）**：

```text
HTTP/1.1 502 Bad Gateway
Server: nginx/1.24.0 (Ubuntu)
Date: Tue, 15 Dec 2026 13:28:30 GMT
Content-Type: text/html
Content-Length: 166
Connection: keep-alive

<html><head><title>502 Bad Gateway</title></head> ...
```

客户端正常收到 HTTP 响应，`exit=0`；随后补发两次请求，状态码均为 `HTTP=502`。

**直连上游 `59999`（路径二）**：

```text
curl: (7) Failed to connect to 127.0.0.1 port 59999 after 0 ms: Couldn't connect to server
exit=7
```

`curl` 退出码 `7` 表示无法建立连接，与经代理的 502 形成对照。

**实验记录 2：首次故障现象与双路径对比**

| 检查/测试项 | 执行命令 | 本机实测输出与状态码/退出码 | 说明的事实 |
| :--- | :--- | :--- | :--- |
| 查询起点 `START` | `echo "$START"` | `2026-12-15 21:18:04` | 标记本次故障复现起始时刻 |
| 反代配置 | `nginx -T`（8084 片段） | `listen 8084;`、`access_log ... course_proxy;`、`proxy_pass http://127.0.0.1:59999;`、超时 `2s/5s/5s` | 核对 `listen 8084` 与 `proxy_pass` 目标 |
| 端口监听 | `sudo ss -ltnp` | `8084` 由 `nginx` 监听；`59999` 无监听 | 对比 8084 与 59999 的监听进程 |
| 后端服务状态 | `systemctl status course-backend.service` | `inactive (dead)`，`status_rc=3` | 上游服务未运行 |
| 经代理访问 | `curl -i http://127.0.0.1:8084/` | `HTTP/1.1 502 Bad Gateway`，`Server: nginx/1.24.0 (Ubuntu)`，`exit=0`；补发两次均 `HTTP=502` | 记录状态行、`Server` 头与 `exit=` |
| 直连上游 | `curl -i http://127.0.0.1:59999/` | `curl (7) Failed to connect to 127.0.0.1 port 59999 ... Couldn't connect to server`，`exit=7` | 记录报错原文与 `exit=` |

**截图 1：502 故障复现与双路径对比证据。**

![故障状态下的反代配置、端口监听与双路径对照](imgs/lab13-502-fault.png)

> **阶段结论要求**：本任务只记录观察到的配置、端口和响应事实，暂不启动后端服务，也不运行 `restore.sh`。

---

## 四、任务二：从配置与本机日志确定故障原因

### 4.1 从 `error.log` 提取上游连接失败原因

`/var/log/nginx/error.log` 中含 `59999` 的错误记录（实测一条完整原文）：

```text
2026/12/15 21:18:21 [error] 4187#4187: *7 connect() failed (111: Connection refused) while connecting to upstream, client: 127.0.0.1, server: _, request: "GET / HTTP/1.1", upstream: "http://127.0.0.1:59999/", host: "127.0.0.1:8084"
```

字段含义：

| 字段 | 含义 |
| :--- | :--- |
| `connect() failed (111: Connection refused)` | nginx 尝试与上游建立 TCP 连接失败，内核返回错误码 `111 (ECONNREFUSED)` |
| `while connecting to upstream` | 失败发生在“连接上游”阶段，尚未进入发送请求或等待上游响应阶段 |
| `client: 127.0.0.1` | 发起请求的客户端地址 |
| `request: "GET / HTTP/1.1"` | 触发转发失败的具体请求行 |
| `upstream: "http://127.0.0.1:59999/"` | nginx 实际尝试连接的上游完整地址 |
| `host: "127.0.0.1:8084"` | 客户端访问的 Host 与端口 |

### 4.2 从 `access.log` 核对请求状态与上游字段

`/var/log/nginx/access.log` 中 8084 站点的一条实测记录：

```text
127.0.0.1 - - [15/Dec/2026:21:18:21 +0800] "GET / HTTP/1.1" 502 166 "-" "curl/8.5.0" server_port=8084 upstream=127.0.0.1:59999 us=502
```

同一时刻 `error.log` 记下连接被拒原因，`access.log` 记下对外返回的 502 结果，时间戳均为 `21:18:21`，上游地址均为 `127.0.0.1:59999`。

### 4.3 检查上游后端服务日志

```text
$ sudo journalctl -b -u course-backend.service --since "2026-12-15 21:18:04" -o short-iso --no-pager
-- No entries --
```

故障期间后端服务未启动，journal 无任何请求记录。

**实验记录 3：本机日志与后端状态**

| 证据项 | 本机实测原文或结果 |
| :--- | :--- |
| `/var/log/nginx/error.log` 一条完整原文（含时间、`111: Connection refused` 与 `upstream`） | `2026/12/15 21:18:21 [error] 4187#4187: *7 connect() failed (111: Connection refused) while connecting to upstream, client: 127.0.0.1, server: _, request: "GET / HTTP/1.1", upstream: "http://127.0.0.1:59999/", host: "127.0.0.1:8084"` |
| `/var/log/nginx/access.log` 同一时刻的一条完整原文（含 `502`、`server_port=8084`、`upstream=`、`us=`） | `127.0.0.1 - - [15/Dec/2026:21:18:21 +0800] "GET / HTTP/1.1" 502 166 "-" "curl/8.5.0" server_port=8084 upstream=127.0.0.1:59999 us=502` |
| 两份日志的时间与上游地址是否对应 | 对应；同为 `21:18:21`，上游均为 `127.0.0.1:59999` |
| `journalctl -u course-backend.service --since "$START"` 的实际输出 | `-- No entries --`，后端无运行与请求记录 |

**问题 2**：为什么 `access.log` 只能看到一行 `502`，而 `error.log` 能明确指出 `111: Connection refused` 和 `http://127.0.0.1:59999/`？排查 502 故障时，这两份日志分别用于回答什么问题？

> 答：`access.log` 面向每个 HTTP 请求记录一行结果摘要，只保存对外返回的状态码、字节数、转发目标和上游耗时，不记录内核连接错误，因此它只能回答“这次请求对外返回了什么状态码、转发到了哪个上游”；`error.log` 记录 nginx 内部错误与上游通信失败的底层原因，会写出 `connect() failed (111: Connection refused)` 和具体上游地址，用于回答“为什么代理拿不到上游响应、卡在哪一段连接”。两者分工不同：`access.log` 用于统计状态码分布与定位请求，`error.log` 用于查明 502/504 的底层错误。本次 502 的直接原因（连不上 `127.0.0.1:59999`）只能从 `error.log` 读出。

> **阶段结论要求**：任务二完成后，已将“对外返回 502”“连接 59999 被拒”“后端服务无运行日志”三项独立证据对应到同一时间段，而非仅凭其中一条下结论。

---

## 五、任务三：在集中平台核对同一次故障

### 5.1 采集路径说明

nginx `8084` 写入 `/var/log/nginx/access.log` 与 `/var/log/nginx/error.log`，由 Alloy 分别以 `job="nginx_access"` 和 `job="nginx_error"` 采集到 Loki，再通过 Grafana Explore 查询。

### 5.2 在 Grafana 中查询 `nginx_error` 与 `nginx_access`

浏览器打开 `http://192.168.164.128:3000/`，登录（`admin`）后进入 **Explore → Loki 数据源 → Code**，时间范围 **Last 1 hour**（覆盖本次 `21:18–21:36` 故障与修复时段）。

错误日志查询：

```logql
{job="nginx_error"} |= "59999"
```

查到与 4.1 节对应的错误日志，展开后标签：`job="nginx_error"`、`filename="/var/log/nginx/error.log"`、`host="lsh-VMware-Virtual-Platform"`、`service_name="nginx_error"`。

访问日志查询：

```logql
{job="nginx_access"} |= "server_port=8084"
```

显示本次访问 8084 的全部记录，标签：`job="nginx_access"`、`filename="/var/log/nginx/access.log"`、`host="lsh-VMware-Virtual-Platform"`。

502 过滤：

```logql
{job="nginx_access"} |= "server_port=8084" |= " 502 "
```

结果仅包含状态码 `502`、带 `upstream=127.0.0.1:59999` 的记录，时间与本机记录一致。

### 5.3 统计 5 分钟窗口内的 502 次数

Range 查询（Options 中 Query type 为 **Range**）：

```logql
sum(count_over_time({job="nginx_access"} |= "server_port=8084" |= " 502 " [5m]))
```

曲线图在故障时段出现明显计数峰，峰值约 **5** 条；Loki 留存复核（近 2 小时窗口）：`nginx_error` 含 `59999` 共 **9** 条，`nginx_access` 中 8084 的 `502` 共 **9** 条、`200` 共 **2** 条。

**实验记录 4：平台核对结果**

| 项目 | 实际结果 |
| :--- | :--- |
| Grafana 查询时间范围 | Last 1 hour（覆盖 `2026-12-15 21:18–21:36`） |
| 查询 `nginx_error` 使用的 LogQL 及一条真实原文 | `{job="nginx_error"} |= "59999"`；原文：`2026/12/15 21:18:21 [error] 4187#4187: *7 connect() failed (111: Connection refused) ... upstream: "http://127.0.0.1:59999/", host: "127.0.0.1:8084"` |
| 展开 `nginx_error` 与 `nginx_access` 日志看到的 `job`、`filename`、`host` 标签 | `job=nginx_error/nginx_access`；`filename=/var/log/nginx/error.log`、`/var/log/nginx/access.log`；`host=lsh-VMware-Virtual-Platform` |
| 筛选 8084 的 502 记录使用的完整 LogQL | `{job="nginx_access"} |= "server_port=8084" |= " 502 "` |
| `count_over_time(... [5m])` 曲线读数与对应时间 | 故障时段峰值约 5 条（`21:18` 起的 5 分钟窗口）；近 2 小时留存复核 502 共 9 条、200 共 2 条 |

**截图 2：本机双日志与集中平台查询证据。**

![本机 nginx 双日志与 Grafana/Loki 联动查询结果](imgs/lab13-logs-loki.png)

---

## 六、任务四：保持代理配置不变，启动上游并完成正反验证

### 6.1 确定对照条件

验证过程中保持以下条件不变：

- nginx 配置文件 `/etc/nginx/sites-available/course-proxy.conf` 不做任何修改；
- `listen 8084`、`proxy_pass http://127.0.0.1:59999` 和各项超时参数保持不变；
- 不重启或重载 nginx。

**本次只改变上游服务 `course-backend.service` 的运行状态**，按三态对照完成验证。

### 6.2 启动上游服务并验证 200 恢复

`FIX_START = 2026-12-15 21:20:13`。

启动 `course-backend.service` 后：

- 服务状态：`Active: active (running)`，主进程 `Main PID: 5618 (python3)`，即 `/usr/bin/python3 /usr/local/bin/course-backend.py`。
- `ss -ltnp`：`8084`（`nginx`）与 `127.0.0.1:59999`（`python3`，pid=5618）两行 `LISTEN` 同时存在。
- 直连上游 `59999`：

```text
HTTP/1.0 200 OK
Server: BaseHTTP/0.6 Python/3.12.3
Content-Type: text/plain; charset=utf-8
Content-Length: 18

course backend ok
```

- 经代理 `8084`：

```text
HTTP/1.1 200 OK
Server: nginx/1.24.0 (Ubuntu)
Content-Type: text/plain; charset=utf-8
Content-Length: 18
Connection: keep-alive

course backend ok
```

- `access.log` 末尾新增 200 记录：

```text
127.0.0.1 - - [15/Dec/2026:21:20:14 +0800] "GET / HTTP/1.1" 200 18 "-" "curl/8.5.0" server_port=8084 upstream=127.0.0.1:59999 us=200
```

- `error.log` 在 `FIX_START` 之后没有新增 `connect() failed` 记录，仅保留历史错误。
- 后端 journal：`listening on 127.0.0.1:59999`，并记录两条 `GET /` 的 `status=200`。

### 6.3 停止上游服务，确认 502 复现

保持 nginx 配置不变，停止 `course-backend.service`：

- `ss -ltnp`：`59999 stopped listening`（端口已释放，无残留进程）。
- 再次经 `8084` 请求：

```text
HTTP/1.1 502 Bad Gateway
Server: nginx/1.24.0 (Ubuntu)
Content-Type: text/html
Content-Length: 166
Connection: keep-alive

<html><head><title>502 Bad Gateway</title></head> ...
```

正反两次变化都在代理配置不变的条件下发生，说明 `502` 与上游端口是否监听存在直接因果关系。

**实验记录 5：修复前后与反向验证对照**

| 对照项 | 故障期间实测 | 启动后端修复后实测 | 停后端反向验证实测 |
| :--- | :--- | :--- | :--- |
| 对应时间点（`START` / `FIX_START` / 反向验证时刻） | `2026-12-15 21:18:04` 起 | `2026-12-15 21:20:13`（`FIX_START`） | `2026-12-15 21:36:52` |
| `course-backend.service` 状态 | `inactive (dead)` | `active (running)`，PID 5618（python3） | 已停止（`inactive`） |
| `ss -ltnp` 中 `59999` 端口监听情况 | 无监听 | `127.0.0.1:59999` 由 `python3`（pid=5618）监听 | `59999 stopped listening` |
| 直连 `http://127.0.0.1:59999/` 结果 | `Connection refused`（`exit=7`） | `HTTP/1.0 200 OK`，正文 `course backend ok` | 不适用 |
| 经 `http://127.0.0.1:8084/` 状态行与正文 | `502 Bad Gateway` | `HTTP/1.1 200 OK`，正文 `course backend ok` | `HTTP/1.1 502 Bad Gateway` |
| `access.log` 对应状态码与 `us=` 值 | `502` / `us=502` | `200` / `us=200` | `502` |
| `course-backend.service` journal 是否记到请求 | 无记录 | `listening on 127.0.0.1:59999`；两条 `GET / status=200` | 不适用 |

**问题 3**：如果排查中确认后端进程正在运行，但经过 nginx 访问仍然返回 `502 Bad Gateway`，可能有哪些原因？至少列出两种，并说明各自的检查方法。

> 答：
> 1. **上游端口/地址不匹配或监听网卡不对**：后端只监听了 `127.0.0.1`、IPv6 `::1` 或其他网卡，而 `proxy_pass` 指向的地址连不上；或端口与配置不一致。检查方法：`sudo ss -ltnp | grep 59999` 核对监听地址与端口，直连 `curl -i http://127.0.0.1:59999/` 对照 `proxy_pass` 地址。
> 2. **上游进程活着但拒绝/无法建立新连接**：后端线程/连接池耗尽、进程僵死或反向代理超时设置过短。检查方法：`systemctl status course-backend.service`、`sudo journalctl -u course-backend.service -n 20` 看有无报错，直连上游观察响应是否超时，并核对 `proxy_connect_timeout` / `proxy_read_timeout`。
> 3. **上游返回了非法或不完整的 HTTP 响应**：后端中途崩溃或输出格式错误，nginx 判为非法响应而回 502。检查方法：抓直连响应正文与响应头，查看后端业务日志和核心转储。
> 4. **代理到上游之间存在防火墙/安全组拦截**：回环以外的网络被规则拒绝。检查方法：对比直连与经代理结果，核对本机 `iptables`/防火墙规则及上游监听绑定。

**截图 3：修复验证与反向验证证据。**

![启动后端恢复 200 及停后端反向验证 502 证据](imgs/lab13-fix.png)

### 6.4 清理环境

确认三张截图和所有实验记录已保存后，执行 `restore.sh` 清理实验配置和服务。

**实验记录 6：清理结果**

> `restore.sh` 的执行输出：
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
> $ systemctl status course-backend.service
> Unit course-backend.service could not be found.
> ```

---

## 七、任务五：整理事件时间线与完整证据链

### 7.1 按时间线组织故障与验证过程

| 顺序 | 实际时刻 | 证据来源 | 关键原文或实测摘要（保留端口、状态码、错误码或计数） |
| :--- | :--- | :--- | :--- |
| 1 | `2026-12-15 21:18` 前 | 部署前基线（实验记录 1） | `nginx -t` 通过，`8084` 与 `59999` 无监听，nginx/alloy/loki/grafana 均为 `active` |
| 2 | `2026-12-15 21:18:04` 起 | `setup.sh` 与双路径测试（实验记录 2） | 8084 反代启用，经 8084 返回 `502 Bad Gateway`（`Server: nginx/1.24.0`），直连 59999 报 `Connection refused`（`exit=7`） |
| 3 | `2026-12-15 21:18:21` | `error.log` / `access.log` / Loki（实验记录 3、4） | `error.log` 含 `connect() failed (111: Connection refused)`，`access.log` 记 `502` 与 `upstream=127.0.0.1:59999 us=502`，后端 journal 无记录；Loki 5 分钟计数峰约 5，留存 502 共 9 条 |
| 4 | `2026-12-15 21:20:13`（`FIX_START`） | 启动后端修复验证（实验记录 5） | `course-backend.service` 启动后 59999 由 `python3`（pid 5618）监听，直连与经 8084 均返回 `200 OK`（`course backend ok`），`access.log` 记 `200 / us=200`，后端日志收到两条 `status=200` |
| 5 | `2026-12-15 21:36:52` | 停后端反向验证（实验记录 5） | 停止 `course-backend.service` 后 59999 无监听，经 8084 再次返回 `502 Bad Gateway` |
| 6 | `2026-12-15 21:37` 后 | 清理环境（实验记录 6） | `restore.sh` 移除后端单元与 8084 配置并重载 nginx，`nginx` 仍 `active`，8084/59999 已释放 |

### 7.2 使用 4W1R 概括本次故障

| When（时间） | Where（主机、代理与上游） | Who（客户端、代理与上游） | What（请求与连接失败经过） | Result（状态码与对照结果） |
| :--- | :--- | :--- | :--- | :--- |
| `2026-12-15 21:18:04` 起，修复前 | 主机 `lsh-VMware-Virtual-Platform`；代理端口 `8084`；上游 `127.0.0.1:59999` | 客户端 `127.0.0.1`（`curl`）；反向代理 `nginx/1.24.0`；未启动的上游 `course-backend.service` | 客户端请求 `8084`，nginx 按 `proxy_pass` 向 `127.0.0.1:59999` 发起第二条 TCP 连接，因端口无进程监听被内核立即拒绝（`111: ECONNREFUSED`） | 对外返回 `502 Bad Gateway`；`error.log` 记 `111: Connection refused`；启动后端后双路径恢复 `200 OK`，停止后端 502 复现 |

### 7.3 排除替代解释并给出完整结论

| 替代假设 | 排除依据 |
| :--- | :--- |
| nginx 未运行或未监听 8084 | `ss -ltnp` 显示 8084 由 `nginx` 监听；`curl` 收到带 `Server: nginx/1.24.0` 头的 `502` 响应 |
| nginx 配置存在语法错误 | `sudo nginx -t` 通过，`nginx -T` 可见生效的 8084 配置块 |
| DNS 解析失败 | 客户端与 `proxy_pass` 均直接使用 `127.0.0.1`，不经过域名解析 |
| 防火墙丢包导致超时 | 本机回环通信；报错为立即返回的 `111: Connection refused`（502），而非等待超时（504） |
| 后端业务逻辑内部报错（500） | `course-backend.service` 未运行，journal 无任何请求记录，`error.log` 明确失败于 `connecting to upstream` |

本次调查的完整证据链：

```text
经 8084 访问返回 502（Server: nginx）且 8084 处于监听状态
→ 直连 59999 报 Connection refused（exit=7）且 59999 无进程监听
→ error.log 记录 connect() failed (111)、access.log 记录 502 与 upstream=127.0.0.1:59999、后端 journal 为空
→ 保持 nginx 配置不变，启动后端恢复 200 OK，停止后端 502 复现
```

**实验结论与监控建议**

> 答：
>
> **① 根因与责任方**：本次 502 的根因是上游 `127.0.0.1:59999` 没有进程监听——`course-backend.service` 处于 `inactive (dead)`，nginx 作为客户端向 59999 建连时被内核以 `111: Connection refused` 拒绝。责任方是**上游后端服务未启动**，而非 nginx 自身故障：nginx 进程存活、8084 在监听、配置语法正确，并能正常生成带 `Server: nginx` 的 502 响应；请求也未进入后端业务代码（后端 journal 为空）。启动后端后双路径恢复 200，停止后端 502 复现，正反对照闭环排除了偶然因素。
>
> **② 生产环境防止“上游异常退出无人发现 / 代理先上线、后端未就绪”的措施**：
> 1. **主动健康检查与被动摘除**：网关/负载均衡器定期请求上游 `/healthz`，连续失败自动摘除节点；多实例时配合 `max_fails`、`fail_timeout` 与 `proxy_next_upstream` 在健康节点间切换（重试仅限幂等 GET）。
> 2. **基于日志指标的 502/504 告警**：用 `nginx_access` 统计 5 分钟 502 次数与 5xx 比例，用 `nginx_error` 中 `connect() failed`（502 类）与 `upstream timed out`（504 类）频次区分建连拒绝与响应超时，设置阈值告警并通知到值班人员。
> 3. **发布前探活与上线顺序**：变更流程中先直连新版本上游验证健康接口返回 200，再切换或重载代理配置，避免代理配置先生效而后端尚未就绪；部署/重启后以健康检查通过作为流量切回的前置条件。
> 4. **进程守护与自恢复**：用 systemd `Restart=on-failure` 等策略守护后端进程，记录崩溃重启事件；对单实例部署补充存活监控，避免静默退出后持续产生 502。

---

## 八、报告质量要求

- [x] 完整保留了模板原有的章节、表格、问答题和图片链接，没有删减结构。
- [x] 部署前基线、双路径测试、本机双日志、后端日志、Grafana 查询和清理结果均填写本人实测值。
- [x] `error.log` 与 `access.log` 的原文时间戳、端口和上游地址能够互相对应。
- [x] 明确区分了 `500`、`502`、`503`、`504`，没有把 502 笼统归因为 nginx 故障。
- [x] 修复验证与反向验证均在保持 nginx 配置不变的条件下完成，并有实际输出记录。
- [x] 三张截图均来自本人虚拟机，文件名正确，关键字段清晰可读。
- [x] 已执行 `restore.sh` 清理实验配置和服务，`nginx` 仍为 `active`，8084 与 59999 已释放。

## 九、提交结构

```text
Lab13/
├── Lab13.md
└── imgs/
    ├── lab13-502-fault.png
    ├── lab13-logs-loki.png
    └── lab13-fix.png
```
