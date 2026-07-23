# AgentTeams 本地部署方案与实施记录

> 状态：部署进行中，尚未完成端到端服务及 Element Web 验证。
>
> 本文记录本机受限环境下的部署设计、已经验证的前置条件、当前构建状态、恢复流程和经验。本文不包含 API Key、Matrix 管理员密码或容器环境变量内容。

## 1. 目标与架构

目标是在本机部署 AgentTeams 嵌入式模式，并满足以下条件：

- 复用本机 Hermes 的 `zhangyuge` LLM provider；
- 使用项目独立 Python 虚拟环境管理 Playwright 等辅助依赖；
- 实际启动 Controller、Manager、Tuwunel/Matrix、MinIO、Higress 和 Element Web；
- 使用本机无头 Chromium 打开 Element Web，而不只依赖 HTTP 探测。

项目为 Docker 嵌入式架构：

```text
AgentTeams Manager (CoPaw)
        |
AgentTeams Controller / Higress / Tuwunel / MinIO / Element Web
        |
    Docker Engine（运行在 LXD 嵌套容器内）
        |
宿主机端口代理：18088 / 18080 / 18001
```

项目根目录：`/home/ubuntu/ygz-workspace/AgentTeams`。

## 2. LLM 配置

Hermes 已配置的 `zhangyuge` provider 被映射为 AgentTeams 的 OpenAI-compatible 配置：

- Base URL：`https://api.zygtoken.com/v1`
- 模型：`gpt-5.6-sol`
- API mode：`chat_completions`
- 配置文件：`~/.config/agentteams/zhangyuge.env`
- 文件权限：`0600`
- Manager runtime：`copaw`

已验证最小 `POST /chat/completions` 请求返回 HTTP 200。密钥必须仅保留在受限环境文件中，不应写入文档、终端输出、截图或提交记录。

## 3. 本机辅助环境

项目 Python 虚拟环境：

```text
/home/ubuntu/ygz-workspace/AgentTeams/.venv
```

已安装并验证：

- `PyYAML==6.0.2`
- `playwright==1.53.0`
- `pip check`：`No broken requirements found.`

浏览器验证脚本及浏览器缓存：

```text
~/.config/agentteams/verify-ui.py
~/.cache/agentteams/playwright-browsers
```

验证脚本已用本地 HTTP fixture 验证，可以检查 HTTP 200、可见页面主体、非空标题/正文，并保存截图。

## 4. 为什么使用 LXD 嵌套 Docker

宿主机没有可用 Docker/Podman，无法无交互使用 sudo，且 rootless user namespace 被禁用。因此不能直接在宿主机运行官方 Docker 嵌入式部署。

经明确授权后，创建了可回滚的 LXD 隔离后端：

| 资源 | 用途 |
| --- | --- |
| `agentteams-pool` | `dir` 类型专用存储池 |
| `agentteams-br0` | `10.245.56.1/24` NAT 网桥，IPv6 禁用 |
| `agentteams-profile` | 根磁盘和网络设备配置 |
| `agentteams-host` | Ubuntu 24.04 嵌套 Docker 主机 |

`agentteams-host` 已启用 `security.nesting=true`，配置为 2 CPU、4 GiB 内存；其中 Docker Engine 已启动，并已通过容器网络 smoke test。

LXD host proxy：

| 宿主机地址 | 容器内目标 | 用途 |
| --- | --- | --- |
| `127.0.0.1:18088` | `127.0.0.1:18088` | Element Web |
| `127.0.0.1:18080` | `127.0.0.1:18080` | Gateway |
| `127.0.0.1:18001` | `127.0.0.1:18001` | Console |

如需完全清理，执行：

```bash
lxc delete -f agentteams-host
lxc profile delete agentteams-profile
lxc network delete agentteams-br0
lxc storage delete agentteams-pool
rm -rf /home/ubuntu/.local/share/lxd-agentteams
```

## 5. 镜像获取策略

官方安装器默认尝试拉取 AgentTeams 嵌入式镜像，但本次实施中确认下列官方标签不存在：

```text
higress-registry.cn-hangzhou.cr.aliyuncs.com/agentteams/agentteams-embedded:v1.1.2
higress-registry.cn-hangzhou.cr.aliyuncs.com/agentteams/agentteams-embedded:latest
```

这不是 LLM 或 Docker 的问题。正确替代方案是使用项目源码本地构建：

```bash
cd /root/AgentTeams
make build-embedded build-manager-copaw VERSION=latest
```

初始服务/UI 验证只需要下列镜像：

```text
agentteams/agentteams-controller:latest
agentteams/agentteams-embedded:latest
agentteams/manager-copaw:latest
```

