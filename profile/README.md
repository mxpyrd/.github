<p align="center">
  <img src="./assets/banner.jpg" alt="墨雪飘影远程" width="100%">
</p>

<p align="center">
  <a href="https://rd.mxpy.cn">官网</a> ·
  <a href="https://github.com/mxpyrd/mxpyrd_windows/releases">下载 Windows 版</a> ·
  <a href="https://v.mxpy.cn">漏洞报告</a>
</p>

**墨雪飘影远程**是一套开源远程协助工具：一个 exe 就能用，局域网直连、公网 P2P 打洞、打不通自动中转，服务器可以自己搭。由人工指挥 AI 编写，作者 墨雪飘影。

## 仓库

| 仓库 | 说明 | 状态 |
| --- | --- | --- |
| [mxpyrd_windows](https://github.com/mxpyrd/mxpyrd_windows) | Windows 控制端 + 被控端，单文件，支持 Windows 7 起 | 可用 |
| [mxpyrd_macos](https://github.com/mxpyrd/mxpyrd_macos) | macOS 控制端（控制 Windows 和安卓），Apple 芯片与 Intel 通用 | 测试中 |
| [mxpyrd_android](https://github.com/mxpyrd/mxpyrd_android) | 安卓控制端 + 被控端 | 可用 |
| [mxpyrd_server](https://github.com/mxpyrd/mxpyrd_server) | ID 服务器 + 中继节点 + 网页主控，可自建 | 可用 |

全部采用 GPL-3.0 许可证。

## 能做什么

- **连得上**：局域网直接填 IP；公网用 ID，先 UDP 打洞直连，打不通再走中继。
- **自己的服务器**：ID 服务和中继可以拆开部署，多个中继节点按负载自动分配；支持准入密钥，不让陌生人用你的服务器。
- **端到端加密**：密码不出本机（PBKDF2 + HMAC 证明），画面和操作用 AES-GCM 加密，服务器和中继看不到内容。
- **画面清楚又快**：H.264 / H.265 / AV1，NVENC、AMF、QSV 显卡编码，显卡直接绘制，真彩 4:4:4，UDP 画面带纠错码和丢包重发。
- **够用的功能**：远程声音、剪贴板、文件传输（断点续传）、录屏、隐私屏、锁屏。
- **浏览器也能控**：服务器自带网页主控，打开网页即可连到被控端。

## 截图

新界面主窗口：本机 ID、一次性密码、最近连接一屏看完。

<p align="center">
  <img src="./assets/new_main.jpg" alt="新界面主窗口" width="88%">
</p>

<table>
  <tr>
    <td width="62%" align="center"><img src="./assets/new_settings.jpg" alt="新界面设置"><br><sub>设置：被控权限一目了然</sub></td>
    <td width="38%" align="center"><img src="./assets/web_viewer.jpg" alt="网页主控" width="260"><br><sub>网页主控：浏览器里直接连</sub></td>
  </tr>
</table>

经典界面、远程画面、文件传输、手机端：

<p align="center">
  <img src="./assets/screenshots.jpg" alt="经典界面、远程画面、文件传输、手机端、设置" width="100%">
</p>

## 怎么连上的

```mermaid
flowchart LR
    V[控制端<br/>Windows · macOS · 安卓 · 浏览器] -- 信令 --> S[(ID 服务器)]
    H[被控端<br/>Windows · 安卓] -- 注册 / 保活 --> S
    V <== P2P 直连（UDP + KCP） ==> H
    V -. 打不通时 .-> R[中继节点]
    R -.-> H
    S -- 分配节点 / 票据 --> R
```

连接成功后，控制端和被控端之间再做一次端到端握手，之后的所有数据都只有两端能解开。

## 反馈

- 下载与使用说明：<https://rd.mxpy.cn>
- 安全问题请走漏洞报告：<https://v.mxpy.cn>
- 其他问题欢迎在对应仓库提 Issue。
