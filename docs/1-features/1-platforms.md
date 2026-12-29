# 虚拟平台

主控通过「服务器类型」（engine type）区分平台。类型列表由 `internal/driver/engine_config.go` 定义，`GET /api/system/engine` 返回当前系统可用的类型、注意事项与禁用字段。

## 平台清单

| 平台 | engine type | 运行位置 | 主控接入方式 | 默认状态 |
|---|---|---|---|---|
| Docker / Podman | `OCInterface` | Linux / macOS | 本地或 SSH 执行 `docker` | 启用 |
| LXC / LXD | `LxContainer` | Linux | 本地或 SSH 执行 `lxc` | 启用 |
| Proxmox VE | `PromoxSetup` | 独立宿主 | HTTPS API，默认 `:8006` | 启用 |
| VMware ESXi | `vSphereESXi` | 独立宿主 | HTTPS API，默认 `:443` | 启用 |
| Windows Hyper-V | `HyperVSetup` | Windows | WinRM，默认 `:5985` | 启用 |
| QEMU / KVM | `QEMUServer` | Linux | 本地或 SSH 执行 `virsh` | 启用 |
| Oracle VirtualBox | `VirtualBoxs` | Win / Linux / macOS | 本机 `VBoxManage` | 启用 |
| VMware Workstation | `VMWareSetup` | Windows | vmrest API，默认 `:8697` | 启用 |
| SmolVM（MicroVM） | `SmolVM` | Linux | 本地或 SSH | 启用 |
| MEmu 模拟器 | `MemuAndroid` | Windows | 本机 `memuc` | 启用 |
| OpenQZ（轻舟系统） | `OpenQZ` | 独立主控 | HTTP/HTTPS API（轻舟兼容接口 `/index.php/api/cloud`，`apikey`） | 启用 |
| 魔方云 KVM 主控 | `MofangKVM` | 独立主控 | HTTPS API（`{后台地址}/v1`，`access-token`） | 启用 |

## 云主控对接

`OpenQZ` 与 `MofangKVM` 把外部云主控当作一种远程主机类型接入，主控只通过对方 API 管理实例，不直接操作 KVM / PVE / Hyper-V 宿主机。

### OpenQZ

| 配置项 | 说明 |
|---|---|
| 服务器地址 | OpenQZ 主控地址，如 `panel.example.com:8080` 或 `https://panel.example.com`；驱动自动补 `/index.php/api/cloud`，也可填写完整前缀 |
| 服务器用户 | 留空（轻舟接口只用 `apikey` 鉴权） |
| 服务器密码 | OpenQZ「站点设置 → 系统对接 · 小黑财务」生成的轻舟接口密钥 |
| 服务器端口 | 可选，地址中未写端口时使用（忽略通用默认值 22） |
| extend_data | 必填 `{"line_id": 线路编号}`；可选 `expire_days`（默认 3650）、`ipnum`（0=NAT，1=公网，不填自动）、`data_disk_gb`、`snapshot` / `backups` / `port_num`、`task_timeout_sec`（默认 600） |

支持：实例发现与扫描、开通、删除、开机关机重启、重装、改密、VNC 控制台跳转、弹性调整（CPU / 整数 GiB 内存 / 出站带宽 / 端口配额）、备份与还原、端口转发（`add_port_host` / `remove_port_host`）。

不支持：PCI/USB 直通、ISO 挂载、数据盘挂载/删除/移交、系统盘扩容、流量配额调整、入站带宽调整、反向代理与快照。

> 开通与写操作返回 `task_id` 后，驱动会轮询 `task_info` 到终态才判定成功；电源类等同步接口等待约 20 秒仍未终态时视为已受理。

### 魔方云 KVM 主控

| 配置项 | 说明 |
|---|---|
| 服务器地址 | 魔方云主控后台 API 地址，含端口与后台管理员路径，如 `https://1.2.3.4:8443/HS9eH2z0ot`；驱动请求 `{地址}/v1/...` |
| 服务器用户 / 密码 | 魔方云后台 API 管理员账号与密码；驱动登录换取 `access-token` 并在过期后自动重登 |
| 服务器端口 | 可选，地址中未写端口时使用 |
| extend_data | 必填 `area`（区域 ID）或 `node`（节点 ID）；可选 `store`、`type`（`host` / `lightHost` / `hyperv` / `adsl`）、`ip_num`（默认 1）、`client`、`in_bw` / `out_bw`、`traffic_quota`、`reset_flow_day`、`body_encoding`（`json` 时改用 JSON 请求体）、`task_timeout_sec` |

