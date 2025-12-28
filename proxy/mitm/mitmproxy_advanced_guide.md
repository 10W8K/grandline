# mitmproxy 深度实践指南：从入门到 HTTPS 隧道构建

## 1. 简介
**mitmproxy** 是一款强大的交互式 HTTPS 代理工具。它不仅能抓包，核心能力在于使用 Python 脚本对网络流进行实时的**拦截、修改和重放**。

本文档旨在指导开发者在 macOS 环境下完成以下目标：
1. 基础环境搭建与 HTTPS 解密。
2. 使用 Python 脚本篡改数据。
3. **[高阶]** 构建基于 TLS 的安全代理网关（Secure Web Proxy）。

---

## 2. 环境搭建 (基础篇)

### 2.1 安装
推荐使用 Homebrew 进行管理（macOS）：
```bash
brew install mitmproxy
```

### 2.2 启动与基础配置
启动 Web 界面模式：
```bash
mitmweb
```
* **Web 控制台**：`http://127.0.0.1:8081`
* **代理监听端口**：`8080`

### 2.3 客户端配置（关键）
1. **网络代理设置**：
   * 进入 macOS `系统设置` -> `网络` -> `代理`。
   * ✅ 勾选 **[网页代理 (HTTP)]**。
   * 服务器：`127.0.0.1`，端口：`8080`。
   * ❌ **不要勾选** [安全网页代理 (HTTPS)]（在基础模式下）。

2. **证书信任（HTTPS 解密的核心）**：
   * 浏览器访问 `http://mitm.it`。
   * 下载 macOS/iOS 证书。
   * **安装**：双击 `.pem` 文件导入“钥匙串访问”。
   * **信任**：在钥匙串中找到 `mitmproxy` 证书 -> 右键“显示简介” -> “信任” -> 选择 **“始终信任”**。

---

## 3. Python 脚本开发 (核心篇)

mitmproxy 允许通过 Python 脚本实时修改流经的数据。

### 3.1 脚本模板
创建一个名为 `script.py` 的文件：

```python
from mitmproxy import http
import json

def request(flow: http.HTTPFlow) -> None:
    """篡改请求阶段"""
    if "httpbin.org/get" in flow.request.pretty_url:
        # 修改查询参数
        flow.request.query["user_level"] = "admin"
        print(f"[*] 请求已篡改: {flow.request.url}")

def response(flow: http.HTTPFlow) -> None:
    """篡改响应阶段"""
    if "httpbin.org/get" in flow.request.pretty_url:
        try:
            data = json.loads(flow.response.text)
            # 修改返回的 JSON 数据
            data["hacked"] = True
            flow.response.text = json.dumps(data)
            print("[+] 响应数据已注入")
        except:
            pass
```

### 3.2 加载脚本
无需重启，直接在启动时加载：
```bash
mitmweb -s script.py
```

---

## 4. 构建 HTTPS 安全代理 (高阶篇)

本节指导如何在 Localhost 上启用 **Secure Web Proxy (Proxy over TLS)**。这允许客户端通过加密隧道连接代理服务器。

### 4.1 生成 SAN 证书
由于现代浏览器（Chrome/Safari）不再信任仅包含 CN 的证书，必须生成包含 SAN (Subject Alternative Name) 的证书。

**步骤 1：创建 OpenSSL 配置文件 (`san.cnf`)**
在 `~/.mitmproxy` 目录下创建文件 `san.cnf`，内容如下：
```ini
[ req ]
default_bits       = 2048
distinguished_name = req_distinguished_name
req_extensions     = req_ext
prompt             = no

[ req_distinguished_name ]
C  = CN
ST = GD
L  = SZ
O  = MITM
CN = 127.0.0.1

[ req_ext ]
subjectAltName = @alt_names

[ alt_names ]
IP.1 = 127.0.0.1
DNS.1 = localhost
```

**步骤 2：生成并签发证书**
在终端执行以下命令（需在 `~/.mitmproxy` 目录）：
```bash
# 1. 生成私钥和 CSR
openssl req -new -key proxy-server.key -out proxy-server.csr -config san.cnf

# 2. 使用 mitmproxy CA 签发证书 (关键：注入 SAN 扩展)
openssl x509 -req -in proxy-server.csr \
    -CA mitmproxy-ca-cert.pem -CAkey mitmproxy-ca.pem -CAcreateserial \
    -out proxy-server.crt -days 365 \
    -extensions req_ext -extfile san.cnf

# 3. 打包成 PEM 格式
cat proxy-server.key proxy-server.crt > proxy-server.pem
```

### 4.2 启动服务（解决兼容性问题）
为了避免 HTTP/2 协议冲突以及证书匹配错误，必须使用以下参数启动：

```bash
mitmweb --certs "127.0.0.1=proxy-server.pem" --no-http2
```

* `--certs "127.0.0.1=..."`: 指定当客户端请求 `127.0.0.1` 时，出示刚才生成的专用证书。
* `--no-http2`: 强制使用 HTTP/1.1，解决 `CONNECT` 隧道建立时的协议报错。

### 4.3 客户端配置
1. 进入 macOS 网络设置。
2. ✅ **勾选 [安全网页代理 (HTTPS)]**。
3. 服务器：`127.0.0.1`，端口：`8080`。

---

## 5. 常见报错与排查 (Troubleshooting)

在配置 HTTPS 代理模式时可能遇到的典型错误：

| 错误代码/现象 | 原因分析 | 解决方案 |
| :--- | :--- | :--- |
| **ERR_CERT_COMMON_NAME_INVALID** | 启动参数使用了通配符 `*=`，导致访问百度时也返回了 127.0.0.1 的证书。 | 将启动参数改为精确匹配：`--certs "127.0.0.1=proxy-server.pem"` |
| **HTTP/2 protocol error: Header block missing...** | 浏览器与 mitmproxy 在 TLS 隧道内的协议协商冲突。 | 启动时添加 `--no-http2` 参数。 |
| **Client TLS handshake failed / Certificate Unknown** | 生成的证书缺少 SAN 扩展，被浏览器（如 Chrome）拒收。 | 必须使用 `san.cnf` 配置文件配合 OpenSSL 重新签发证书。 |
| **zsh: no matches found** | 命令行参数中的 `*` 被 Shell 当作通配符解析了。 | 给参数加上双引号，例如 `"*=file.pem"`。 |

---

## 6. 架构原理解析

在完成 **第 4 节** 的配置后，你的流量形成了**双重加密隧道**：

1. **外层隧道 (Outer Tunnel)**: 浏览器 <-> 代理 (127.0.0.1)。由 `proxy-server.pem` 加密。ISP 无法看到你访问的目标域名。
2. **内层隧道 (Inner Tunnel)**: 浏览器 <-> 目标服务器 (如 Baidu)。由 mitmproxy 动态 CA 证书解密。这是抓包发生的层级。