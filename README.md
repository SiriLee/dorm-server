# 自建服务器

把一台旧笔记本变成一台无头、长期在线、可以同时从局域网和公网通过 SSH 管理的 Linux 主机。

这份文档只讲**服务器本身**：安装介质、系统安装、SSH 与防火墙、固定地址、持续运行和 DDNS。VPN、局域网 DNS、Docker 与具体业务服务不在本文范围内。

> 实测环境：HUAWEI MateBook X（EUL-WX9，i5-10210U，16GB，512GB NVMe），Ubuntu Server 26.04.1 LTS，USB-C 千兆网卡。实例的局域网地址、MAC 和密钥路径在 `local/instance.md`（不入库）；本文使用占位符。
>
> 本文实例的命名：主机名 `dorm`，管理员 `slev`，公网域名 `dorm.srlhq.com`，公网 SSH 端口 `40022`。

安全顺序：**密钥登录验证 → 关闭密码认证 → 防火墙 → 最后才做公网端口映射**。外部高位端口只绕开运营商对常见端口的封锁，不是安全措施。

---

## 做完是什么样

- U 盘安装，没有桌面；重启后停在 `dorm login:` 这样的文字登录界面。
- SSH 只接受密钥，禁用密码认证和 root 登录。
- UFW 默认拒绝入站，只放行 SSH 并做连接频率限制。
- 路由器为有线网卡的 MAC 保留固定局域网地址。
- 外网通过高位 TCP 端口访问同一台主机的 22 端口，并用 Cloudflare DDNS 保持域名指向当前公网 IP。
- 合盖、空闲休眠、时间同步和安全更新的策略已固定。
- 已知硬件限制单独记录，不假装解决。

局域网和公网访问的是**同一个 sshd、同一个账户和同一把密钥**，只是到达它的网络路径不同：

```
局域网  ssh <USER>@<LAN_IP> ─────────────────────────────┐
                                                         ▼
公网    ssh -p <SSH_WAN_PORT> <USER>@<DOMAIN> ──路由器──> <LAN_IP>:22  sshd
                                      DNAT（高位端口→22）  （仅密钥，UFW 限速）
```

不需要两个 SSH 服务端，也不需要两个主机的 SSH 端口。

---

## 先把四层分开

1. **启动层**：U 盘只是安装器；系统最终从内置磁盘启动。U 盘退出后，服务器不再依赖它。
2. **地址层**：局域网地址由 DHCP 保留固定；公网地址可能变化；域名解析负责把名字指向当前公网地址。
3. **访问层**：sshd 监听 22；UFW 放行；路由器只转发明确列出的外部端口。
4. **运行层**：时间、更新、合盖/休眠、供电、电池和散热决定它第二天还在不在线。

每一层单独验收。局域网能连，不代表公网端口通了；公网端口显示 open，也不代表密钥登录正确。反过来，先确认密钥，再开放端口，一旦出问题更容易定位。

### 常见误解

- **公网高位端口不是安全边界**。谁扫到都会到达 sshd，真正挡住未授权访问的是密钥和防火墙。
- **路由器端口映射和 UFW 是两层**。路由器决定哪些包能到达主机；UFW 决定主机接受哪些连接。
- **UFW 看到的是主机端口**。外部 `40022 → 主机 22` 时，放行的是 22，不是 40022。
- **DNS 只负责名字到地址**。域名不带端口，SSH 仍要用 `-p <SSH_WAN_PORT>`。
- **公网 22 常被封，内网 22 照常用**。不需要改 sshd 端口；改路由器外部端口即可。
- **“公网入口”不等于“服务器权限”**。网络可达和能否登录是两回事，服务认证另算。

---

## 前提与取舍

