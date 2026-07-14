# 如何将项目时间轴网页部署到公司内网服务器

## 1. 目标

本文档用于说明如何将项目时间轴网页部署到公司内网服务器，使项目组成员无需依赖开发者电脑即可访问并刷新最新数据。

最终效果：

- 同事连接公司内网或飞连后，可直接通过浏览器访问网页；
- 点击网页右上角"刷新"按钮即可同步飞书 Project 最新数据；
- 数据同步在堡垒机服务器执行，不依赖本人电脑在线。

当前部署信息：

网页地址：

http://xxx.xxx.xxx.xxx/

堡垒机：

t-xxx-project-timeline-test-01

服务器 IP：

xxx.xxx.xxx.xxx

项目目录：

```
/opt/project-timeline
```

目前同步状态验证成功：

```json
{
  "status": "success",
  "lastSuccessAt": "2026-07-14T13:10:41.939137+08:00"
}
```

说明：

- 页面已正常访问；
- Flask 后端服务运行正常；
- Linux 版 Noam 已能够正常调用；
- 飞书 Project 数据能够同步到网页。

---

# 2. 整体部署架构

整个项目采用前后端分离架构。

```
飞书 Project
        │
        │
    Linux Noam
        │
        │
Flask 后端（project-timeline）
        │
        │
     Nginx
        │
        │
浏览器访问
```

服务器主要目录如下：

```
/var/www/html/
├── index.html
├── app.js
└── styles.css

用于存放前端页面。

------------------------------------------------

/opt/project-timeline/

├── app.py
├── requirements.txt
├── scripts/
├── data/
├── src/
└── .venv/

用于运行 Flask 后端。
```

后台服务：

```
project-timeline.service
```

负责长期运行 Flask 服务。

---

# 3. 部署流程

## 3.1 申请公司内网服务器

进入 IT 提供的虚拟机申请页面。

创建：

- 服务
- 服务实例
- 测试服务器

等待审批完成后，将收到邮件。

邮件中重点记录：

- 堡垒机地址
- 主机名
- 服务器 IP

例如：

```
主机名：

t-xxx-project-timeline-test-01

服务器：

xxx.xxx.xxx.xxx
```

---

## 3.2 登录堡垒机

打开邮件中的 JumpServer 链接。

进入：

```
我的资产
```

搜索：

```
服务器 IP

或者

主机名
```

点击终端按钮进入 Linux。

成功后应看到类似：

```
xxx@t-xxx-project-timeline-test-01:~$
```

说明已经进入服务器。

---

## 3.3 部署前端页面

安装 Nginx：

```bash
sudo apt update
sudo apt install -y nginx
```

确认服务：

```bash
sudo systemctl status nginx
```

应看到：

```
active (running)
```

随后上传网页文件：

```
index.html
app.js
styles.css
```

复制到：

```
/var/www/html/
```

例如：

```bash
sudo cp index.html /var/www/html/
sudo cp app.js /var/www/html/
sudo cp styles.css /var/www/html/
```

浏览器访问：

```
http://xxx.xxx.xxx.xxx/
```

若能够打开网页，则说明前端部署完成。

---

## 3.4 部署 Flask 后端

上传项目后端文件：

```
app.py
requirements.txt
scripts/
data/
```

复制到：

```
/opt/project-timeline
```

安装 Python：

```bash
sudo apt install python3-venv python3-pip
```

创建虚拟环境：

```bash
cd /opt/project-timeline

python3 -m venv .venv

source .venv/bin/activate
```

安装依赖：

```bash
pip install -r requirements.txt
```

启动测试：

```bash
python3 app.py
```

如果看到：

```
Running on http://127.0.0.1:8080
```

说明 Flask 已正常运行。

---

## 3.5 配置后台服务

为了避免关闭终端后 Flask 停止运行，需要配置 systemd。

服务名：

```
project-timeline.service
```

服务启动命令：

```
/opt/project-timeline/.venv/bin/python3 /opt/project-timeline/app.py
```

重新加载：

```bash
sudo systemctl daemon-reload

sudo systemctl enable project-timeline

sudo systemctl restart project-timeline
```

确认：

```bash
systemctl status project-timeline
```

看到：

```
active (running)
```

说明后台服务部署成功。

---

## 3.6 配置 Nginx

