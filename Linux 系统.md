[toc]

# Linux 系统

# 字体

## 查看已安装字体

1. 最标准的方法：`fc-list`

   大多数 Ubuntu Server 系统都预装了 `fontconfig` 工具包。你可以直接运行：

   ```bash
   fc-list
   ```

   **常用进阶用法：**
   - **只看字体名称（去重）：** `fc-list : family`
   - **查看特定的字体（如等宽字体）：** `fc-list :spacing=100` （100 通常代表 Monospace 等宽）
   - **搜索特定字体（如是否存在 "Ubuntu" 字样）：** `fc-list | grep -i "ubuntu"`

2. 如果 `fc-list` 命令不存在

   如果在执行时提示 `command not found`，说明系统没有安装 `fontconfig`。如果没有 `root` 权限，你无法通过 `apt install` 安装它，但你可以直接查看系统存放字体的**物理目录**：
   - **系统级字体目录：** `ls -R /usr/share/fonts/`
   - **用户级字体目录（你自己的）：** `ls -R ~/.local/share/fonts/` 或 `ls -R ~/.fonts/`

## 安装字体

两种方法（用户目录 vs 系统目录）的对比：

- **用户目录**：无需 root 权限，仅当前用户可用
- **系统目录**：需要 root 权限，所有用户共享

**一、安装到系统目录（需要 root 权限，所有用户共享）**

1. **安装到系统字体目录**

   ```bash
   # 将字体复制到系统字体目录
   sudo cp /path/to/your/font.ttf /usr/share/fonts/truetype/
   ```

   或者为了更好的组织，可以创建子目录：

   ```bash
   # 创建自定义字体目录
   sudo mkdir -p /usr/share/fonts/truetype/custom

   # 复制字体文件
   sudo cp /path/to/your/fonts/* /usr/share/fonts/truetype/custom/

   # 设置正确的权限
   sudo chmod 644 /usr/share/fonts/truetype/custom/*
   ```

2. **更新字体缓存**

   ```bash
   # 更新系统字体缓存
   sudo fc-cache -fv
   ```

3. **验证安装**

   ```bash
   # 列出所有字体，查找你安装的字体
   fc-list | grep "字体名称"

   # 或者查看字体详细信息
   fc-list : file family style
   ```

**补充：**

1. 常用系统字体目录：
   - `/usr/share/fonts/truetype/` - TrueType 字体
   - `/usr/share/fonts/opentype/` - OpenType 字体
   - `/usr/local/share/fonts/` - 本地安装的字体

2. 对于一些常见字体，更推荐使用包管理器：

   ```bash
   # 安装常用中文字体
   sudo apt install fonts-noto-cjk fonts-noto-cjk-extra

   # 安装文泉驿字体
   sudo apt install fonts-wqy-microhei fonts-wqy-zenhei

   # 安装思源字体
   sudo apt install fonts-source-han-sans fonts-source-han-serif
   ```

   这种方法的优点是系统会自动处理字体配置和更新。

**二、安装到用户目录（无需 root 权限，仅当前用户可用）**

1. **创建用户字体目录**（如果不存在）：

   ```bash
   mkdir -p ~/.local/share/fonts
   ```

2. **将字体文件复制到该目录**：

   ```bash
   cp /path/to/your/font.ttf ~/.local/share/fonts/
   ```

   或者如果你有多个字体文件：

   ```bash
   cp /path/to/your/fonts/* ~/.local/share/fonts/
   ```

3. **更新字体缓存**：

   ```bash
   fc-cache -fv ~/.local/share/fonts
   ```

4. **验证字体是否安装成功**：

   ```bash
   fc-list | grep "字体名称"
   ```

# 程序开机自启动

**一、Linux 开机自启动的流程与机制**

1. 通用启动链（普通 systemd 主机）

   ```log
   上电 → BIOS/UEFI → 引导器(GRUB) → 内核 → initramfs → 挂载根文件系统
     → 启动 PID 1（systemd） → 按 target 拉起各 unit → 登录界面/SSH
   ```

   - PID 1 是“用户态第一个进程”，它负责拉起其余一切。
   - 现代发行版（Ubuntu 22.04、CentOS 7+ 等）PID 1 是 systemd。
   - systemd 按 target（类似“运行级别”）组织服务：multi-user.target（无图形）、graphical.target（图形）。

2. systemd 的核心概念

   | 概念           | 说明                                                                                     |
   | -------------- | ---------------------------------------------------------------------------------------- |
   | unit           | 一个配置单元，常见类型：service（服务）、timer（定时）、socket、target（目标组）         |
   | 依赖           | Wants=/Requires=/After= 控制先后与依赖                                                   |
   | enable         | 本质是在目标 target 的 .wants/ 目录里建一个软链，表示“开机要拉起它”                      |
   | system vs user | 系统级（root，/etc/systemd/system）vs 用户级（~/.config/systemd/user，systemctl --user） |
   | user 服务      | 默认随“用户登录”启动；要开机即启（不登录也跑）需 loginctl enable-linger <user>           |

3. 其他“自启动”机制（非 systemd）

   | 机制                        | 触发点              | 说明                                                   |
   | --------------------------- | ------------------- | ------------------------------------------------------ |
   | `SysV init` / `/etc/init.d` | 老式 init           | 兼容层，现代系统多由 systemd 包一层                    |
   | `/etc/rc.local`             | 启动末尾            | 简单脚本，需可执行、以 exit 0 结尾                     |
   | cron @reboot                | cron 守护进程启动时 | 用户级可用，但依赖 cron 运行                           |
   | 桌面 autostart              | 图形登录后          | ~/.config/autostart/\*.desktop，只对 GUI 有效          |
   | 容器 entrypoint             | 容器/pod 启动       | Dockerfile ENTRYPOINT/CMD、K8s command/args、init 脚本 |
   | 登录 shell 钩子             | 用户登录时          | .bash_profile/.profile/.bashrc                         |

   关键点：“自启动”= 某个启动入口去执行你的脚本。入口在哪，决定了用哪种机制。