- 一台可以**整盘擦除**的 x86-64 笔记本；所有数据已经确认不再需要。Windows 会一起消失，不做双系统。
- 安装时需要一次屏幕和键盘；装完后可以无头运行。
- 有线网络。只有 USB-C 口的超薄本通常需要一个 **USB-C 扩展坞，同时提供 USB 口和千兆网口**：一个 C 口接原装充电器，另一个接扩展坞，U 盘和网线都接在扩展坞上。
- 至少 8GB 的 U 盘一个，用来写 Ubuntu Server ISO。
- 路由器管理权限：能配置 DHCP 地址保留和端口转发。需要真实公网 IPv4 才能做公网入口；若出口落在 `100.64.0.0/10` 等共享地址段，端口映射无法从外网生效，只能退到内网使用。
- 一个可控的域名和 Cloudflare 账号（可选）。只用 IP 也能 SSH，但公网 IP 变化后客户端要跟着改；本例用 Cloudflare 托管域名并做 DDNS，纯局域网使用可跳过。
- 擦盘前完成备份；如果 Windows 开启了设备加密/BitLocker，先确认恢复密钥可用（它不阻止擦盘，但影响旧数据的读取）。保持电源接通。

硬件和固件要在擦盘前检查，因为部分厂商工具只支持 Windows。至少确认：内存/SSD 健康、无线网卡和 USB 网卡能工作、BIOS 版本；如果厂商提供固件更新，先更新。这个实例的 BIOS 没有“来电自动开机”，见后文限制。

---

## 1. 安装介质

1. 从 Ubuntu 官方下载 **Ubuntu Server** ISO，核对官方 SHA256。本文使用 `ubuntu-26.04.1-live-server-amd64.iso`。  
   官方提供的 `SHA256SUMS` 里应有对应校验值；校验不通过就不要写盘。
2. **把 ISO 作为磁盘镜像写入整个 U 盘**，不是解压后复制文件：
   - Windows：Rufus 的 DD 模式，或 balenaEtcher、USBImager；不要选“把文件拷进 U 盘”的写法。
   - Linux：`sudo dd if=ubuntu-26.04.1-live-server-amd64.iso of=/dev/sdX bs=4M status=progress conv=fsync`。`/dev/sdX` 必须是整块 U 盘，不是 `/dev/sdX1`。
3. 写入后建议读回校验，或至少用写盘工具自己的完整性校验。写入后的 U 盘是 ISO 混合结构，Windows 可能不再显示普通盘符，并提示“需要格式化”。**装机前不要点格式化。**
4. 装完系统后，U 盘可以按普通存储重新格式化（exFAT/NTFS）恢复使用；这不是硬件损坏。

注意：如果 U 盘要经 USB-C 扩展坞启动，先确认固件能看到它。不是所有扩展坞在 UEFI 启动阶段都可用；看不到时换直接连接、换一个 C 口，再检查 Secure Boot。

---

## 2. 固件与启动

- 接入：原装充电器接一个 USB-C，扩展坞接另一个；U 盘接扩展坞的 USB 口，网线接网口。
- 开机时连续按启动菜单键。华为机器通常是 **F12**；BIOS 是 **F2**。其他品牌多为 F12/F11 或 Esc。
- 在启动菜单里选 U 盘的 **UEFI** 项，不要选 Windows Boot Manager。
- 先在 Secure Boot 开启状态下尝试。Ubuntu 26.04 的引导器是签名的，可以正常工作；只有在 U 盘识别不到或启动失败时才进入 F2 → Security → 关闭 Secure Boot → F10 保存 → 再按 F12。
- 不要改成 Legacy/CSM。安装前确认内置磁盘会被识别，安装器最终会擦除整块盘。
- 固件设置里的“来电自启/AC Power Recovery”如果有，设置为 Enabled；这项支持因机型而异，这个实例没有该选项。

---

## 3. 安装系统

进入安装器后，按下面的目标选择。Ubuntu 26.04 的界面文字可能随版本略有变化，但这些问题要回答一致。