网页访问：

```
http://xxx.xxx.xxx.xxx/
```

实际访问的是：

```
80端口
```

而 Flask 运行在：

```
127.0.0.1:8080
```

因此需要在 Nginx 中配置：

```
/api

→

127.0.0.1:8080/api
```

完成配置后执行：

```bash
sudo nginx -t

sudo systemctl restart nginx
```

浏览器再次访问：

```
http://xxx.xxx.xxx.xxx/
```

如果网页能够正常打开且接口不再返回 404，则说明前后端已经打通。

---

## 3.7 部署 Linux 版 Noam

最初刷新失败时，接口返回：

```
No such file or directory

C:\Users\xxx\AppData\Local\Programs\noam\bin\noam.exe
```

原因是 Flask 服务仍在使用 Windows 本地 Noam，而服务器运行的是 Linux。

由于堡垒机无法直接访问 Noam 下载地址，因此采用离线安装方式。

首先在本机下载 Linux 版本：

```bash
curl.exe -L https://noam-tool.nioint.com/noam-cli/VERSION -o VERSION
```

查询版本后继续下载：

```bash
curl.exe -L https://noam-tool.nioint.com/noam-cli/noam-<VERSION>-linux-amd64.tar.gz -o noam-linux-amd64.tar.gz
```

上传至服务器：

```
/tmp
```

解压：

```bash
cd /tmp

tar -xzf noam-linux-amd64.tar.gz
```

安装：

```bash
mkdir -p ~/.local/bin

cp /tmp/noam ~/.local/bin/noam

chmod +x ~/.local/bin/noam
```

确认安装成功：

```bash
~/.local/bin/noam --version
```

---

## 3.8 登录飞书 Project

首次安装完成后，需要登录飞书 Project。

执行：

```bash
~/.local/bin/noam project auth login --device-code
```

浏览器完成登录授权。

登录完成后再次执行：

```bash
~/.local/bin/noam project --help
```

能够看到：

```
workitem

view

workflow

project

user
```

说明登录成功。

---

## 3.9 配置 Flask 使用 Linux Noam

由于 Flask 通过 systemd 启动，不会自动读取当前终端环境变量，因此需要为服务指定 Linux Noam 路径。

创建 override：

```bash
sudo mkdir -p /etc/systemd/system/project-timeline.service.d
```

新增：

```
override.conf
```

写入：

```
NOAM_BIN

PATH
```

重新加载：

```bash
sudo systemctl daemon-reload

sudo systemctl restart project-timeline
```

验证环境变量：

```bash
cat /proc/$(pgrep -f "/opt/project-timeline/app.py" | head -1)/environ | tr '\0' '\n' | grep NOAM
```

若输出：

```
NOAM_BIN=/home/xxx/.local/bin/noam
```

说明 Flask 已正确读取 Linux Noam。

---

## 3.10 验证同步功能

手动触发同步：

```bash
curl -X POST "http://127.0.0.1/api/sync?reason=manual-test"
```

返回：

```json
{
    "status":"running"
}
```

说明同步任务已开始。

随后查看同步状态：

```bash
curl http://127.0.0.1/api/sync-status
```

若返回：

```json
{
    "status":"success",
    "errorSummary":null
}
```

说明飞书 Project 数据同步成功。

---

## 3.11 最终验证

浏览器访问：

```
http://xxx.xxx.xxx.xxx/
```

点击网页右上角：

```
刷新
```

即可同步飞书 Project 最新数据。

整个刷新流程如下：

```
浏览器点击刷新

        │

        ▼

Flask 接收请求

        │

        ▼

调用 Linux Noam

        │

        ▼

读取飞书 Project

        │

        ▼

更新服务器数据

        │

        ▼

网页重新加载最新时间轴
```

至此，项目部署完成。

后续项目组成员只需访问：

```
http://xxx.xxx.xxx.xxx/
```

即可查看页面，并在本人电脑离线的情况下完成数据刷新。
# 4. 后续如何更新网页

后续开发过程中，只需更新修改过的文件即可，无需重新部署整个项目。

---

## 4.1 修改前端页面

如果修改了：

```
index.html
app.js
styles.css
```

操作步骤：

### 第一步：上传文件

通过 JumpServer 文件管理上传到服务器。

