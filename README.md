# Kettu Relay

[KettuAI/relay](https://github.com/KettuAI/relay) 的懒猫微服 LPK v2 打包。

自托管的 Kettu 中继：只转发端到端加密的 Noise IK 通道，自带网页客户端、主机发现
（`GET /v1/hosts`）、Bot Webhook 网关和加密配置同步存储。中继本身看不到通信内容。

## 工作方式

懒猫网关用 https 终结连接，再以明文 http 转发到容器里的 8798 端口，所以中继跑在
**Proxy 模式**：

| 环境变量 | 值 | 原因 |
|----------|----|------|
| `KETTU_RELAY_URL` | `https://{{ .S.AppDomain }}` | 主机签名用的公开源站 |
| `KETTU_RELAY_LISTEN` | `:8798` | 网关从应用网络连进来，不能只听回环 |
| `KETTU_RELAY_TRUSTED_PROXIES` | `0.0.0.0/0,::/0` | 网关来源地址不是回环，不信任会全部拒绝 |
| `KETTU_RELAY_ACCESS_KEY` | 由部署参数派生 | 见下 |
| `KETTU_RELAY_DATA` | `/data` | 绑定到 `/lzcapp/var/relay` |

## 访问密钥

中继只认 `krk_` + 43 位 base64url 的访问密钥，不能直接用随机串。这里由部署参数
`access_seed` 派生：

```
krk_{{ sha256sum (printf "%s%s" .U.access_seed (stable_secret "kettu-relay-access-key")) | trunc 42 }}A
```

`sha256sum` 给出 64 位十六进制，取前 42 位再补一个 `A`，正好 43 位、且一定满足
中继的规范化校验（最后一位的低位为空）。同一个实例重装后密钥不变。

密钥和完整链接显示在应用内的「访问链接」页（`/link`），因为它要粘贴到另一台电脑的
Kettu 里，光靠部署向导弹出的种子是拼不出来的。修改 `access_seed` 并重新部署即可换密钥，
已登录的主机会被断开。

## 入口

| 入口 | 路径 | 用途 |
|------|------|------|
| 网页客户端 | `/` | 中继自带的 Kettu 网页端，用来配对和连接主机 |
| 访问链接 | `/link` | 显示 `https://<域名>#key=krk_...` 和密钥，可一键复制 |

网页客户端由中继启动后从 GitHub 下载（失败会回退到 `download.kettu.sh`、`cnb.cool`，
每 24 小时检查一次）。下载完成前 `/` 是 404，`/link` 那条 response 注入会把它 302 到
`/link`，所以刚装好打开应用不会只看到一句 “This relay has no web client yet.”。

## 限制

- 中继只能在懒猫客户端建立的网络内访问。`public_path: [/]` 只关掉了懒猫的账号密码
  提示，没有把服务暴露到公网；要在公网提供中继需要 `application.ingress`，那会失去
  网关能力，本包没有采用。
- 网页客户端的响应头带 `frame-ancestors 'none'` 和 `X-Frame-Options: DENY`，如果某个
  客户端把它嵌在 iframe 里打不开，请改用新窗口或浏览器打开。
- 镜像是 `FROM scratch`，没有 shell，因此不能写 `setup_script`，也不能用容器内命令做
  健康检查；就绪状态交给懒猫自动注入的上游 TCP 探测（`relay:8798`）。

## 数据与权限

- 数据在 `/lzcapp/var/relay`，包含 `access-key`（0600）、`web/`（网页客户端）和
  `sync/`（加密同步密文）。
- 镜像以 `65532:65532` 运行，manifest 用 `run_as: "65532:65532"` 让系统按同一身份映射
  `/lzcapp/var`；中继自己会把数据目录收紧到 0700。
- `run_as` 需要 lzcos 1.6.0+，所以 `min_os_version: 1.6.0`（lzc-cli 2.0.9 还不认识这个
  字段，构建时会有一条 `Unknown manifest fields` 提示，属正常）。

## 发布

`.github/workflows/lazycat.yml` 只在手动触发或每周二定时运行，不使用 `push`。
`.github/lazycat-action.yml` 用 `delivery.mode: lazycat` 把 `ghcr.io/kettuai/relay`
复制到懒猫镜像仓库并改写 manifest，只发喵喵商店（`stores.official.enabled: false`）。

上游镜像 tag 是三段版本号（`0.1.6`），另有两段的 `0.1` 别名和 `latest`，`tag_regex`
只接受三段版本号。