| 页面 | 选择 | 作用 |
|---|---|---|
| 安装类型 | Ubuntu Server（标准版，不是 minimized） | 不装桌面；保留正常系统组件 |
| 网络 | 有线网卡，DHCP 自动获取 | 先能用网；固定地址留到路由器里做 |
| 代理 | 留空 | 安装阶段不引入代理依赖 |
| 镜像源 | 默认源或可直连的镜像 | 本文使用清华镜像；下载失败时换一个可达镜像 |
| 存储 | `Use an entire disk`，只选内置 NVMe 盘 | **不要选安装 U 盘**（本例为 64GB）；不保留 Windows 分区 |
| 磁盘加密 | 不勾 LUKS | 无头断电重启需要免人工解锁；若必须加密，需要先解决 TPM 自动解锁 |
| LVM | 不勾选 | 单盘不需要快照/扩容层；需要这些能力时再选并确认根卷占满磁盘 |
| 账户 | 填主机名、普通用户名、密码 | 密码用于 sudo 和本地控制台；之后 SSH 仍会改成密钥 |
| SSH | 勾选 Install OpenSSH server | 先保留密码认证，等密钥登录验证后再关 |
| SSH key | 暂不导入 | 后续从客户端 `ssh-copy-id` 更直观 |
| Ubuntu Pro / Featured Server Snaps | 跳过或都不选 | 减少当前不需要的服务；以后按需加 |

确认存储摘要：目标应是内置盘，EFI 分区加一个 ext4 根分区，根分区使用整块磁盘。此实例是 512GB NVMe，根分区约 475.9GiB，没有 LVM，也没有 LUKS。**只有点击最终确认后才会擦盘。**

安装完成后选择重启，按提示移除安装介质。拔 U 盘，保留扩展坞、网线和电源，启动到纯文字登录界面；**没有桌面是正常的**。

---

## 4. 第一次登录与基线

在本地控制台用普通用户登录（密码不回显）：

```bash
hostnamectl
ip -br addr
ip route
systemctl is-active ssh
```

确认主机名、有线接口的 IPv4 地址和默认网关。这里不需要改静态 IP。

### 时间与 NTP

Ubuntu 26.04 默认已经用 **chrony** 同步时间，`systemd-timesyncd` 在新装系统中处于 inactive，这是正常现象。**不要同时启用两个时间同步服务。**

```bash
sudo timedatectl set-timezone Asia/Shanghai
timedatectl
systemctl is-active chrony
chronyc tracking
```

应看到时区 `Asia/Shanghai`、系统时钟已同步、Chrony 的 `Leap status: Normal`。

### 系统更新

```bash
sudo apt update
sudo apt full-upgrade -y
[ -f /var/run/reboot-required ] && cat /var/run/reboot-required || echo "no reboot required"
```

如有安全更新触发了重启要求，先重启再继续开放公网端口。自动安全更新应确认已启用：

```bash
apt-config dump | grep -E '^APT::Periodic::(Update-Package-Lists|Unattended-Upgrade)'
systemctl is-enabled unattended-upgrades
```

这里不需要装 Python/Node、Docker 或其他业务运行环境；等服务阶段再按需安装。

---

## 5. SSH：密钥登录与加固

先建立可用入口，再关闭弱入口。整个过程保留一个已经登录的 SSH 会话，避免把自己锁在外面。

### 5.1 客户端生成密钥并安装公钥

在当前电脑（示例为 WSL）执行，`<SSH_KEY>` 是专用私钥路径：

```bash
ssh-keygen -t ed25519 -f ~/.ssh/<SSH_KEY> -C "<USER>@<HOSTNAME>"
ssh-copy-id -i ~/.ssh/<SSH_KEY>.pub <USER>@<LAN_IP>
ssh -i ~/.ssh/<SSH_KEY> <USER>@<LAN_IP>
```

第一次连接会要求确认主机指纹，确认后输入服务器登录密码。第三步不再要求服务器密码，只可能要求你为私钥设置的 passphrase，说明密钥登录成功。每台客户端设备使用自己的密钥，不要把一把私钥复制到多台设备。

### 5.2 服务器端关闭密码和 root 登录

```bash
sudo tee /etc/ssh/sshd_config.d/00-dorm-hardening.conf >/dev/null <<'EOF'
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
PubkeyAuthentication yes
MaxAuthTries 3
EOF

sudo sshd -t
sudo sshd -T | grep -E '^(passwordauthentication|permitrootlogin|kbdinteractiveauthentication|pubkeyauthentication|maxauthtries)'
sudo systemctl reload ssh
```