### 第二步：覆盖前端目录

复制到：

```
/var/www/html/
```

例如：

```bash
sudo cp index.html /var/www/html/
sudo cp app.js /var/www/html/
sudo cp styles.css /var/www/html/
```

一般无需重启 Nginx。

最后浏览器执行：

```
Ctrl + F5
```

强制刷新即可。

---

## 4.2 修改后端逻辑

如果修改了：

```
app.py

scripts/

data/
```

上传对应文件后复制到：

```
/opt/project-timeline/
```

例如：

```bash
sudo cp app.py /opt/project-timeline/

sudo cp -r scripts /opt/project-timeline/

sudo cp -r data /opt/project-timeline/
```

复制完成后重启后台服务：

```bash
sudo systemctl restart project-timeline
```

确认运行状态：

```bash
systemctl status project-timeline
```

看到：

```
active (running)
```

即可。

---

## 4.3 修改 Python 依赖

如果更新了：

```
requirements.txt
```

重新安装依赖：

```bash
cd /opt/project-timeline

source .venv/bin/activate

pip install -r requirements.txt
```

随后重启服务：

```bash
sudo systemctl restart project-timeline
```

---

## 4.4 同时修改前后端

按下面顺序执行即可：

① 上传修改后的文件

↓

② 更新

```
/var/www/html/
```

↓

③ 更新

```
/opt/project-timeline/
```

↓

④ 重启 Flask

```bash
sudo systemctl restart project-timeline
```

↓

⑤ 浏览器

```
Ctrl + F5
```

刷新页面。

---

# 5. 常见问题及排查

以下问题均为本次部署过程中实际遇到的问题。

---

## 问题一：网页打不开

检查后台服务：

```bash
systemctl status project-timeline
```

如果没有运行：

```bash
sudo systemctl restart project-timeline
```

再次访问：

```
http://xxx.xxx.xxx.xxx/
```

如果仍无法访问，再检查：

```bash
sudo systemctl status nginx
```

确认 Nginx 正常运行。

---

## 问题二：网页可以打开，但提示接口 404

说明：

前端已经部署成功。

后端没有正常运行，或者 Nginx 没有完成接口转发。

检查：

```bash
systemctl status project-timeline
```

然后：

```bash
sudo nginx -t
```

确认配置无误。

最后测试接口：

```bash
curl http://127.0.0.1/api/timeline
```

如果能够返回 JSON，则说明接口正常。

---

## 问题三：刷新失败，提示找不到 Noam

如果同步状态中出现：

```
C:\Users\xxx\AppData\Local\Programs\noam\bin\noam.exe
```

说明：

Flask 服务仍然读取的是 Windows Noam。

需要确认：

```bash
cat /proc/$(pgrep -f "/opt/project-timeline/app.py" | head -1)/environ | tr '\0' '\n' | grep NOAM
```

如果没有任何输出，说明没有读取环境变量。

重新配置：

```
override.conf
```

然后执行：

```bash
sudo systemctl daemon-reload

sudo systemctl restart project-timeline
```

再次检查环境变量即可。

---

## 问题四：Noam 未登录

如果执行：

```bash
noam project --help
```

提示：

```
Not logged in
```

重新登录：

```bash
~/.local/bin/noam project auth login --device-code
```

浏览器完成登录后：

```bash
sudo systemctl restart project-timeline
```

即可恢复。

---

## 问题五：同步状态一直是 running

首先查看：

```bash
curl http://127.0.0.1/api/sync-status
```

如果持续数分钟仍然是：

```
running
```

检查同步进程：

```bash
ps -ef | grep sync_feishu_project
```

必要时查看日志：

```bash
journalctl -u project-timeline -n 100 --no-pager
```

根据日志定位具体错误。

---

## 问题六：页面还是旧数据

首先查看：

```bash
curl http://127.0.0.1/api/sync-status
```

确认：

```
status

lastSuccessAt
```

是否已经更新。

如果同步成功但网页仍未更新，一般是浏览器缓存。

执行：

```
Ctrl + F5
```

强制刷新即可。

---

## 问题七：JumpServer 终端断开

出现：

```
Connection websocket closed
```

属于 JumpServer Web 终端断开。

重新进入：

```
我的资产

↓

服务器

↓

终端
```

即可重新连接。