支持：实例发现与扫描、开通（等待实例创建就绪）、彻底删除、开机/关机/重启/硬关机/硬重启/暂停/恢复、重装、改密、noVNC 控制台地址、ISO 挂载/卸载、备份与还原、CPU/内存/带宽/流量设置。

不支持：PCI/USB 直通、数据盘挂载/删除/移交、系统盘扩容、端口转发、防火墙、反向代理与快照。

## 能力矩阵

表中「—」表示平台驱动未提供该能力，或该字段被引擎元信息禁用。

| 平台 | GPU / 显存 | PCI 直通 | USB 直通 | ISO 挂载 | 额外数据盘 | 上下行限速 | 控制台 |
|---|---|---|---|---|---|---|---|
| Docker | — | — | — | — | — | — | Web 终端 / 日志 |
| LXD | — | — | — | — | — | — | noVNC |
| Proxmox VE | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | noVNC |
| ESXi | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | noVNC |
| Hyper-V | ✅（GPU-P/DDA） | ✅ | — | ✅ | ✅ | 仅取上下行较低值 | noVNC / RDP |
| QEMU / KVM | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | noVNC |
| VirtualBox | — | — | ✅（需扩展包） | ✅ | ✅ | ✅ | VRDE（RDP） |
| Workstation | 虚拟显存 | — | ✅ | ✅ | ✅ | ✅ | noVNC |
| SmolVM | — | — | — | — | — | — | SSH |
| MEmu | — | — | — | 以 APK 安装替代 | — | — | ADB |
| OpenQZ | — | — | — | — | — | 仅出站带宽 | 平台控制台跳转 |
| 魔方云主控 | — | — | — | ✅ | — | ✅ | noVNC |

::: warning 口径说明
「备份」不等于「快照」。主控提供的是基于平台能力的**备份 / 恢复 / 删除备份**（`CreateBackup / RestoreBackup / DeleteBackup`），并未抽象统一的「快照链」接口。是否支持取决于对应驱动实现。
:::

## 引擎元信息怎么用

`GET /api/system/engine` 返回结构示例（节选）：

```json
{
  "QEMUServer": {
    "type": "QEMUServer",
    "description": "QEMU/KVM Platform",
    "enabled": true,
    "is_remote": true,
    "platform": ["Linux"],
    "arch": ["x86_64", "aarch64"],
    "options": {},
    "messages": [
      "1、通过virsh/libvirt管理QEMU/KVM虚拟机",
      "2、支持PCI/USB设备直通",
      "3、VNC远程桌面（自动分配端口）",
      "4、修改密码需要虚拟机安装qemu-guest-agent"
    ],
    "ban_init": [],
    "ban_edit": [],
    "tab_lock": []
  }
}
```

返回的每个引擎带几组开关：`ban_init` 和 `ban_edit` 是创建、编辑时禁用的字段，`tab_lock` 锁住详情页的页签（`pci / usb / iso / hdd / efi / gpu`），`messages` 会显示在表单顶部。前端不自己维护第二份能力表，免得文档说支持、表单却报错。

## 平台选择建议

| 场景 | 推荐 |
|---|---|
| 轻量容器、快速交付 | Docker（或 LXD，取决于是否需要 systemd 环境） |
| 通用 KVM 虚拟机、可控成本 | Proxmox VE / QEMU |
| 已有 VMware 体系 | ESXi / Workstation（Windows 单机） |
| Windows 生态、Hyper-V 集群 | Hyper-V |
| 桌面级测试机 | VirtualBox（本机） |
| 极轻量 MicroVM | SmolVM（需 KVM + Firecracker/Cloud-Hypervisor） |
| 安卓云手机 | MEmu（Windows） |
| 已有 OpenQZ 主控 | OpenQZ |
| 已有魔方云 KVM 主控 | MofangKVM |

## 相关页面

- 安装各平台运行时：[虚拟化平台部署](/deploy/platform/)
- 把主机填进主控：[主机配置详解](/deploy/host-config/)
- 各平台表单限制：[实例管理](/usage/vms)