**二、通用设置方法（模板）**

方式 1：systemd 系统服务（普通主机首选）

`/etc/systemd/system/mydsh.service`：

```ini
[Unit]
Description=My dsh service
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=cui
ExecStart=/home/cui/.local/bin/dshctl start-foreground
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now mydsh
systemctl status mydsh
journalctl -u mydsh -f
```

注意：systemd 里没有登录 shell 的环境变量，ExecStart 要绝对路径，必要时用 Environment=/WorkingDirectory=。

方式 2：systemd 用户服务（不需要 root）

`~/.config/systemd/user/mydsh.service`，然后：

```bash
systemctl --user daemon-reload
systemctl --user enable --now mydsh
loginctl enable-linger "$USER"      # 不登录也启动
journalctl --user -u mydsh -f
```

方式 3：cron @reboot

```bash
crontab -e
# 加一行：
@reboot sleep 20; /home/cui/.local/bin/dshctl start >> /home/cui/.dsh/run/autostart.log 2>&1
```

适合“容器启动时跑一次”；注意 cron 的 PATH 很短，命令用绝对路径，必要时 sleep 等网络。

方式 4：/etc/rc.local（传统）

```bash
sudo tee /etc/rc.local >/dev/null <<'EOF'
#!/bin/sh -e
/home/cui/.local/bin/dshctl start
exit 0
EOF
sudo chmod +x /etc/rc.local
```

方式 5：桌面 autostart（仅 GUI）

`~/.config/autostart/mydsh.desktop`，对无界面服务器不适用。

**三、这台机器的真实情况（关键，必须知道）**
我查了这台机器的底层：

| 项目       | 实际情况                                                                                                              |
| ---------- | --------------------------------------------------------------------------------------------------------------------- |
| 运行形态   | K8s Pod（cgroup 里是 kubepods/.../pod...）                                                                            |
| PID 1      | /bin/bash /prepare/init.sh ...（平台自带 init 脚本），不是 systemd                                                    |
| systemd    | 二进制存在，但 /run/systemd/system 不存在 → systemd 不是 init，systemctl enable 不会在启动时生效                      |
| 根文件系统 | overlay（/、/var/spool/cron 都在 overlay 上）→ 重建 Pod 会丢                                                          |
| /home      | 独立 ext4 挂载（/dev/sdd）→ 持久                                                                                      |
| cron       | 正在运行（/usr/sbin/cron），但用户 crontab 存在 /var/spool/cron（overlay）→ 重建 Pod 丢                               |
| 登录 shell | cui 的 shell 是 /bin/bash                                                                                             |
| 登录文件   | `~/.bash_profile` 存在（不会被 init.sh 改写），而 .profile 会被 init.sh 重写、且因 `.bash_profile` 存在而被 bash 忽略 |
| 启动行为   | init.sh 启动时会多次 `su - <user> -c ...`（登录 shell），即会读 `.bash_profile`；最后 tail -f /dev/null 保活          |

结论：在这台机器上，唯一“既持久、又会在容器启动/登录时触发”的入口是 `~/.bash_profile`（/home 持久，且 su - 登录 shell 会读它）。 systemd 和 cron 的方案在这里都不可靠（前者没有 systemd，后者会因 overlay 重建丢失）。

**四、针对你的 dsh 的推荐做法**

推荐：`~/.bash_profile` 里加“带防重”的自启动钩子

```bash
# >>> dsh autostart >>>
# 作用: 容器启动(init.sh 的 su - 登录 shell)和每次 SSH 登录时，后台拉起 dsh web + 反向隧道。
# 行为: setsid 独立会话(不随终端退出) + flock 防重复 + 异步(不阻塞登录)。
# 停用: 删除或注释掉本段(到 "# <<< dsh autostart <<<"); 已启动的进程用:
#         ~/.local/bin/dshctl stop
# 查看: ~/.local/bin/dshctl status | url | logs | help
if [ -x "$HOME/.local/bin/dshctl" ]; then
    mkdir -p "$HOME/.dsh/run"
    setsid bash -c 'flock -n 9 && "$HOME/.local/bin/dshctl" start' 9>"$HOME/.dsh/run/autostart.lock" >/dev/null 2>&1 &
fi
# <<< dsh autostart <<<
```

为什么这样写：

- `setsid`：独立会话，退出登录/终端关闭不影响 dsh 和隧道。
- `flock -n`：init.sh 启动时会多次 su -，防并发重复启动。
- `&`：异步，登录不等 dsh 启动（dsh 首次约 20s 才就绪）。
- dshctl 内部用绝对路径找 dsh，不依赖 PATH。
- 日志在 ~/.dsh/run/，排查方便（dshctl logs）。

对比

| 方案                  | 触发                | 在这台机器持久性       | 需要 root | 适用          |
| --------------------- | ------------------- | ---------------------- | --------- | ------------- |
| systemd 系统/用户服务 | 开机                | ❌（无 systemd）       | 系统:是   | 普通主机      |
| cron @reboot          | cron 启动           | ❌（overlay 易失）     | 否        | 临时/当前实例 |
| ~/.bash_profile 钩子  | 容器启动(su -)+登录 | ✅（/home 持久）       | 否        | 本机最佳      |
| /etc/rc.local         | 启动 ❌             | （无 systemd/overlay） | 是        | 传统主机      |