服务器本身通常没有问题。

---

## 问题八：systemctl 查看后无法输入命令

属于正常现象。

退出状态页面：

```
q
```

即可返回命令行。

---

## 问题九：python 命令不存在

Ubuntu 默认没有：

```
python
```

统一使用：

```bash
python3
```

例如：

```bash
python3 app.py
```

---

## 问题十：同事访问网页失败

首先确认：

- 已连接公司内网或飞连；
- 使用服务器地址访问；
- 服务运行正常。

如果只有本人可以访问，而其他同事无法访问，一般是服务器 80 端口未对项目组开放，需要联系运维或网络管理员确认内网访问策略。

---

# 6. 最终部署状态

当前部署完成后，整体运行方式如下：

```
浏览器

↓

Nginx（80）

↓

Flask（project-timeline.service）

↓

Linux Noam

↓

飞书 Project

↓

同步数据

↓

网页展示
```

项目目录：

```
/opt/project-timeline
```

后台服务：

```
project-timeline.service
```

网页访问地址：

```
http://xxx.xxx.xxx.xxx/
```

后端同步状态：

```
http://xxx.xxx.xxx.xxx/api/sync-status
```

正常情况下，应返回类似：

```json
{
    "status": "success",
    "errorSummary": null,
    "lastSuccessAt": "2026-07-14T13:10:41.939137+08:00"
}
```

## 长期正常运行的前提

满足以下条件时，项目组成员无需依赖开发者电脑即可正常访问并刷新网页：

- 堡垒机服务器正常运行；
- `project-timeline.service` 持续运行；
- Linux 版 Noam 未被删除；
- Noam 飞书登录状态未失效；
- 当前账号仍具有飞书 Project 权限；
- `/opt/project-timeline` 项目文件未被覆盖；
- 80 端口未被其他服务占用；
- 堡垒机能够正常访问飞书 Project 与 Noam 服务。

在以上条件满足时，项目组成员只需访问：

```
http://xxx.xxx.xxx.xxx/
```

点击网页右上角**刷新**按钮，即可同步飞书 Project 最新数据，无需开发者电脑在线。
## 3.12 为什么最终可以做到本人离线也能刷新

最初项目部署完成后，仅能做到：

- 本人电脑在线时可以刷新；
- 本人电脑离线后，同事刷新失败。

原因是：

网页虽然已经部署到了堡垒机，但后端同步程序仍然调用的是本人 Windows 电脑安装的 Noam，因此刷新请求实际上仍依赖本人电脑。

调用关系如下：

```
浏览器
    │
    ▼
Flask
    │
    ▼
Windows Noam（本机）
    │
    ▼
飞书 Project
```

当本人电脑关机、离线或未连接公司网络时，Flask 无法找到 Windows Noam，因此刷新失败。

完成 Linux 版 Noam 部署后，调用关系变为：

```
浏览器
    │
    ▼
Flask
    │
    ▼
Linux Noam（堡垒机）
    │
    ▼
飞书 Project
```

此时所有同步动作均在堡垒机完成，因此不再依赖开发者电脑。

---

## 3.13 部署完成后的验证

部署完成后，需要依次验证以下内容。

### （1）验证网页访问

浏览器访问：

```
http://xxx.xxx.xxx.xxx/
```

若网页能够正常打开，则说明：

- Nginx 正常运行；
- Flask 服务正常启动；
- 前端资源加载成功。

---

### （2）验证后台服务

执行：

```bash
systemctl status project-timeline
```

应看到：

```
active (running)
```

说明后台服务已正常运行。

如果不是 active，则查看日志：

```bash
journalctl -u project-timeline -n 100 --no-pager
```

根据日志定位问题。

---

### （3）验证 Linux Noam

执行：

```bash
~/.local/bin/noam --version
```

能够正常输出版本号。

随后执行：

```bash
~/.local/bin/noam project --help
```

如果能够看到：

```
workitem

view

workflow

project

user
```

说明：

- Noam 安装正常；
- 当前账号已登录飞书 Project；
- 可以正常调用 Project 能力。

---

### （4）验证 Flask 环境变量

执行：

```bash
cat /proc/$(pgrep -f "/opt/project-timeline/app.py" | head -1)/environ | tr '\0' '\n' | grep NOAM
```

应输出：