四个原因：

- **`00-` 前缀**：OpenSSH 对同一选项通常采用第一次读到的值；Ubuntu 会按文件名顺序加载 `sshd_config.d/*.conf`。常见的 `50-cloud-init.conf` 可能写入 `PasswordAuthentication yes`，用 `99-` 反而可能不生效。`sshd -T` 检查的是最终生效配置。
- `PermitRootLogin no`：不允许 root 直接从 SSH 登录。
- `PasswordAuthentication no` + `KbdInteractiveAuthentication no`：关闭密码和键盘交互认证，只走公钥。保留本地控制台密码用于应急和 sudo。
- `MaxAuthTries 3`：限制单连接认证尝试次数。

`sshd -t` 只检查语法；`systemctl reload ssh` 让新连接读取配置。当前已建立的会话不会因此关闭。然后**另开一个终端**：

```bash
ssh -i ~/.ssh/<SSH_KEY> <USER>@<LAN_IP>
```

应成功；强制密码认证应失败：

```bash
ssh -o PubkeyAuthentication=no -o PreferredAuthentications=password <USER>@<LAN_IP>
```

返回 `Permission denied (publickey)` 或输入密码后被拒绝都说明密码通道已经关闭。**这一步通过之前不要做公网端口映射。**

### 5.3 UFW

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw limit 22/tcp
sudo ufw enable
sudo ufw status verbose
```

- 先放行 SSH，再 enable，否则会把新连接挡掉。
- `limit` 对单个来源的频繁连接做基础限制；它不是身份认证，真正的门仍是密钥。
- 主机始终只监听 22。以后外部端口映射进来时，UFW 看到的还是 22。
- 连接因 UFW 出错时，从仍开着的会话里删除规则，或用本地物理控制台恢复。

---

## 6. 固定地址与公网入口

### 6.1 DHCP 地址保留

查看有线网卡的 MAC：

```bash
ip -br link
```

在路由器的 DHCP 服务器里添加地址保留：网卡 MAC → 固定 `<LAN_IP>`。主机上继续使用 DHCP，不需要手写静态地址。这样地址来源只有一处，重启后不应变化；不要把保留地址和路由器自动分配池里的已有地址撞在一起。

这一步在重启验证之前做；否则公网端口映射可能指向旧地址。重启后应仍是同一个地址。

### 6.2 公网端口映射

先确认入口可达：

- 路由器 WAN 口显示的 IPv4 应与外网看到的地址一致，不能是运营商共享地址；
- 以这个实例为例，80/8080 曾被 WAN 侧丢弃，高位端口可用——不同线路结果不同，必须实测。

在路由器添加一条**TCP**端口转发：

| 外部端口 | 内部地址 | 内部端口 | 协议 |
|---|---|---|---|
| `<SSH_WAN_PORT>` | `<LAN_IP>` | 22 | TCP |

- 不要把公网 22 直接开放，也不要用 DMZ 或 UPnP 代替明确规则。
- 不需要修改 sshd 或 UFW 中的端口；UFW 放行的仍应是 22。
- 测试必须从**公网视角**进行：手机蜂窝网络或其他不在宿舍网络的机器。仅从局域网访问公网域名可能只是路由器的 NAT 回流，不能证明外部可入站。
- 高位端口不是安全措施；它只是降低被运营商阻断和无关扫描噪声的概率。

```bash
ssh -p <SSH_WAN_PORT> -i ~/.ssh/<SSH_KEY> <USER>@<DOMAIN>
```

第一次经公网地址登录时，SSH 客户端会再次确认主机指纹：`known_hosts` 按“主机名+端口”记录，之前的是 `<LAN_IP>:22`，现在是 `<DOMAIN>:<SSH_WAN_PORT>`，所以会再问一次；指纹应与局域网连接相同。

### 6.3 DNS 与客户端别名

公网域名用一条 A 记录指向 WAN IPv4，Cloudflare 上必须是 **DNS only（灰色云朵）**。橙色云朵是 HTTP 代理，不会转发 SSH。动态公网 IP 由文末的 DDNS 维护。

客户端可按网络路径准备两个别名，但它们指向同一个 sshd 和同一把密钥：

```sshconfig
Host <HOSTNAME>
    HostName <LAN_IP>
    User <USER>
    IdentityFile ~/.ssh/<SSH_KEY>
    IdentitiesOnly yes

