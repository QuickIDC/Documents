# Platforms

Engine types are defined in `internal/driver/engine_config.go` and exposed by `GET /api/system/engine`.

## Platform list

| Platform | Engine type | Runs on | Controller access | Default |
|---|---|---|---|---|
| Docker / Podman | `OCInterface` | Linux / macOS | local or SSH | on |
| LXC / LXD | `LxContainer` | Linux | local or SSH | on |
| Proxmox VE | `PromoxSetup` | dedicated host | HTTPS `:8006` | on |
| VMware ESXi | `vSphereESXi` | dedicated host | HTTPS `:443` | on |
| Hyper-V | `HyperVSetup` | Windows | WinRM `:5985` | on |
| QEMU / KVM | `QEMUServer` | Linux | local or SSH (virsh) | on |
| VirtualBox | `VirtualBoxs` | Win / Linux / macOS | local `VBoxManage` | on |
| Workstation | `VMWareSetup` | Windows | vmrest `:8697` | on |
| SmolVM | `SmolVM` | Linux | local or SSH | on |
| MEmu | `MemuAndroid` | Windows | local `memuc` | on |
| OpenQZ | `OpenQZ` | dedicated master | HTTP/HTTPS API (`/index.php/api/cloud`, `apikey`) | on |
| Mofang KVM Master | `MofangKVM` | dedicated master | HTTPS API (`{base}/v1`, `access-token`) | on |

## Cloud master integration

`OpenQZ` and `MofangKVM` treat an external cloud master as a remote host type. QuickIDC manages instances through the master API and never touches the underlying KVM / PVE / Hyper-V hosts directly.

### OpenQZ

- **Server address**: OpenQZ master address such as `panel.example.com:8080` or `https://panel.example.com`; `/index.php/api/cloud` is appended automatically (a full prefix is also accepted).
- **Server user**: leave empty (the Lightboat API authenticates with `apikey`).
- **Server password**: Lightboat API key generated in OpenQZ under Site Settings → Integrations.
- **extend_data**: required `{"line_id": <id>}`; optional `expire_days` (default 3650), `ipnum` (0 = NAT, 1 = public IP, omit for auto), `data_disk_gb`, `snapshot` / `backups` / `port_num`, `task_timeout_sec` (default 600).

Supported: discovery/scan, create, delete, start/stop/reboot, reinstall, password reset, VNC console redirect, elastic resize (CPU / whole-GiB memory / outbound bandwidth / port quota), backup & restore, port forwarding. Not supported: PCI/USB passthrough, ISO mount, data disk attach/detach/move, system disk resize, traffic quota changes, inbound bandwidth changes, reverse proxy, snapshots.

### Mofang KVM Master

- **Server address**: Mofang Cloud admin API base including port and admin path, e.g. `https://1.2.3.4:8443/HS9eH2z0ot`; requests go to `{base}/v1/...`.
- **Server user / password**: Mofang Cloud admin account and password; the driver logs in for an `access-token` and re-authenticates when it expires.
- **extend_data**: required `area` or `node`; optional `store`, `type` (`host` / `lightHost` / `hyperv` / `adsl`), `ip_num` (default 1), `client`, `in_bw` / `out_bw`, `traffic_quota`, `reset_flow_day`, `body_encoding` (`json` for JSON request bodies), `task_timeout_sec`.

Supported: discovery/scan, create (waits until ready), permanent delete, on/off/reboot/hard reboot/hard off/suspend/resume, reinstall, password reset, noVNC URL, ISO mount/unmount, backup & restore, CPU/memory/bandwidth/traffic updates. Not supported: PCI/USB passthrough, data disk attach/detach, system disk resize, port forwarding, firewall, reverse proxy, snapshots.

## Capability matrix

| Platform | GPU | PCI | USB | ISO | Extra disk | Bandwidth cap | Console |
|---|---|---|---|---|---|---|---|
| Docker | — | — | — | — | — | — | Web terminal |
| LXD | — | — | — | — | — | — | noVNC |
| Proxmox | yes | yes | yes | yes | yes | yes | noVNC |
| ESXi | yes | yes | yes | yes | yes | yes | noVNC |
| Hyper-V | yes (GPU-P/DDA) | yes | — | yes | yes | min(up, down) | noVNC / RDP |
| QEMU | yes | yes | yes | yes | yes | yes | noVNC |
| VirtualBox | — | — | yes (ext pack) | yes | yes | yes | VRDE (RDP) |
| Workstation | virtual VRAM | — | yes | yes | yes | yes | noVNC |
| SmolVM | — | — | — | — | — | — | SSH |
| MEmu | — | — | — | APK instead | — | — | ADB |
| OpenQZ | — | — | — | — | — | outbound only | master console redirect |
| Mofang KVM | — | — | — | yes | — | yes | noVNC |

::: warning Backup is not snapshot
QuickIDC abstracts `CreateBackup / RestoreBackup / DeleteBackup`, not a unified snapshot chain. Availability depends on the driver.
:::

## How metadata is used

```json
{
  "QEMUServer": {
    "enabled": true,
    "is_remote": true,
    "ban_init": [],
    "tab_lock": [],
    "messages": ["VNC remote console", "qemu-guest-agent required for password reset"]
  }
}
```

- `ban_init` / `ban_edit`: fields hidden on create/edit.
- `tab_lock`: detail tabs that are locked (`pci`, `usb`, `iso`, `hdd`, `efi`, `gpu`).
- `messages`: hints shown above the form.

## Choosing a platform

| Need | Recommendation |
|---|---|
| Fast containers | Docker or LXD |
| General VMs | Proxmox VE / QEMU |
| Existing VMware | ESXi / Workstation |
| Windows stack | Hyper-V |
| Desktop test | VirtualBox |
| MicroVM | SmolVM |
| Android cloud phones | MEmu |
| Existing OpenQZ master | OpenQZ |
| Existing Mofang Cloud KVM master | MofangKVM |

## Related

- [Platform deployment](/en/deploy/platform/)
- [Host configuration](/en/deploy/host-config/)