```
NOAM_BIN=/home/xxx/.local/bin/noam
```

说明 Flask 已正确读取 Linux Noam。

---

### （5）验证同步接口

执行：

```bash
curl -X POST "http://127.0.0.1/api/sync?reason=manual-test"
```

返回：

```json
{
    "status":"running"
}
```

等待同步完成后：

```bash
curl http://127.0.0.1/api/sync-status
```

正常应返回：

```json
{
    "status":"success",
    "errorSummary":null,
    "lastSuccessAt":"..."
}
```

说明飞书 Project 数据已经成功同步。

---

### （6）验证网页刷新

浏览器打开：

```
http://xxx.xxx.xxx.xxx/
```

点击右上角：

```
刷新
```

等待同步结束。

确认：

- 时间轴更新；
- 最新版本数据更新；
- 后端状态仍为 success。

至此整个部署流程验证完成。

---

# 4 日常维护

部署完成后，一般无需重新安装环境，仅需更新项目代码。

建议所有代码统一维护在：

```
/opt/project-timeline
```

前端资源：

```
/var/www/html
```

仅作为网页入口。

---

## 4.1 更新前端

如果修改：

```
index.html

app.js

styles.css
```

上传后覆盖：

```
/var/www/html
```

浏览器：

```
Ctrl + F5
```

即可。

一般无需重启服务。

---

## 4.2 更新后端

如果修改：

```
app.py

scripts

data
```

覆盖：

```
/opt/project-timeline
```

然后执行：

```bash
sudo systemctl restart project-timeline
```

确认：

```bash
systemctl status project-timeline
```

仍为：

```
active (running)
```

即可。

---

## 4.3 更新同步脚本

如果仅修改：

```
scripts/sync_feishu_project.py
```

只需覆盖该文件：

```bash
sudo cp sync_feishu_project.py /opt/project-timeline/scripts/
```

随后：

```bash
sudo systemctl restart project-timeline
```

即可生效，无需重新安装 Noam。

---

## 4.4 更新 Python 依赖

如果：

```
requirements.txt
```

发生变化。

进入虚拟环境：

```bash
source .venv/bin/activate
```

执行：

```bash
pip install -r requirements.txt
```

完成后重启：

```bash
sudo systemctl restart project-timeline
```

即可。
# 5. 常见问题及排查

以下问题均为本次部署过程中实际遇到的问题，建议优先按照对应方法进行排查。

---

## 5.1 页面无法访问

### 现象

浏览器访问：

```
http://xxx.xxx.xxx.xxx/
```

提示：

```
无法访问此网站
```

或一直加载。

---

### 排查步骤

检查 Flask 服务：

```bash
systemctl status project-timeline
```

如果没有运行：

```bash
sudo systemctl restart project-timeline
```

然后检查 Nginx：

```bash
systemctl status nginx
```

确认：

```
active (running)
```

如果仍然无法访问，再检查服务器网络：

```bash
ip addr
```

确认服务器 IP 是否正常。

---

## 5.2 页面能够打开，但接口返回 404

### 现象

网页可以显示。

但是页面提示：

```
数据读取失败

404
```

---

### 原因

前端已经部署成功。

Flask 后端没有正常启动。

或者：

Nginx 没有配置 API 转发。

---

### 排查

检查 Flask：

```bash
systemctl status project-timeline
```

检查 nginx：

```bash
sudo nginx -t
```

测试接口：

```bash
curl http://127.0.0.1/api/timeline
```

如果能够返回 JSON，则说明 Flask 正常。

否则查看日志：

```bash
journalctl -u project-timeline -n 100 --no-pager
```

---

## 5.3 Flask 找不到 Noam

### 现象

刷新失败。

接口返回：

```
No such file or directory

C:\Users\xxx\AppData\Local\Programs\noam\bin\noam.exe
```

---

### 原因

这是本次部署过程中遇到的主要问题。

Flask 后端仍然调用 Windows 本机安装的 Noam。

而服务器实际运行环境是 Linux。

因此无法找到：

```
noam.exe
```

---

### 解决方法

首先确认：

```bash
cat /proc/$(pgrep -f "/opt/project-timeline/app.py" | head -1)/environ | tr '\0' '\n' | grep NOAM
```

如果没有输出：

```
NOAM_BIN
```