Host <HOSTNAME>-wan
    HostName <DOMAIN>
    Port <SSH_WAN_PORT>
    User <USER>
    IdentityFile ~/.ssh/<SSH_KEY>
    IdentitiesOnly yes
```

在宿舍内用局域网路径，离开宿舍后用公网路径；不要为了“统一”而在内网强行访问公网域名，NAT 回流行为因路由器而异。

---

## 7. 长时间运行

### 7.1 合盖与休眠

编写 systemd-logind drop-in，然后屏蔽休眠目标：

```bash
sudo install -d -m 0755 /etc/systemd/logind.conf.d
sudo tee /etc/systemd/logind.conf.d/10-dorm-headless.conf >/dev/null <<'EOF'
[Login]
HandleLidSwitch=ignore
HandleLidSwitchExternalPower=ignore
HandleLidSwitchDocked=ignore
IdleAction=ignore
EOF

sudo systemctl mask sleep.target suspend.target hibernate.target hybrid-sleep.target
```

- `systemd-logind` 接收合盖和空闲事件；`ignore` 让这些事件不触发挂起。
- `mask` 从 systemd 层阻止其他程序让机器进入休眠。
- 这些设置要重启后验证：合盖等待几分钟，从另一台机器仍能 `ping`/SSH；再打开检查温度。不同固件、机型的散热差异很大，**软件上允许合盖，不等于硬件上适合长期合盖**。超薄无风扇机型尤其应保持散热位置畅通，放在硬质平面上，必要时开盖运行。
- 这台机器的 BIOS 没有“来电自动开机”，官方支持页也说明笔记本通常不支持插电自启。断电时间短时由电池维持；电池耗尽自动关机后，恢复供电仍需人工按电源键。不能把内置电池当作完整 UPS。

### 7.2 电池充电阈值

Linux 下电池可能叫 `BAT1` 而不是 `BAT0`；先看实际节点：

```bash
ls /sys/class/power_supply/
cat /sys/class/power_supply/BAT*/capacity
ls /sys/devices/platform/huawei-wmi/
```

这个实例通过 `huawei-wmi` 暴露：

```bash
sudo cat /sys/devices/platform/huawei-wmi/charge_control_thresholds
# 40 70
```

`40 70` 表示电量低于 40% 开始充、到 70% 停止。它在多次重启后仍保持，所以没有额外加开机重写服务；如果以后发现重启后恢复为 `0 100`，再增加一个在模块加载后写入的 systemd oneshot 服务。没有该接口的机型，不要强行从用户态修改电池策略。

### 7.3 其他

- 安全更新已启用；内核更新后需要重启，没有开启自动重启。重启后重新验证 IP、密钥登录和 UFW。
- BIOS/UEFI 的 Secure Boot 保持开启即可；系统正常运行不需要关闭它。
- 本地控制台字号可在紧急情况下再调整；日常通过 SSH 操作时由客户端终端控制字号，不影响服务器。

---

## 8. 扩展：DDNS

公网 IPv4 动态分配；A 记录不会自己改变。DDNS 定时检查当前出口 IP，有变化才更新 `<DOMAIN>` 的 A 记录。

需要：域名已托管在 Cloudflare、一个仅作用于该域名的 API Token、服务器能直连 Cloudflare API。Token 不要写进 Git。

### 8.1 Cloudflare Token

在 <https://dash.cloudflare.com/profile/api-tokens> 创建自定义 Token：

- 名称：`dorm-ddns`
- 权限：
  - `Zone → Zone → Read`
  - `Zone → DNS → Edit`
- 资源范围：只包含 `srlhq.com` 这个 Zone
- 过期时间：无过期时间（否则到期后 DDNS 会停）
- 客户端 IP 过滤：留空

创建后复制一次，存入密码管理器。脚本按 Zone 名查 Zone ID，因此需要 `Zone Read`；实际修改 A 记录还需要 `DNS Edit`。如果 Token 无效，Cloudflare 会返回 `9109 Invalid access token`；如果 Zone 查不到，检查 Zone 资源范围和 `Zone Read` 权限。

### 8.2 配置文件和脚本

在服务器上创建仅 root 可读的环境文件：

```bash
sudo install -m 600 /dev/null /etc/ddns.env
sudo nano /etc/ddns.env
```

内容：

```bash
CF_API_TOKEN=你的Token
CF_ZONE=srlhq.com
CF_NAME=dorm.srlhq.com
```

完整脚本见[附录 A](#附录-addns-脚本)。把它放到 `/usr/local/bin/ddns-cloudflare.sh` 并确保可执行：

```bash
sudo nano /usr/local/bin/ddns-cloudflare.sh
sudo chmod 755 /usr/local/bin/ddns-cloudflare.sh
```

脚本的要点：

- 直接向外网询问自己的出口 IP，并清除 `http_proxy` 等环境变量，避免把代理节点 IP 写进 DNS。
- 这台线路无法直连 `api.ipify.org`，所以使用可直连的 `ip.3322.net`。换网络时先实测一个返回纯 IP 的服务，并确认返回值是路由器 WAN IP。
- 先按 Zone 查询 ID，再查询指定 A 记录；IP 没变时退出，不调用写接口。
- 更新时固定 `ttl: 300`、`proxied: false`，不会把灰云变成橙云。
- 支持 `--dry-run`，打印结果但不写记录。

### 8.3 systemd 定时器

```bash
sudo tee /etc/systemd/system/ddns.service >/dev/null <<'EOF'
[Unit]
Description=Cloudflare DDNS update for dorm.srlhq.com
Wants=network-online.target
After=network-online.target

