# Portal WiFi Remote Kit

**网页认证（Captive Portal）Wi-Fi 环境下的半自动远程开机与远程控制联用方案**

A semi-automatic remote power-on and remote-control playbook for Windows PCs on captive-portal Wi-Fi: **win-wifi-portal-autologin** + **campus-wifi-guard** + external power-on hardware + remote-control software.

把两个 Windows 开源项目串成一条链路，再配合外接自动开机硬件与远程控制程序，让一台连接着“需要网页登录的 Wi-Fi”的主机可以无人值守地完成：

**远程上电 → 自动进入桌面 → 自动联网与门户认证 → 持续在线守护 → 远程控制接入**

> 本仓库是联用方案与部署说明；具体实现分别在 [win-wifi-portal-autologin](https://github.com/VivrerviV/win-wifi-portal-autologin) 和 [campus-wifi-guard](https://github.com/VivrerviV/campus-wifi-guard)。

## 方案链路

```text
外接自动开机硬件（远程上电）
        │
        ▼
Windows 自动登录（可选）          win-wifi-portal-autologin · autologon.ps1
        │
        ▼
冷启动联网 + 首次门户认证          win-wifi-portal-autologin · auto_login.js
        │
        ▼
长期低占用守护 + 掉线重认证        campus-wifi-guard · monitor_daemon.py
        │
        ▼
远程控制程序（RustDesk / ToDesk / 向日葵 / RDP …）
```

| 阶段 | 负责方 | 做什么 |
| --- | --- | --- |
| ① 远程上电 | 外接自动开机硬件（智能插座 / 远程开机卡等） | 远程触发主机通电，“半自动”的起点 |
| ② 进入桌面 | **win-wifi-portal-autologin**（`autologon.ps1`，可选） | 配置 Windows 自动登录，开机/重启后直达桌面，计划任务才能无人值守启动 |
| ③ 冷启动联网 | **win-wifi-portal-autologin**（`auto_login.js`） | 等待 USB 无线网卡就绪；完全扫不到 Wi-Fi 信号时最多自动重启一次；连接目标 Wi-Fi 并完成首次门户认证（深澜 Srun 接口 / Edge 自动填表） |
| ④ 持续守护 | **campus-wifi-guard**（`monitor_daemon.py`） | 每 10 秒轻量探测；掉线、门户会话过期或被拦截时自动回连并按需重新认证；在线时仅一个约 20 MB 的 Python 标准库进程 |
| ⑤ 远程控制 | 远程控制程序（RustDesk / ToDesk / 向日葵 / RDP 等） | 网络恢复后从外部接入，完成远程操作 |

## 两个项目为什么能互补

- **campus-wifi-guard** 的后台监控是“用户登录桌面后”才启动的计划任务，且不修改 Windows 自动登录设置——系统停在登录界面时它不会运行；
- **win-wifi-portal-autologin** 正好补上两段：可选的 Windows 自动登录（`AutoAdminLogon` + LSA Secret）直达桌面；彻底关机后的冷启动流程（等待 USB 无线网卡就绪、完全无信号时最多重启一次、连接目标 Wi-Fi 并完成首次门户认证）；
- 两者都面向 Windows 10/11，均通过计划任务自启、用 Windows DPAPI 加密保存门户凭据、支持深澜 Srun 与通用 HTML 表单门户、无第三方 npm/pip 依赖、只访问本机与所在网络的探测点/认证门户。

## 部署步骤

### 1. 开机侧：win-wifi-portal-autologin

1. 克隆/下载仓库，复制 `config.example.json` 为 `config.json`，填写 `ssid`、`portalType`、`portalBaseUrl`、`portalLoginPath` 等字段（示例地址 `192.0.2.10` 为文档占位符）。
2. 运行 `setup_credentials.cmd`，保存门户账号密码（DPAPI 加密为 `credentials.dat`，仅当前 Windows 用户可解密）。
3. 运行 `run_once.cmd` 立即试跑一次开机流程，或运行 `diagnose_network.cmd` 做只读诊断。
4. 运行 `install_autostart.cmd` 注册开机任务 `WiFiPortal-AutoLogin`（用户登录后延迟 10 秒隐藏运行 `auto_login.js`）。
5. 需要真正无人值守进入桌面时，以管理员身份运行 `enable_autologon.cmd` 开启 Windows 自动登录（仅限可信的个人电脑；不需要时用 `disable_autologon.cmd` 关闭）。
6. **一键开关（同步提供）**：`win-wifi-portal-autologin` 还提供 `switch_on.cmd` / `switch_off.cmd` / `switch_status.cmd`，一次双击即可同时开启或关闭 **Windows 开机自动登录 + 开机任务 `WiFiPortal-AutoLogin`**。首次一键开启会输入一次 Windows 密码并保存 DPAPI 加密副本 `windows_password.dat`，之后切换只需确认 UAC；关闭不删除配置、门户凭据和程序文件，随时可再一键开启。
7. 组合使用时**不要**运行 `install_monitor.cmd`（长期守护交给 campus-wifi-guard，避免装两套监控）。一键开关只控制 Windows 自动登录与 `WiFiPortal-AutoLogin`，不会影响驻留侧的 `CampusWiFiGuard-Monitor` 任务。

### 2. 驻留侧：campus-wifi-guard

1. 克隆/下载仓库，复制 `config.example.json` 为 `config.json`，填写 `network.ssid`、`portal.baseUrl`、`portal.loginPath` 等字段。
2. 运行 `cmd\set-credentials.cmd` 保存门户账号密码（DPAPI 加密）。
3. 运行 `cmd\diagnose.cmd` 做一次只读诊断（不登录、不回连）。
4. 运行 `cmd\install.cmd` 注册并启动后台任务 `CampusWiFiGuard-Monitor`（用户登录后延迟 30 秒，`pythonw.exe` 无窗口运行，异常自动重启）。
5. 日常查看 `cmd\status.cmd`；需要卸载时运行 `cmd\uninstall.cmd`。

> 两个项目各自维护自己的 `config.json` 与 `credentials.dat`，需要分别配置、分别保存一次凭据。两个计划任务名不同（`WiFiPortal-AutoLogin` 与 `CampusWiFiGuard-Monitor`），可以共存。

### 3. 外接自动开机硬件

两个项目都不负责上电，需要主机本身具备远程通电能力，常见做法：

- **智能插座 / 智能 Wi-Fi 插座** + 主板 BIOS 开启 “AC Power Loss → Power On（来电自启）”；
- **远程开机卡 / 4G 远程开机模块**（接到主板电源开关针脚）；
- **Wake-on-LAN（WOL）**：主板与网卡开启 WOL 后，由手机或路由器发魔术包唤醒（适用于睡眠/待机；彻底关机能否唤醒取决于主板与网卡是否保持待机供电）。

### 4. 远程控制程序

网络恢复后，用常用的远程控制软件从外部接入即可，例如 RustDesk、ToDesk、向日葵、Windows 远程桌面（RDP）、Parsec 等。建议为远程控制软件开启开机自启，并设置无人值守访问密码。

## 适用环境

- Windows 10 / 11（依赖 `netsh wlan` 与 Windows DPAPI）
- Python 3.9+（`pythonw.exe`，仅使用标准库）
- Node.js 22+（仅认证时按需使用）
- Microsoft Edge（浏览器自动填表路径）
- Wi-Fi 使用网页门户认证（深澜 Srun 或通用 HTML 表单）；不支持 802.1X 企业认证、客户端证书或必须用学校客户端/小程序的场景

## “半自动”的边界与注意事项

- **上电靠外接硬件**：两个项目不负责通电本身，远程开机由外接自动开机硬件完成；
- **验证码需人工**：门户要求图形验证码时，程序会打开已填好账号密码的可见浏览器，等待人工输入；
- **自动登录仅首次**：Windows 自动登录只在开机/重启后的首次登录生效，锁屏或睡眠唤醒后仍需手动解锁；
- **安全**：开启 Windows 自动登录会降低物理安全性（能接触电脑的人可直接进入桌面）；`credentials.dat` 仅当前 Windows 用户的同一台电脑可解密，换用户、重装系统或换机后需重新保存；
- **合规**：仅用于你本人有权使用的网络与账号，遵守所在学校/单位的网络使用规定。

## 相关项目

- [win-wifi-portal-autologin](https://github.com/VivrerviV/win-wifi-portal-autologin) — Windows Wi-Fi 自动连接、认证门户自动登录、冷启动恢复、可选 Windows 自动登录，并同步提供一键开启/关闭整套自动登录的开关
- [campus-wifi-guard](https://github.com/VivrerviV/campus-wifi-guard) — 轻量级 Windows 校园网后台守护：探测、自动回连、按需认证
- [process-egress-lab](https://github.com/VivrerviV/process-egress-lab) — Windows 进程出网诊断、抓包工作流与外部隧道验证工具

## License

[MIT](LICENSE) © 2026 VivrerviV