说明 Flask 没有读取环境变量。

重新配置：

```
override.conf
```

然后：

```bash
sudo systemctl daemon-reload

sudo systemctl restart project-timeline
```

再次验证：

```bash
cat /proc/$(pgrep -f "/opt/project-timeline/app.py" | head -1)/environ | tr '\0' '\n' | grep NOAM
```

直到出现：

```
NOAM_BIN=/home/xxx/.local/bin/noam
```

---

## 5.4 Noam 未登录

### 现象

执行：

```bash
noam project --help
```

提示：

```
Not logged in
```

或者：

只能看到基础命令。

没有：

```
workitem

view

workflow

project
```

---

### 原因

Linux Noam 尚未登录飞书。

---

### 解决方法

重新执行：

```bash
~/.local/bin/noam project auth login --device-code
```

浏览器完成登录。

登录完成后：

```bash
~/.local/bin/noam project --help
```

确认能够看到：

```
workitem

view

workflow

project

user
```

随后：

```bash
sudo systemctl restart project-timeline
```

---

## 5.5 同步一直处于 Running

### 现象

执行：

```bash
curl http://127.0.0.1/api/sync-status
```

返回：

```
running
```

持续数分钟没有结束。

---

### 排查

首先查看同步进程：

```bash
ps -ef | grep sync_feishu_project
```

确认同步脚本是否仍在运行。

随后查看：

```bash
journalctl -u project-timeline -n 100 --no-pager
```

确认是否出现：

- Noam 调用失败
- 权限不足
- 接口异常
- 网络异常

---

## 5.6 页面还是旧数据

### 现象

点击刷新后：

页面没有变化。

---

### 排查

查看：

```bash
curl http://127.0.0.1/api/sync-status
```

重点确认：

```
status

lastSuccessAt
```

如果：

```
status = success
```

说明同步已经完成。

大多数情况下只是浏览器缓存。

执行：

```
Ctrl + F5
```

即可。

如果：

```
lastSuccessAt
```

没有更新，则说明同步实际上没有成功。

继续查看：

```
errorSummary
```

定位错误。

---

## 5.7 同事无法访问网页

### 现象

本人能够打开。

同事打不开。

---

### 原因

这是本次部署过程中最后解决的问题。

服务器服务已经正常运行。

但是：

80 端口没有对项目组开放。

因此只有部分网络能够访问。

---

### 排查

首先确认：

本人浏览器：

```
http://xxx.xxx.xxx.xxx/
```

可以访问。

然后确认：

同事是否连接：

- 公司内网
- 飞连

如果仍然无法访问。

联系运维确认：

- 80 端口是否开放；
- 项目组网段是否具有访问权限；
- 是否存在访问白名单限制。

确认开放后，同事即可正常访问。

---

## 5.8 修改代码后页面没有变化

首先确认：

是否已经复制到正确目录。

前端：

```
/var/www/html
```

后端：

```
/opt/project-timeline
```

然后：

后端修改：

```bash
sudo systemctl restart project-timeline
```

浏览器：

```
Ctrl + F5
```

即可。

---

## 5.9 systemctl 无法输入命令

执行：

```bash
systemctl status project-timeline
```

进入状态页面后。

无法继续输入命令。

属于正常现象。

按：

```
q
```

退出即可。

---

## 5.10 JumpServer 连接断开

如果提示：

```
Connection websocket closed
```

属于 JumpServer Web Terminal 断开。

重新进入：

```
我的资产

↓

服务器

↓

终端
```

即可。

一般不会影响后台服务。

---

## 5.11 python 命令不存在

Ubuntu 默认没有：

```
python
```

统一使用：

```bash
python3
```

例如：

```bash
python3 app.py
```

不要使用：

```bash
python app.py
```
# 6. 最终部署状态与交接说明

截至目前，项目时间轴网页已完成全部部署验证，已具备项目组内部使用条件。

整体运行架构如下：

```
飞书 Project
        │
        ▼
 Linux Noam
        │
        ▼
 sync_feishu_project.py
        │
        ▼
 timeline.json
        │
        ▼
 Flask
        │
        ▼
 Nginx
        │
        ▼
 浏览器
```

所有数据同步均在堡垒机完成，不依赖开发者本机。

---

## 当前服务器信息