当前项目源码已复制至 LXD 实例的 `/root/AgentTeams`；复制时排除了 `.git`、`.venv` 和浏览器缓存。LXD 内的构建副本与宿主项目工作树分离。

## 6. Legacy builder 兼容处理

LXD 内 Ubuntu 的 `docker.io` 未提供 buildx。因此：

- 不要设置 `DOCKER_BUILDKIT=1`；否则构建会因缺少 buildx 失败。
- 使用 Docker legacy builder：`env -u DOCKER_BUILDKIT make ...`。
- legacy builder 不会自动注入 BuildKit 的 `BUILDPLATFORM`，Dockerfile 中的：

  ```dockerfile
  FROM --platform=$BUILDPLATFORM ...
  ```

  在该环境会因空平台值而失败。仅在 LXD 内的 `/root/AgentTeams/agentteams-controller/Dockerfile` 构建副本中，已移除这个平台提示。

`TARGETARCH` 继续使用 Dockerfile 已有的 shell fallback，通过 `uname -m` 推导本机 `amd64`/`arm64`。

### Alpine 源带宽处理

默认 Alpine 源 `dl-cdn.alpinelinux.org` 在当前网络中测速约 12 KiB/s，`mirrors.aliyun.com` 约 5 MiB/s。

因此，LXD 构建副本的 Controller Dockerfile 中三个 `apk add` 层已在调用 `apk` 前替换软件源：

```dockerfile
RUN sed -i "s|dl-cdn.alpinelinux.org|mirrors.aliyun.com|g" /etc/apk/repositories && apk add ...
```

这些修改不在宿主项目工作树中；它们只是为无 buildx、网络受限的本地构建提供兼容性措施。

## 7. 当前构建状态与恢复步骤

### 已成功完成的阶段

- Docker legacy builder 已启动。
- Controller 的 Alpine 构建依赖已成功安装。
- Controller 的 Go 编译已经成功完成：
  - `agentteams-controller`
  - `agt`
- Higress Registry 中的构建基础镜像与 `mc` 镜像已成功拉取。

### 当前阻塞点

Controller Dockerfile 还需获取约 86 MiB 的 Kubernetes `kube-apiserver v1.31.3` 二进制。

Dockerfile 中对 `https://dl.k8s.io/...` 的单连接 `curl` 在当前网络只有约 3–7 KiB/s，预估耗时数小时。常见 Kubernetes OCI registry 会跳转到 Google Artifact Registry，当前环境中连接超时；若干公开镜像 URL 也未提供该精确版本工件。

因此已在 LXD 主机使用 `aria2` 进行 16 路、可恢复的分段下载：

```bash
aria2c \
  --max-connection-per-server=16 \
  --split=16 \
  --min-split-size=1M \
  --file-allocation=none \
  --allow-overwrite=true \
  --auto-file-renaming=false \
  --summary-interval=30 \
  -d /root/AgentTeams/agentteams-controller \
  -o kube-apiserver \
  https://dl.k8s.io/release/v1.31.3/bin/linux/amd64/kube-apiserver
```

最后一次确认时，该下载已启动并在 16 路连接下达到约 140–467 KiB/s；会话中断后不应假定下载已经完成。

### 恢复时先检查状态

```bash
lxc exec agentteams-host -- bash -lc '
  test -f /run/kube-apiserver-download.pid && cat /run/kube-apiserver-download.pid || true
  pid=$(cat /run/kube-apiserver-download.pid 2>/dev/null || true)
  if test -n "$pid" && kill -0 "$pid" 2>/dev/null; then
    echo download_state=running
  else
    echo download_state=exited
  fi
  tail -80 /var/log/kube-apiserver-download.log 2>/dev/null || true
  ls -lh /root/AgentTeams/agentteams-controller/kube-apiserver* 2>/dev/null || true
'
```

下载完成后，必须校验官方 SHA-256：

```bash
lxc exec agentteams-host -- bash -lc '
  set -eu
  cd /root/AgentTeams/agentteams-controller
  curl -fsSLo kube-apiserver.sha256 \
    https://dl.k8s.io/release/v1.31.3/bin/linux/amd64/kube-apiserver.sha256
  echo "$(cat kube-apiserver.sha256)  kube-apiserver" | sha256sum -c -
  chmod 755 kube-apiserver
'
```

校验通过后，应将 Dockerfile 的 `kube-bin` 下载阶段改为从构建上下文复制已经验证的二进制，避免构建时重新执行低速单连接下载。推荐替换逻辑：

```dockerfile
# 删除或跳过 kube-bin 下载 stage
# 在最终 stage 使用：
COPY kube-apiserver /usr/local/bin/kube-apiserver
```

之后重新构建：