[Service]
Type=oneshot
EnvironmentFile=/etc/ddns.env
ExecStart=/usr/local/bin/ddns-cloudflare.sh
EOF

sudo tee /etc/systemd/system/ddns.timer >/dev/null <<'EOF'
[Unit]
Description=Run Cloudflare DDNS every 5 minutes

[Timer]
OnBootSec=1min
OnUnitActiveSec=5min
AccuracySec=30s

[Install]
WantedBy=timers.target
EOF

sudo systemctl daemon-reload
```

先验证再启用：

```bash
sudo bash -c 'set -a; . /etc/ddns.env; set +a; /usr/local/bin/ddns-cloudflare.sh --dry-run'
```

预期看到：

```text
public ip: <当前公网IP>
unchanged (<当前公网IP>), nothing to do
```

如果显示 `would update`，先核对 `public ip` 是否真的是路由器 WAN IP，再继续。验证通过后：

```bash
sudo systemctl enable --now ddns.timer
sudo systemctl start ddns.service
systemctl list-timers ddns.timer --no-pager
journalctl -u ddns.service -n 20 --no-pager
```

`ddns.service` 是 oneshot，执行完显示 `inactive (dead)` 且 `Result=success` 是正常的；`ddns.timer` 应是 enabled/active。不要为了让它“一直运行”而改成常驻进程。

---

## 验收

按这个顺序检查，任何一步不满足都不要继续往后：

- [ ] 冷重启后进入 `dorm login:`；没有桌面。
- [ ] `hostnamectl` 显示正确的主机名和 Ubuntu 26.04.1 LTS。
- [ ] `ip -4 -br addr` 显示保留的 `<LAN_IP>`；网线来回插拔后地址仍一致。
- [ ] `timedatectl` 显示时区正确、系统时钟已同步；`chronyc tracking` 的 `Leap status: Normal`。
- [ ] 自动安全更新两个配置项为 `"1"`，`unattended-upgrades` 为 enabled。
- [ ] 局域网密钥 SSH 成功；密码认证被拒绝；`sshd -T` 显示 `passwordauthentication no`、`permitrootlogin no`。
- [ ] `sudo ufw status verbose` 显示 active、默认 deny incoming、22/tcp LIMIT。
- [ ] 从蜂窝网络或外部主机用 `<DOMAIN>:<SSH_WAN_PORT>` 和密钥登录成功。
- [ ] 合盖后数分钟仍能从外部 `ping`/SSH；重新开盖后检查温度。
- [ ] `ddns.timer` enabled/active，`ddns.service` 最近一次 `Result=success`；A 记录与当前 WAN IP 一致。
- [ ] 已记录：本机 BIOS 不支持来电自启；电池充电阈值状态；任何其他机型限制。

---

## 常见坑

- **U 盘不是复制 ISO 文件**。写盘后 Windows 可能提示格式化，关闭提示；装完才格式化恢复。
- **用高位端口只是绕开端口封锁**，不是隐藏服务。不要在认证未加固时先开放映射。
- **UFW 放行的是内部 22**，不是外部高位端口；SSH 映射后不需要改 sshd 端口。
- **SSH 配置取第一次读到的值**。要覆盖 `50-cloud-init.conf` 的密码登录设置，用 `00-` 前缀并检查 `sshd -T`。
- **Ubuntu 26.04 用 chrony**。不要再安装/启用 systemd-timesyncd。
- **路由器 DHCP 保留、端口映射要在同一次公网验证前完成**；只改主机地址而不改映射，公网入口会打到旧主机。
- **公网测试不要只在同一个局域网做**。路由器的 NAT 回流可能让局域网测试成功，但外部入口实际不通。
- **Token 路径**：`srlhq.com` 的 `Zone Read` + `DNS Edit`；域名资源范围不要选错；`9109` 是 Token 无效，`zone not found` 常见于权限不足或范围不对。
- **DDNS 的 IP 必须来自真实出口**。有代理时，读到的是代理出口 IP，不是家宽 WAN IP；脚本已清除代理变量。
- **笔记本不等于服务器硬件**：无风扇机型的散热、电池健康、没有来电自启都是实际限制。买一个机架服务器不能自动解决这些；反过来说，解决不了也不影响基础 SSH 服务。

---

## 拆除与恢复

这个阶段没有业务数据，真正的“还原”通常就是回到普通电脑，而不是逐个卸载配置。

- **网络入口**：在路由器删除 `<SSH_WAN_PORT> → <LAN_IP>:22` 的端口转发；不再需要时删除 DHCP 保留。
- **公网 DNS**：删除/停用 DDNS 任务；不再需要时在 Cloudflare 撤销 `dorm-ddns` Token 并移除 A 记录。
- **服务器**：停用并删除 `ddns.timer`、`ddns.service`、`/usr/local/bin/ddns-cloudflare.sh`、`/etc/ddns.env`；如需收回 SSH 访问，删除 `~/.ssh/authorized_keys` 中对应公钥或直接重装系统。
- **客户端**：移除 `~/.ssh/config` 里两个 Host 段，删除 `~/.ssh/id_ed25519_dorm` 及其 `.pub`，清理 `known_hosts` 中对应条目。
- **U 盘**：按前面说明重新格式化为 exFAT/NTFS；这是恢复普通存储。
- **整机**：要彻底恢复，直接用任意安装介质擦盘重装。重装后原来的 UEFI 启动项和 SSH host key 都会变，这是预期行为；重新连接时要确认新指纹。

---

## 附录 A：DDNS 脚本

```bash
#!/usr/bin/env bash
set -euo pipefail