项目目录：

```
/opt/project-timeline
```

主要目录结构：

```
project-timeline
├── app.py                 # Flask 后端入口
├── requirements.txt       # Python 依赖
├── data                   # 数据目录
├── scripts                # 同步脚本
├── src                    # 前端资源（Flask 使用）
├── .venv                  # Python 虚拟环境
└── ...
```

前端目录：

```
/var/www/html
```

包含：

```
index.html

app.js

styles.css
```

后台服务：

```
project-timeline.service
```

网页访问地址：

```
http://xxx.xxx.xxx.xxx/
```

同步状态接口：

```
http://xxx.xxx.xxx.xxx/api/sync-status
```

---

## 日常使用方式

普通使用无需登录服务器。

项目组成员只需：

第一步：

浏览器访问：

```
http://xxx.xxx.xxx.xxx/
```

第二步：

点击右上角：

```
刷新
```

系统将自动：

```
网页

↓

Flask

↓

Linux Noam

↓

飞书 Project

↓

同步最新数据

↓

重新渲染页面
```

整个刷新过程完全在服务器执行。

无需开发者电脑在线。

---

## 日常维护方式

只有修改代码时才需要登录服务器。

### 修改前端

覆盖：

```
/var/www/html
```

刷新浏览器即可。

---

### 修改后端

覆盖：

```
/opt/project-timeline
```

然后：

```bash
sudo systemctl restart project-timeline
```

即可。

---

### 查看服务状态

执行：

```bash
systemctl status project-timeline
```

正常应看到：

```
active (running)
```

---

### 查看同步状态

执行：

```bash
curl http://127.0.0.1/api/sync-status
```

正常返回：

```json
{
    "status":"success",
    "errorSummary":null
}
```

---

## 哪些内容不要删除

以下内容属于运行环境的一部分，不建议删除或修改。

### Python 虚拟环境

```
/opt/project-timeline/.venv
```

删除后需要重新安装所有 Python 依赖。

---

### Linux Noam

```
/home/xxx/.local/bin/noam
```

删除后网页无法同步飞书 Project。

---

### systemd 服务

```
project-timeline.service
```

删除后 Flask 无法后台运行。

---

### systemd override

```
/etc/systemd/system/project-timeline.service.d/
```

其中：

```
override.conf
```

用于指定：

```
NOAM_BIN

PATH
```

删除后 Flask 会重新尝试调用错误的 Noam 路径。

---

### Nginx 配置

```
/etc/nginx/sites-available/default
```

其中包含：

```
/api
```

转发配置。

删除后网页将无法请求后端接口。

---

## 哪些情况下需要重新登录 Noam

通常情况下无需重新登录。

以下情况可能需要重新执行登录：

- 长时间未使用；
- 登录凭证失效；
- 更换服务器账号；
- 更换飞书账号；
- Noam 清除本地登录信息。

重新登录：

```bash
~/.local/bin/noam project auth login --device-code
```

浏览器完成授权即可。

完成后建议执行：

```bash
sudo systemctl restart project-timeline
```

---

## 哪些情况下需要重新部署

一般情况下无需重新部署整个项目。

只有以下情况需要重新部署：

- 新申请服务器；
- 服务器重装系统；
- 堡垒机被回收；
- 项目目录被误删；
- Python 环境损坏；
- Nginx 被卸载。

除此之外，仅更新代码即可。

---

## 建议定期检查

建议定期确认以下内容：

后台服务：

```bash
systemctl status project-timeline
```

同步状态：

```bash
curl http://127.0.0.1/api/sync-status
```

Noam 是否正常：

```bash
~/.local/bin/noam --version
```

Noam 是否仍已登录：

```bash
~/.local/bin/noam project --help
```

若均正常，则无需额外处理。

---

# 一句话总结

项目时间轴网页已部署至公司内网服务器，网页访问、后台服务及飞书 Project 数据同步均已验证通过。项目组成员连接公司内网后，直接访问：

```
http://xxx.xxx.xxx.xxx/
```

点击页面右上角**刷新**按钮即可同步最新数据，整个刷新过程在堡垒机服务器完成，不依赖开发者电脑在线。

后续仅需维护 `/opt/project-timeline` 项目代码及 `project-timeline.service` 服务，即可长期稳定运行。