```bash
lxc exec agentteams-host -- bash -lc '
  set -eu
  cd /root/AgentTeams
  rm -f /run/agentteams-image-build.pid
  nohup env -u DOCKER_BUILDKIT \
    make build-embedded build-manager-copaw VERSION=latest \
    >/var/log/agentteams-image-build.log 2>&1 &
  echo $! >/run/agentteams-image-build.pid
  echo "build_pid=$(cat /run/agentteams-image-build.pid)"
'
```

轮询构建：

```bash
lxc exec agentteams-host -- bash -lc '
  pid=$(cat /run/agentteams-image-build.pid)
  if kill -0 "$pid" 2>/dev/null; then echo build_state=running; else echo build_state=exited; fi
  tail -100 /var/log/agentteams-image-build.log
'
```

构建结束后确认三个本地镜像存在：

```bash
lxc exec agentteams-host -- docker image inspect \
  agentteams/agentteams-controller:latest \
  agentteams/agentteams-embedded:latest \
  agentteams/manager-copaw:latest
```

## 8. 使用本地镜像安装

在三个镜像均存在后，在 `agentteams-host` 创建本地安装启动器。安全环境文件必须保持 `0600`，且不在终端输出其内容。

```bash
lxc exec agentteams-host -- bash -s <<'LXD_SCRIPT'
cat >/root/run-agentteams-local-install.sh <<'EOF'
#!/usr/bin/env bash
set -euo pipefail
set -a
. /root/agentteams-zhangyuge.env
set +a
export AGENTTEAMS_INSTALL_EMBEDDED_IMAGE=agentteams/agentteams-embedded:latest
export AGENTTEAMS_INSTALL_MANAGER_COPAW_IMAGE=agentteams/manager-copaw:latest
export AGENTTEAMS_MANAGER_RUNTIME=copaw
exec /root/AgentTeams/install/agentteams-install.sh manager
EOF
chmod 700 /root/run-agentteams-local-install.sh
/root/run-agentteams-local-install.sh \
  >/var/log/agentteams-local-install.log 2>&1
LXD_SCRIPT
```

如安装失败，只输出经过脱敏的失败片段；不得输出整个环境文件、API Key、Matrix 管理员密码或完整容器环境。

## 9. 分层验证标准

### 9.1 服务与数据面

```bash
lxc exec agentteams-host -- docker ps \
  --format 'table {{.Names}}\t{{.Status}}\t{{.Image}}'

lxc exec agentteams-host -- docker exec agentteams-controller \
  curl -sf http://127.0.0.1:6167/_tuwunel/server_version

lxc exec agentteams-host -- docker exec agentteams-controller \
  curl -sf http://127.0.0.1:9000/minio/health/live

lxc exec agentteams-host -- docker exec agentteams-controller \
  agt get managers default -o json
```

这些命令应确认 Controller、Matrix/Tuwunel、MinIO 和默认 Manager 均可用。输出 Manager 信息时应避免暴露敏感字段。

### 9.2 Element Web 无头浏览器验证

从宿主项目目录执行：

```bash
cd /home/ubuntu/ygz-workspace/AgentTeams
PLAYWRIGHT_BROWSERS_PATH="$HOME/.cache/agentteams/playwright-browsers" \
  .venv/bin/python ~/.config/agentteams/verify-ui.py \
  --url http://127.0.0.1:18088 \
  --screenshot "$HOME/.cache/agentteams/agentteams-element.png"
```

通过标准：

- HTTP 状态为 200；
- Chromium 成功加载页面；
- 页面标题和可见正文非空；
- Element Web 截图已保存。

只有完成服务验证和浏览器验证后，才可以认为本地 AgentTeams 部署完成。

## 10. 实施经验

1. **先验证镜像标签存在，再启动安装器。** Registry API 可访问或基础镜像可拉取，不代表 AgentTeams 发布镜像存在。
2. **不要混用 BuildKit 与 legacy builder 假设。** 缺少 buildx 时，`DOCKER_BUILDKIT=1` 会失败；legacy builder 还需规避 BuildKit 专用的空平台变量。
3. **对网络瓶颈进行测速，而不是盲等。** Alpine 源替换和 kube-apiserver 的分段下载均来自具体测速结果。
4. **隔离后端应可回滚。** LXD 为无法直接运行 Docker 的宿主机提供替代，但需要明确管理存储、网络、端口代理与清理路径。
5. **部署验证必须覆盖用户可见界面。** 容器运行和健康检查不足以证明 Element Web 可用；浏览器加载是最后的验收步骤。
6. **秘密只在受控文件中使用。** 避免日志、文档、截图和 `docker inspect` 输出泄露 API Key、Matrix 密码等数据。