: "${CF_API_TOKEN:?set CF_API_TOKEN}"
: "${CF_ZONE:?set CF_ZONE}"
: "${CF_NAME:?set CF_NAME}"

API="https://api.cloudflare.com/client/v4"
AUTH=(-H "Authorization: Bearer ${CF_API_TOKEN}")
DRY_RUN=0
[[ "${1:-}" == "--dry-run" ]] && DRY_RUN=1

# Must discover the WAN address directly, never a proxy exit IP.
unset http_proxy https_proxy HTTP_PROXY HTTPS_PROXY ALL_PROXY all_proxy

CURRENT_IP=$(curl -4 -fsS https://ip.3322.net)
if [[ ! "${CURRENT_IP}" =~ ^([0-9]{1,3}\.){3}[0-9]{1,3}$ ]]; then
  echo "unexpected public IP: ${CURRENT_IP}" >&2
  exit 1
fi
echo "public ip: ${CURRENT_IP}"

ZONE_RESPONSE=$(curl -sS "${AUTH[@]}" "${API}/zones?name=${CF_ZONE}")
ZONE_ID=$(printf '%s' "${ZONE_RESPONSE}" | python3 -c 'import json,sys; r=json.load(sys.stdin).get("result") or []; print(r[0]["id"] if r else "")')
if [[ -z "${ZONE_ID}" ]]; then
  echo "zone ${CF_ZONE} not found (or token lacks access)" >&2
  printf '%s' "${ZONE_RESPONSE}" | python3 -c 'import json,sys; d=json.load(sys.stdin); print("API errors:", d.get("errors", []))' >&2 || true
  exit 1
fi

REC=$(curl -sS "${AUTH[@]}" "${API}/zones/${ZONE_ID}/dns_records?type=A&name=${CF_NAME}")
read -r REC_ID REC_IP <<<"$(printf '%s' "${REC}" | python3 -c '
import json, sys
r = json.load(sys.stdin).get("result") or []
print(r[0]["id"], r[0]["content"]) if r else print("", "")
')"

if [[ "${REC_IP}" == "${CURRENT_IP}" ]]; then
  echo "unchanged (${REC_IP}), nothing to do"
  exit 0
fi

if [[ "${DRY_RUN}" == "1" ]]; then
  echo "would update ${CF_NAME}: ${REC_IP:-<none>} -> ${CURRENT_IP}"
  exit 0
fi

BODY=$(python3 -c 'import json, sys; print(json.dumps({"type": "A", "name": sys.argv[1], "content": sys.argv[2], "ttl": 300, "proxied": False}))' "${CF_NAME}" "${CURRENT_IP}")

if [[ -z "${REC_ID}" ]]; then
  curl -fsS -X POST "${AUTH[@]}" -H 'Content-Type: application/json' --data "${BODY}" "${API}/zones/${ZONE_ID}/dns_records" >/dev/null
  echo "created ${CF_NAME} -> ${CURRENT_IP}"
else
  curl -fsS -X PUT "${AUTH[@]}" -H 'Content-Type: application/json' --data "${BODY}" "${API}/zones/${ZONE_ID}/dns_records/${REC_ID}" >/dev/null
  echo "updated ${CF_NAME}: ${REC_IP} -> ${CURRENT_IP}"
fi
```

---

## 参考

- [Ubuntu Server 26.04.1 LTS 下载](https://ubuntu.com/download/server)：镜像与最低磁盘/内存要求。
- [Ubuntu 26.04 LTS 发行说明](https://documentation.ubuntu.com/release-notes/26.04/)：Chrony 取代 systemd-timesyncd 等变更。
- [Cloudflare API Tokens](https://developers.cloudflare.com/fundamentals/api/get-started/create-token/)：Token 创建与权限。
- [Cloudflare List Zones](https://developers.cloudflare.com/api/resources/zones/methods/list)：`Zone Read` 权限要求。
- [Ubuntu Server 系统要求](https://documentation.ubuntu.com/server/reference/installation/system-requirements/)：最低 RAM 与存储建议。
- [华为：计算机断电后恢复供电的开关机说明](https://consumer.huawei.com/cn/support/content/zh-cn15675288/)：笔记本通常不支持插电自动开机。
- 相关实践：[web-hosting](https://github.com/SiriLee/web-hosting)、[dorm-wireguard](https://github.com/SiriLee/dorm-wireguard)。

## 变更日志

- 2026-12-17：初版。完成 Ubuntu Server 26.04.1 安装、SSH、UFW、固定地址、公网高位端口和 DDNS；记录硬件限制。
