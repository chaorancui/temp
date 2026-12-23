[TOC]

## Windows 上自己编译安装 GTKWave

### 下载源码包

[GTKWave 官网](https://gtkwave.sourceforge.net/) 下载源码包。

### 自己编译安装

下载的源码包，一般已经包含生成好的 configure，所以不用跑 autogen.sh，也不需要 autoconf/automake。只要装编译器 + 依赖即可。
**一、打开 UCRT64 环境**
不要用 git-bash 或 cmd 编译，请用 MSYS2 的 UCRT64 终端：

```bash
C:\msys64\msys2_shell.cmd -ucrt64
（也可以开始菜单里找 "MSYS2 UCRT64"。）
```

**二、安装编译依赖**
在 UCRT64 终端里执行：

```bash
pacman -S --needed base-devel \
  mingw-w64-ucrt-x86_64-gcc \
  mingw-w64-ucrt-x86_64-pkgconf \
  mingw-w64-ucrt-x86_64-gtk3 \
  mingw-w64-ucrt-x86_64-zlib \
  mingw-w64-ucrt-x86_64-bzip2 \
  mingw-w64-ucrt-x86_64-xz \
  mingw-w64-ucrt-x86_64-tcl \
  mingw-w64-ucrt-x86_64-tk

pacman -S --needed gperf
```

说明：

- base-devel 提供 make 等构建工具。
- tcl/tk 是 Tcl 脚本控制台支持，可选。不需要的话可以去掉这两个包，并在下面 configure 时加 --disable-tcl。
- pacman 已经指向内网镜像（HTTP），无需额外配置。
- GTKWave 用一个 gperf（完美哈希生成器）来生成部分源码，缺它 configure 就中止。
  若提示先升级系统，可先跑一次 pacman -Syu，但如果它更新了 msys2-runtime，需要关掉终端重开再继续。

**三、配置、编译、安装**

```bash
cd /c/Users/c00619335/Downloads/gtkwave-gtk3-3.3.128

./configure --enable-gtk3 --prefix=/ucrt64 CFLAGS="-O2 -pipe" && \
make -j$(nproc) && \
make install
```

要点：

- 用 && 串起来重跑，确保 configure 成功才继续。（**中间要是报错，让ai帮忙解决吧，我发现直接下载的源码编译不过**）
- 必须加 --enable-gtk3，否则默认按 GTK+2 编译，而你没装 gtk2，会失败。
- --prefix=/ucrt64 对应磁盘上的 C:\msys64\ucrt64，装完可直接运行，且无需管理员权限。
- Windows 下老文档提到的 -mms-bitfields 在现代 MinGW-w64 的 GCC 里已是默认值，不用再加。
- make install 会一并安装 share/gtkwave、图标、man 页等。

**四、验证运行**

```bash
gtkwave --version
gtkwave
```

应输出 GTKWave Analyzer v3.3.128。装好后：

- 命令 gtkwave 可直接用（PATH 里已有 C:\msys64\ucrt64\bin，新开终端生效）。
- 双击 C:\msys64\ucrt64\bin\gtkwave.exe 也可以。
- 之前删掉的桌面快捷方式可以自己重建，指向该 exe 即可。

**五、创建快捷方式**

bin 安装在 `C:\msys64\ucrt64\bin\`，进去创建个快捷方式即可。

**常见报错对照**

| 报错                                                       | 处理                                                                                        |
| ---------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| Package gtk+-3.0 was not found                             | 确认在 UCRT64 终端里、已装 mingw-w64-ucrt-x86_64-gtk3 和 pkgconf；echo $MSYSTEM 应为 UCRT64 |
| LZMA support for VZT is enabled, but xz could not be found | 装 mingw-w64-ucrt-x86_64-xz，或加 --disable-xz                                              |
| Tcl not found, skipping                                    | 只是警告，不影响；需要 Tcl 就装 tcl/tk                                                      |
| configure: error: cannot find zlib                         | 装 mingw-w64-ucrt-x86_64-zlib                                                               |

编译期间若想清理重来，在源码目录执行 make distclean 即可。

### 卸载

卸载分两种情况，按你的需要选：
**一、卸载「自己 make install 装的 GTKWave」（保留 MSYS2）**
必须回到同一份源码目录执行（它靠 Makefile 里记录的安装清单来删）：

```bash
cd /c/Users/c00619335/Downloads/gtkwave-gtk3-3.3.128
make uninstall
```

这会删除 C:\msys64\ucrt64 下的 bin/gtkwave.exe、share/gtkwave/、man 页、图标等由 make install 装进去的文件。
想顺便清掉编译产物：

```bash
make distclean
```

想先确认它会删哪些文件，可先 dry-run：make -n uninstall。

**二、卸载「pacman 装的 GTKWave + 依赖」**
在 UCRT64 终端：

```bash
pacman -Rns mingw-w64-ucrt-x86_64-gtkwave
```

- -R 删包，-n 删配置备份，-s 顺带删掉不再被其他包依赖的依赖。
- 只删包、保留依赖：pacman -R mingw-w64-ucrt-x86_64-gtkwave
- 如果还装了 tcl/tk 等只是编译用的包，可单独：pacman -Rns mingw-w64-ucrt-x86_64-tcl mingw-w64-ucrt-x86_64-tk

**三、彻底移除整个 MSYS2 环境**
如果确定以后不再需要（不可逆，谨慎）：

1. 先在 UCRT64 终端里 make uninstall，再删目录：

   ```bash
   Remove-Item -Recurse -Force C:\msys64
   ```

2. 从用户 PATH 里去掉 C:\msys64\ucrt64\bin：

   ```bash
   $p=[Environment]::GetEnvironmentVariable('Path','User')
   $p=($p -split ';' | Where-Object { $_ -ne 'C:\msys64\ucrt64\bin' }) -join ';'
   [Environment]::SetEnvironmentVariable('Path',$p,'User')
   ```

3. 桌面快捷方式之前已删；若你自己重建过，手动删掉。

> [!warning] 补充提醒：make uninstall 只能由当初执行 make install 的那份源码树来跑；如果源码目录已被你删掉，就只能手动删 C:\msys64\ucrt64\bin\gtkwave.exe 和 C:\msys64\ucrt64\share\gtkwave\，其余图标/man 残留影响不大。
