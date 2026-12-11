[toc]

# 程序分析命令

## ldd

(list dynamic dependencies)

# 网络协议命令

## 终端设置代理

1. **方法一：通过环境变量（最推荐，最通用）**

   这是最标准的方法。大部分 Linux 程序（包括 `curl`、`wget`、`nvim` 等）都会自动读取 `http_proxy` 和 `https_proxy` 环境变量。

   在你的终端执行：

   ```bash
   export http_proxy="http://proxy.com:port"
   export https_proxy="http://proxy.com:port"

   # 如果代理需要账号密码，格式如下：
   export http_proxy="http://user:password@proxy.com:port"
   export https_proxy="http://user:password@proxy.com:port"
   ```

   **如果要永久生效：** 将上述两行添加到你的 `~/.bashrc`（如果你用的是 bash）或 `~/.zshrc` 文件末尾，然后执行 `source ~/.bashrc`。

   **或者提供2个文件设置环境变量**：
   `proxy_on.sh`:

   ```bash
   #!/bin/bash
   set -euo pipefail

   # --- 请修改以下为你公司的实际代理地址 ---
   PROXY_URL="http://user:password@proxy.com:port"

   export http_proxy="$PROXY_URL"
   export https_proxy="$PROXY_URL"


   # 同时设置大写版本（为了兼容性）
   export HTTP_PROXY="$PROXY_URL"
   export HTTPS_PROXY="$PROXY_URL"


   # 为 NO_PROXY 设置不走代理的地址（通常是内网地址）
   export no_proxy="localhost,127.0.0.1,localaddress,.localdomain.com"
   export NO_PROXY="localhost,127.0.0.1,localaddress,.localdomain.com"

   echo "代理已开启: $PROXY_URL"
   ```

   `proxy_off.sh`:

   ```bash
   #!/bin/bash
   set -euo pipefail

   unset http_proxy https_proxy
   unset HTTP_PROXY HTTPS_PROXY
   unset no_proxy NO_PROXY

   echo "代理已关闭"
   ```

2. **方法二：创建 curl 配置文件（类似 git config）**

   你可以专门为 `curl` 创建一个配置文件，这样即使不设置全局环境变量，`curl` 命令也会自动走代理。
   1. 创建或编辑文件：`~/.curlrc`
   2. 在文件中添加以下内容：

      ```bash
      proxy = "http://proxy.com:port"

      # 如果代理需要账号密码，格式如下：
      proxy = "http://user:password@proxy.com:port"

      # curl 跳过 SSL 验证
      insecure
      ```

      `insecure` 参数会告诉 `curl` 忽略 SSL 证书检查。

   保存后，你可以运行 `curl -I https://google.com` 测试一下是否成功。

3. **方法三：创建 wgetrc 配置文件（类似 git config）**

   你可以专门为 `wgetrc` 创建一个配置文件，这样即使不设置全局环境变量，`wgetrc` 命令也会自动走代理。
   1. 创建或编辑文件：`~/.wgetrc`
   2. 在文件中添加以下内容：

      ```bash
      # 如果代理需要账号密码，格式如下：
      http_proxy = http://user:password@proxy.com:port
      https_proxy = http://user:password@proxy.com:port

      use_proxy = on
      # 如果公司代理证书有问题，可以加上下面这行跳过检查（有风险但管用）
      check_certificate = off
      ```

## curl 命令

> [Everything curl](https://everything.curl.dev/)
> 本书旨在为普通读者和有一定经验的开发者提供趣味性和实用性。书中内容丰富，可供不同读者选择阅读。
>
> [curl 的用法指南](https://www.ruanyifeng.com/blog/2019/09/curl-reference.html)
>
> [curl 命令详解](https://handerfly.github.io/linux/2019/05/26/curl%E5%91%BD%E4%BB%A4%E8%AF%A6%E8%A7%A3/)
>
> [Linux curl 命令详解](https://www.cnblogs.com/duhuo/p/5695256.html)

`curl` 命令是一个功能强大的网络工具，它的名字就是客户端（client）的 URL 工具的意思。它能够通过 http、ftp 等方式下载文件，也能够上传文件，同时支持 HTTPS 等众多协议，还支持 POST、cookies、认证、从指定偏移处下载部分文件、用户代理字符串、限速、文件大小、进度条等特征。其实 curl 远不止前面所说的那些功能，大家可以通过 man curl 阅读手册页获取更多的信息。

类似的工具还有 wget。

1. 最基本用法（**必须加 `-O` 或 `-o`**）

   ```bash
   curl -O https://example.com/files/data.tar.gz
   ```

   - `-O`：使用服务器返回的文件名

2. 指定保存文件名

   ```bash
   curl -o my_data.tar.gz https://example.com/files/data.tar.gz
   ```

   - `-o`：自定义文件名

3. 显示下载进度（推荐）

   ```bash
   curl -L -O https://example.com/files/data.tar.gz
   ```

   - `-L`：**跟随重定向**（非常关键，很多网页下载都需要）

4. 断点续传

   ```bash
   curl -C - -O https://example.com/files/data.tar.gz
   ```

   - `-C -`：自动从已下载部分继续

5. 携带 Cookie / Header

   ```bash
   curl -L \
     -H "Cookie: sessionid=xxxxx" \
     -o data.zip \
     https://example.com/download
   ```

6. HTTPS 证书问题（内网常见）

   ```bash
   wget --no-check-certificate https://example.com/data.tar.gz
   curl -k -O https://example.com/data.tar.gz
   ```

## wget 命令

使用 `wget` 下载压缩包（推荐，语义清晰）

1. 最基本用法

   ```bash
   wget https://example.com/files/data.tar.gz
   ```

   - 直接下载文件
   - 文件名默认取自 URL 末尾

2. 指定保存文件名

   ```bash
   wget -O my_data.tar.gz https://example.com/files/data.tar.gz
   ```

   - `-O`：指定输出文件名（大写 O）

3. 后台下载（大文件常用）

   ```bash
   wget -b https://example.com/files/data.zip
   ```

   - 在后台运行
   - 进度写入 `wget-log`
   1. 断点续传（非常重要）

   ```bash
   wget -c https://example.com/files/data.tar.gz
   ```

   - 网络中断后可继续下载
   - 对大压缩包尤其有用

4. 需要登录 / Cookie 的网页

   如果压缩包下载需要登录态：

   ```bash
   wget \
     --load-cookies cookies.txt \
     https://example.com/private/data.tar.gz
   ```

   （通常 cookies.txt 可通过浏览器导出）

5. 很多带鉴权的下载链接

   这是因为你的下载链接带了 query 参数 (?Expires=...&Signature=...)，wget 默认会把整个 URL 当作文件名的一部分，导致文件名变得很奇怪。

   ```bash
   wget --no-check-certificate --content-disposition URL
   ```

6. HTTPS 证书问题（内网常见）

   ```bash
   wget --no-check-certificate https://example.com/data.tar.gz
   curl -k -O https://example.com/data.tar.gz
   ```

## 真实网页下载的常见坑

1. 网页链接不是直链

   很多网页中，点“下载”按钮，实际是跳转（302 / 301）。

   解决方案：
   - `curl`：必须加 `-L`
   - `wget`：默认会跟随

2. 实际返回的是 HTML，而不是压缩包

   常见原因：未登录，或者 Cookie / token 缺失。

   检查方法：`file data.zip`，如果看到：`HTML document text`，说明下载的是网页，不是压缩包。

3. HTTPS 证书问题（内网常见）

   ```bash
   wget --no-check-certificate https://example.com/data.tar.gz
   curl -k -O https://example.com/data.tar.gz
   ```

## scp 命令

> [Docs » 工具参考篇 » 18. scp 跨机远程拷贝](https://linuxtools-rst.readthedocs.io/zh-cn/latest/tool/scp.html)
> 帮助文档：`man scp`

scp 是 secure copy 的简写，用于在 Linux 下进行远程拷贝文件的命令，和它类似的命令有 cp，不过 cp 只是在本机进行拷贝不能跨服务器，而且 scp 传输是加密的。当你服务器硬盘变为只读 read only system 时，用 scp 可以帮你把文件移出来。

> :page_with_curl: **注解：**
> 类似的工具有 rsync；scp 消耗资源少，不会提高多少系统负荷，在这一点上，rsync 就远远不及它了。rsync 比 scp 会快一点，但当小文件多的情况下，rsync 会导致硬盘 I/O 非常高，而 scp 基本不影响系统正常使用。

**命令格式**：

```bash
scp [参数] [原路径] [目标路径]
```

**命令参数**：

- `-1` 强制 scp 命令使用协议 ssh1
- `-2` 强制 scp 命令使用协议 ssh2
- `-4` 强制 scp 命令只使用 IPv4 寻址
- `-6` 强制 scp 命令只使用 IPv6 寻址
- `-B` 使用批处理模式（传输过程中不询问传输口令或短语）
- `-C` 允许压缩。（将-C 标志传递给 ssh，从而打开压缩功能）
- `-p` 留原文件的修改时间，访问时间和访问权限。
- `-q` 不显示传输进度条。
- `-r` 递归复制整个目录。
- `-v` 详细方式显示输出。scp 和 ssh(1)会显示出整个过程的调试信息。这些信息用于调试连接，验证和配置问题。
- `-c` cipher 以 cipher 将数据传输进行加密，这个选项将直接传递给 ssh。
- `-F` ssh_config 指定一个替代的 ssh 配置文件，此参数直接传递给 ssh。
- `-i` identity_file 从指定文件中读取传输时使用的密钥文件，此参数直接传递给 ssh。
- `-l` limit 限定用户所能使用的带宽，以 Kbit/s 为单位。
- `-o` ssh_option 如果习惯于使用 ssh_config(5)中的参数传递方式，
- `-P` port 注意是大写的 P, port 是指定数据传输用到的端口号
- `-S` program 指定加密传输时所使用的程序。此程序必须能够理解 ssh(1)的选项。

**使用示例**：

1. **从本地拷贝文件到远程服务器**：

   ```bash
   scp /path/to/local/file username@remote_host:/path/to/remote/directory
   scp /path/to/local/file remote_host:/path/to/remote/directory

   # 例如，把本地的 `file.txt` 拷贝到远程服务器的 `/home/user/` 目录：
   scp file.txt user@192.168.1.10:/home/user/
   ```

   指定了用户名，命令执行后需要输入用户密码；如果不指定用户名，命令执行后需要输入用户名和密码；

2. **从远程服务器拷贝文件到本地**：

   ```bash
   scp username@remote_host:/path/to/remote/file /path/to/local/directory

   # 例如，从远程服务器的 `/home/user/` 目录下载 `file.txt` 到本地：
   scp user@192.168.1.10:/home/user/file.txt /path/to/local/directory
   ```

3. **递归拷贝目录**： 使用 `-r` 选项，可以拷贝整个目录：

   ```bash
   scp -r /path/to/local/directory username@remote_host:/path/to/remote/directory
   ```

4. **指定端口号**： 如果远程服务器的 SSH 服务运行在非标准端口（例如 10086），你可以通过 `-P` 选项指定端口：

   ```bash
   scp -P 10086 file.txt user@192.168.1.10:/home/user/
   ```

5. **使用 SSH 密钥文件**： 如果你需要使用 SSH 密钥进行认证，可以使用 `-i` 选项指定密钥文件：

   ```bash
   scp -i /path/to/private_key file.txt user@192.168.1.10:/home/user/
   ```

6. **显示详细信息**： 使用 `-v` 选项来查看详细的传输过程：

   ```bash
   scp -v file.txt user@192.168.1.10:/home/user/
   ```

7. **启用压缩**： 使用 `-C` 选项来启用压缩，以加快大文件的传输速度：

   ```bash
   scp -C largefile.zip user@192.168.1.10:/home/user/
   ```

`scp` 是一个非常方便且安全的工具，适用于快速传输文件。如果你有需要使用 SSH 协议进行文件传输的场景，`scp` 可以高效地帮助你完成工作。

## rsync 命令

`rsync` 是一个强大的文件同步和传输工具，通常用于在本地或远程主机之间同步文件和目录。它的主要优势是**支持增量备份和高效的数据传输**，能够只传输已更改的部分数据，而不必每次都传输完整的文件。

**基本语法：**

```bash
Usage: rsync [OPTION]... SRC [SRC]... DEST
  or   rsync [OPTION]... SRC [SRC]... [USER@]HOST:DEST
  or   rsync [OPTION]... SRC [SRC]... [USER@]HOST::DEST
  or   rsync [OPTION]... SRC [SRC]... rsync://[USER@]HOST[:PORT]/DEST
  or   rsync [OPTION]... [USER@]HOST:SRC [DEST]
  or   rsync [OPTION]... [USER@]HOST::SRC [DEST]
  or   rsync [OPTION]... rsync://[USER@]HOST[:PORT]/SRC [DEST]
The ':' usages connect via remote shell, while '::' & 'rsync://' usages connect
to an rsync daemon, and require SRC or DEST to start with a module name.
```

**常见选项：**

- `-a`: 归档模式，表示递归复制并保持文件的权限、时间戳等属性(已包含 `-r`)
- `-z`: 压缩文件数据，减少传输数据量，以减少传输时间
- `-r`: 递归复制整个目录
- `-u`: 仅复制源文件比目标文件新的文件
- `--delete`: 删除目标目录中源目录没有的文件
- `--exclude=PATTERN`: 匹配 PATTERN，排除文件或目录
- `--exclude-from=FIL`: 匹配 FILE 中的规则，排除文件或目录
- `--include=PATTERN`: 匹配 PATTERN，不进行 exclude
- `--include-from=FIL`: 匹配 FILE 中的规则，不进行 exclude
- `-l`: 保留符号链接
- `-t`: 保留时间戳
- `-p`: 保留文件权限
- `-g`: 保留文件的组信息
- `-o`: 保留文件的拥有者信息
- `-x`: 防止跨文件系统，限制同步到单一文件系统
- `-e`: 使用自定义远程 shell（可指定如 SSH 端口）进行传输
- `-v`: 显示详细输出
- `--partial`: 保留已传输的部分文件
- `--progress`: 显示传输进度
- `-P`: 等同于 --partial 和 --progress，在文件传输过程中显示进度，并保留已传输的部分文件。
- `-h`: 以易读的格式显示文件大小（例如 KB、MB、GB）
- `--dry-run`: 模拟同步过程，但不实际执行任何操作
- `-m`: rsync 在传输完成后，如果某个目录下没有任何实际传输的文件，就不在目标端创建这个目录。

**目录后加不加 `/`：**

| 情况                     | 拷贝结果                                                          |
| ------------------------ | ----------------------------------------------------------------- |
| 源目录末尾加 `/`         | 拷贝<font color=red>源目录中的内容</font>，而不复制源目录本身     |
| 源目录末尾不加 `/`       | 拷贝<font color=red>整个目录</font>（包括其本身）复制到目标目录中 |
| 目标目录末尾加或不加 `/` | 一般无实际区别，除非目标不存在                                    |

假设当前目录结构如下：

```bash
/home/user/
├── source/
│   ├── file1.txt
│   └── file2.txt
└── destination/
```

1. `rsync -av source/ destination/`
   - 拷贝的是 `source` **目录中的内容** 到 `destination` 目录中。
   - `destination` 目录最终变为：

     ```log
     /home/user/destination/
     ├── file1.txt
     └── file2.txt
     ```

2. `rsync -av source destination/`
   - 拷贝的是 `source` **整个目录（包括其名称）** 到 `destination`。
   - `destination` 目录最终变为：

     ```log
     /home/user/destination/source/
     ├── file1.txt
     └── file2.txt
     ```

3. `rsync -av source/ destination` vs `rsync -av source/ destination/`
   - 如果 `destination` 存在，它们效果是一样的；
   - 如果 `destination` 不存在：
     - `destination` 会被创建为新的目录；
     - 加 `/` 不影响拷贝内容，但更推荐用 `/` 表明是目录意图。

4. 常见错误理解
   - **误以为加不加 `/` 没区别**：实际上差异很大，会导致最终目录结构不同。
   - **目标目录是否存在影响结果**：若目标目录不存在，`rsync` 会根据源路径决定最终路径。

**常见用法：**

1. **本地文件同步**

   将本地文件或目录同步到另一个本地目录。

   ```bash
   rsync -av /path/to/source/ /path/to/destination/
   ```

   - `-a`：归档模式，表示递归复制文件并保持文件的权限、时间戳等属性。
   - `-v`：显示详细输出。

   例如，将 `/home/user/source/` 目录中的内容同步到 `/home/user/destination/` 目录：

   ```bash
   rsync -av /home/user/source/ /home/user/destination/
   ```

2. **远程同步**

   `rsync` 默认使用 SSH 协议进行远程文件传输，可将文件从本地复制到远程服务器，或将远程服务器的文件同步到本地。如果你希望指定一个自定义的 SSH 端口，可以使用 `-e` 选项来设置 SSH 的命令。

   ```bash
   # 从本地复制到远程服务器：
   rsync -av /path/to/source/ user@remote_host:/path/to/destination/
   # 从远程服务器复制到本地：
   rsync -av user@remote_host:/path/to/source/ /path/to/destination/
   # 使用 SSH 自定义端口
   rsync -av -e 'ssh -p 2222' /path/to/source/ user@remote_host:/path/to/destination/
   ```

3. **增量备份**

   `rsync` 的一个重要功能是增量备份，它只会复制自上次同步以来发生变化的文件。这是通过记录每个文件的修改时间和大小来实现的。

   ```bash
   rsync -av --delete /path/to/source/ /path/to/destination/
   ```

   - `--delete`：删除目标目录中在源目录中不存在的文件。这通常用于保持目标目录与源目录的完全一致。

4. **排除/包含某些文件或目录**
   1. **排除指定文件或目录**
      使用 `--exclude` 选项，多个排除规则就写多次 `--exclude`。
      或使用 `--exclude-from` 选项，指定一个文件，该文件每行对应一个排除规则。

      ```bash
      rsync -av \
         --exclude '*.log' \
         --exclude '*.git' \
         source/ destination/
      ```

   2. **仅包含指定文件或目录**

      先使用 `--include`/`--include-from` 指定要同步的内容，最后用 `--exclude='*'` 排除其他所有内容。

      > :warning: 注意：`--include` 中路径是相对于 `source/` 的，不是绝对路径。
      > 如果想匹配 source/ 的内层目录的文件而不指定内层目录（如下面 `subdir`），需要加上 `--include='*/'`，这样就可以进入内层目录去找到你想要的 `*.xx/` 等文件。如果不加，rsync 会一上来就排除整个目录，连里面的文件都不会检查。

      ```bash
      rsync -av \
         --include='file1.txt' \
         --include='subdir/data.csv' \
         --exclude='*' \
         source/ destination/
      rsync -av \
         --include='*/' \
         --include='file1.txt' \
         --include='data.csv' \
         --exclude='*' \
         source/ destination/
      ```

   3. **--include 和 --exclude 解释**

      `--include` 本身**不会自动排除其他文件**。如果你只使用 `--include` 而不加 `--exclude='*'`，那么默认是「同步所有文件」，只是在你指定的 `--include` 文件上**优先匹配**，并不会阻止其他文件也被同步。因此若想「仅同步指定文件」，需加上写 `--exclude='*'`。

      `rsync` 的匹配规则是「顺序判断」的，流程大致如下：
      1. 遇到 `--include`：如果文件/路径匹配到，**标记为“保留”**。
      2. 遇到 `--exclude`：如果匹配到，**标记为“忽略”**。
      3. 如果什么都不匹配，默认是包含。

      > :pushpin: `--include` 是一个「白名单」，但 rsync 默认是「全允许」的。所以你必须配合 `--exclude='*'` 才能让 `--include` 生效为「只包含这些，其他都不要」。

   4. 过滤顺序敏感
      - 在递归目录时，**目录本身也要通过过滤**。`*.c` / `*.h` 不匹配目录名，目录会先被 `--exclude="*"` 排除，导致 根本不会进入**子目录**去寻找 `.c` / `.h` 文件。
      - `--include="*/"` 放在最前面，让所有目录通过， 才能递归进去找目标文件。
      - `--include` 和 `--exclude` 的顺序敏感的。即：

        过滤规则是**按顺序逐条匹配**的，对每个文件， 从上到下扫描规则，**第一条匹配的规则生效，后续规则忽略**。所以顺序不同，结果可能完全不同：

        ```bash
        # 先排除所有，再包含 .c —— .c 文件已经被第一条排除了，include 不会"撤销"它
        --exclude="*" --include="*.c"   # ❌ 结果：什么都不打包

        # 先包含 .c，再排除所有 —— .c 先匹配到 include，后面的 exclude 不再作用于它
        --include="*.c" --exclude="*"   # ✅ 结果：只打包 .c 文件
        ```

**高级用法：**

1. **限制带宽使用**

   如果你希望限制 `rsync` 使用的带宽，可以使用 `--bwlimit` 选项。例如，限制带宽为 1MB/s：

   ```bash
   rsync -av --bwlimit=1024 /path/to/source/ user@remote_host:/path/to/destination/
   ```

2. **比较文件**

   使用 `--itemize-changes` 选项可以显示文件同步时的变化：

   ```bash
   rsync -av --itemize-changes /path/to/source/ /path/to/destination/
   ```

   该命令会输出详细的文件变化信息，类似于：

   ```shell
   >f+++++++++ file1
   >f+++++++++ file2
   ```

3. **使用 `rsync` 进行镜像同步**

   如果你想将一个目录完全复制到另一个位置，并删除目标位置中不再存在的文件，可以使用以下命令：

   ```bash
   rsync -av --delete /path/to/source/ /path/to/destination/
   ```

4. **只同步文件的元数据**

   如果你只关心文件的时间戳和权限等元数据，不需要同步文件内容，可以使用 `-c`（--checksum）选项，通过比较文件校验和来确定是否需要同步文件。

   ```bash
   rsync -avc /path/to/source/ /path/to/destination/
   ```

5. **模拟执行而不实际同步：**

   ```bash
   rsync -av --dry-run /data/ user@remote_host:/backup/
   ```

**总结：**

`rsync` 是一个非常高效、灵活的工具，适用于文件同步、备份和远程传输。它能够处理本地和远程文件的增量同步，并通过多种选项提供高效的数据传输、压缩、排除和文件比较等功能。通过合理配置和选择选项，`rsync` 可以极大地简化和加速大规模数据的同步任务。

## rsync 安装

**一、Linux 系统安装 rsync**

绝大多数 Linux 发行版都默认预装了 `rsync`。你可以先用下面的命令检查一下是否已经安装：

```bash
rsync --version
```

如果系统提示“命令未找到”，再用对应的包管理器安装即可。

| 发行版               | 包管理器 | 安装命令                                   |
| :------------------- | :------- | :----------------------------------------- |
| **Debian / Ubuntu**  | `apt`    | `sudo apt update` `sudo apt install rsync` |
| **RHEL / CentOS 7**  | `yum`    | `sudo yum install rsync`                   |
| **Fedora / RHEL 8+** | `dnf`    | `sudo dnf install rsync`                   |
| **Arch Linux**       | `pacman` | `sudo pacman -S rsync`                     |
| **openSUSE**         | `zypper` | `sudo zypper install rsync`                |
| **Gentoo**           | `emerge` | `sudo emerge rsync`                        |

**二、Windows 系统安装 rsync**

Windows 没有原生 `rsync` 命令，需要通过第三方工具或环境来使用。这里有几种主流方法：

- **方法一：使用 Windows Subsystem for Linux (WSL)（最推荐）**
  这是体验最接近 Linux 原生环境的方法。
  1. **启用 WSL**：在“控制面板” -> “程序” -> “启用或关闭 Windows 功能”中，勾选“**适用于 Linux 的 Windows 子系统**”并确定。
  2. **安装 Linux 发行版**：打开 Microsoft Store，搜索并安装你喜欢的发行版（如 Ubuntu）。
  3. **安装 rsync**：启动安装好的 Linux 终端，参照上方的 Linux 安装命令（如 `sudo apt install rsync`）进行安装。
- **方法二：使用 Cygwin**
  Cygwin 能在 Windows 上提供类 Linux 的环境和工具。
  1. **下载安装程序**：从 [Cygwin 官网](https://www.cygwin.com/) 下载 `setup.exe`。
  2. **运行并选择包**：运行安装程序，在“**选择软件包**”界面，搜索 `rsync`，在“**Net**”分类下找到并标记安装。
  3. **完成安装**：继续完成后续安装步骤即可。
- **方法三：使用独立打包的 rsync**
  对于不想安装整个环境的用户，可以使用独立打包版本。
  1. **下载**：从开源项目（如 [rsync-win](https://github.com/rn7s2/rsync-win)）的 Releases 页面下载 `rsync-win.zip`。
  2. **解压**：将压缩包解压到一个文件夹。
  3. **配置环境变量**：将包含 `rsync-win.exe` 的文件夹路径添加到系统的 `PATH` 环境变量中，以便在任意目录下调用。
- **方法四：使用 cwRsync**
  `cwRsync` 是专为 Windows 打包的 `rsync` 客户端和服务端套件。从其官网下载安装包，按提示安装即可。

**三、验证安装**

```bash
rsync --version
```

如果能看到版本信息，就说明安装成功了。

## ssh-keygen

> [ssh-keygen](http://linux.51yip.com/search/ssh-keygen)

ssh-keygen 用于为 ssh(1)生成、管理和转换认证密钥，包括 RSA 和 DSA 两种密钥。**密钥类型可以用 -t 选项指定**。如果没有指定则默认生成用于 SSH-2 的 RSA 密钥。

通常，这个程序产生一个密钥对，并要求**指定一个文件存放私钥**，同时将公钥存放在附加了".pub"后缀的同名文件中。

程序同时要求输入一个密语字符串(passphrase)，空表示没有密语(主机密钥的密语必须为空)。

密语和口令(password)非常相似，但是密语可以是一句话，里面有单词、标点符号、数字、空格或任何你想要的字符。好的密语要 30 个以上的字符，难以猜出，由大小写字母、数字、非字母混合组成。密语可以用 -p 选项修改。丢失的密语不可恢复。如果丢失或忘记了密语，用户必须产生新的密钥，然后把相应的公钥分发到其他机器上去。

RSA1 的密钥文件中有一个**"注释"字段**，可以方便用户标识这个密钥，指出密钥的用途或其他有用的信息。创建密钥的时候，注释域初始化为"user@host"，以后可以用 -c 选项修改。

```shell
 -C comment 提供一个新注释
 -f filename 指定密钥文件名。(要输入完整路劲，否则在当前路径下生成)
-P passphrase 提供(旧)密语。
-t type  指定要创建的密钥类型。可以使用："rsa1"(SSH-1) "rsa"(SSH-2) "dsa"(SSH-2)

ssh-keygen -t rsa -C "user@host" -f "id_rsa_user@host"
```

## ssh 命令

> 参考：
>
> ```shell
> man ssh
> ```

Linux 一般作为服务器使用，而服务器一般放在机房，你不可能在机房操作你的 Linux 服务器。

这时我们就需要远程登录到 Linux 服务器来管理维护系统。

Linux 系统中是通过 ssh 服务实现的远程登录功能，默认 ssh 服务端口号为 22。

SSH 为 Secure Shell 的缩写，由 IETF 的网络工作小组（Network Working Group）所制定。

SSH 为建立在应用层和传输层基础上的安全协议。

```shell
ssh [-46AaCfGgKkMNnqsTtVvXxYy] [-B bind_interface]
    [-b bind_address] [-c cipher_spec] [-D [bind_address:]port]
    [-E log_file] [-e escape_char] [-F configfile] [-I pkcs11]
    [-i identity_file] [-J [user@]host[:port]] [-L address]
    [-l login_name] [-m mac_spec] [-O ctl_cmd] [-o option] [-p port]
    [-Q query_option] [-R address] [-S ctl_path] [-W host:port]
    [-w local_tun[:remote_tun]] destination [command [argument ...]]
```

ssh connects and logs into the specified destination, which may be specified as either `[user@]hostname` or a URI of the form
`ssh://[user@]hostname[:port]`. The user must prove their identity to the remote machine using one of several methods (see below).

常用登录命令：

```shell
ssh -p 22 my@127.0.0.1
# 输入密码：
```

**-p** 后面是端口

**my** 是服务器用户名

**127.0.0.1** 是服务器 ip

回车输入密码即可登录

### ssh 免密登录

参考链接：

1. [设置 SSH 通过秘钥登录](https://www.runoob.com/w3cnote/set-ssh-login-key.html)
2. [ssh 免密登录配置方法及配置](https://blog.csdn.net/weixin_44966641/article/details/123955997) ----主要
3. [VSCode——SSH 免密登录](https://blog.csdn.net/qq_45779334/article/details/129308235?spm=1001.2101.3001.6650.2&utm_medium=distribute.pc_relevant.none-task-blog-2%7Edefault%7ECTRLIST%7ECtr-2-129308235-blog-123031276.235%5Ev43%5Epc_blog_bottom_relevance_base3&depth_1-utm_source=distribute.pc_relevant.none-task-blog-2%7Edefault%7ECTRLIST%7ECtr-2-129308235-blog-123031276.235%5Ev43%5Epc_blog_bottom_relevance_base3&utm_relevant_index=4) ----主要
4. [连接远程服务器总是要输入密码（rsa 验证无用）](https://www.cnblogs.com/coldchair/p/18760176)
5. [git/ssh 捋不清的几个问题](https://www.barretlee.com/blog/2014/03/11/cb-problems-in-git-when-ssh/)
6. [解决使用两台主机的 VSCode 远程连接同一个服务器账户出现的配置冲突问题](https://blog.csdn.net/holyball/article/details/130109637)

配置流程：

1. **生成秘钥对**

   在本地机器上生成公钥、私钥：（一路回车默认即可）

   ```shell
   # 自行查阅命令参数，-t 秘钥类型；-C 注释；-f 生成文件名；
   # 最好先进入 `~/.ssh` 目录，这样文件直接生成在这个目录下。
   ssh-keygen -t rsa -C "xxx" -f "path/id_rsa_xxx"
   ```

   可以在 `~/.ssh` 目录下看到两个秘钥文件，即我们刚生成的私钥 `iid_rsa_xxx` 和公钥 `iid_rsa_xxx.pub`（具体名称取决于你的命名）。

2. **上传公钥到服务器**

   在本地机器上生成秘钥对之后，需要将公钥 `iid_rsa_xxx.pub` 中的内容放到对应服务器上的 `~/.ssh/authorized_keys` 文件中，此步有 2 种方式：

   ```shell
   # 1.通过 ssh-copy-id 命令，命令有点类似 scp，需要输入密码
   ssh-copy-id -p 22 -i /path/id_rsa_xxx.pub user@host
   ssh-copy-id -i /path/id_rsa_xxx.pub -o ProxyJump=<jump-user>@<jump-server>:2222 -p 2223 <target-user>@<target-host>

   # 2.手动将直接将公钥文件内容拷贝到服务器的 ~/.ssh/authorized_keys 文件中，没有文件则创建文件
   ```

   `ssh-copy-id`要求**所有选项必须位于目标主机名之前**，把`-i ~/.ssh/id_rsa_xxx.pub`放在了主机名`<target-user>@<target-host>`的后面，会导致程序多解析了一个参数。

3. **文件权限配置**
   - ssh 密钥登录时，用户的 `~/.ssh` 目录及其内部文件（如 `authorized_keys`）的权限设置必须严格（安全性考虑），**否则 SSH 认证会失败**。
   - 用户 Home 目录的权限过于宽松**也会导致 SSH 无法正常使用密钥认证**。该目录权限应该为 `755（drwxr-xr-x）`。

   ```shell
   # 设置 `～/.ssh` 和 `~/.ssh/authorized_keys` 权限
   chmod 700 ~/.ssh
   chmod 600 ~/.ssh/authorized_keys

   # 用户 Home 目录权限为755
   chmod 755 xxx/xxx
   ```

   > :page_with_curl: **Note**
   > 如果权限设置不对，在配对秘钥的时候会无法打开 authorized_keys 文件从而导致秘钥配对失败。而 ssh 此时没有放弃连接，依然会尝试询问用户密码。最终产生的结果就是用户配置了公钥却仍然需要输入密码的问题。导致费了很大功夫才找到问题 `-*-!!!`。
   >
   > :warning: 设置 ssh 路径下的权限，以及 Home 目录权限（重要！）---- 本人未设置
   >
   > [vscode 在 remote SSH 免密远程登录](https://blog.csdn.net/weixin_42907822/article/details/125237307)

4. **修改 SSH 服务器的配置文件**

   确保 SSH 配置文件 `/etc/ssh/sshd_config` 允许公钥认证。你需要检查以下设置：

   ```shell
   # /etc/ssh/sshd_config 文件中
   PubkeyAuthentication yes # 把#号去掉（默认在39行附近），这样公钥验证才生效。
   ```

   重启远程服务器的 ssh 服务

   ```shell
   service ssh start
   ```

5. **本地 SSH 连接配置**

   SSH 使用 `~/.ssh/config` 文件来配置 SSH 连接。在文件中新增一份如下配置：

   ```shell
   Host xxx-xxx
     HostName xxx.xxx.xxx.xxx
     Port 22
     User root
     IdentityFile ~/.ssh/id_rsa_xxx
   ```

   如果这个文件没有正确配置，或者你没有在该文件中指定正确的 SSH 密钥，可能会导致无法识别密钥，从而要求输入密码。

   :book: **补充**
   **ssh config 配置文件的基本格式**

   ```shell
   Host my-server-alias                # hostName的别名
     HostName xxx.xxx.xxx.xxx          # 远程服务器 IP 或域名
     Port xx                           # 默认是22，可以根据实际改
     User xxxxx                        # SSH 登录用户名
     IdentityFile ~/.ssh/xxxxxxxx      # 指定私钥路径

     # 跳过服务器指纹验证，建议仅用于脚本或临时场景
     StrictHostKeyChecking no
     UserKnownHostsFile /dev/null

     # 指定跳板机的用户名、主机地址、端口
     ProxyJump [user@]jump_host[:port]
     # 也可以把跳板机也定义成一个 Host 别名方便复用，然后
     ProxyJump my-server-alias
   ```

   > - 不要加 PreferredAuthentications publickey，否则连接远程服务器上 docker 时，会报错 **Connection refused**。<font color=red><b>被坑死了 -\_-!!!</b></font>

6. 测试免密登录

### ssh 远程连接 docker

> [设置 SSH 远程连接 docker 容器](https://www.cnblogs.com/luochunxi/p/16699704.html)

```shell
# 1.创建容器，默认是root用户，需自定义<>中内容
# `host` 模式 `-p` 选项不需要，因为 `host` 模式下容器直接使用宿主机的网络栈，端口是共享的。
docker run -d \
    -it \
    --privileged \
    -h <hostname> \
    --restart always \
    --network host \
    --name <dockername> \
    -v /data/<path>:/data/<path> \
    IMAGE \
    /bin/bash

# `bridge` 模式可以使用 `-p` 选项指定端口
docker run -d \
    -it \
    --privileged \
    -h <hostname> \
    --restart always \
    --network bridge \
    -p <port_h:port_c> \
    --name <dockername> \
    -v /data/<path>:/data/<path> \
    IMAGE \
    /bin/bash

# 2.进入容器
docker exec -it <docker_name> bash

# 3.设置密码，修改容器的root密码
passwd
密码设置为：123456

# 4.安装 ssh
apt-get update
apt-get install openssh-server -y

# 5.查看 ssh 是否启动
ps -e | grep ssh # 有sshd,说明ssh服务已经启动。如果没有启动，输入`service ssh start`启动服务

# 6.修改配置，
# 打开配置文件`vim /etc/ssh/sshd_config`
PermitRootLogin yes  # 原文件为`PermitRootLogin without-password`，需要改成左边，没有就新增
PubkeyAuthentication yes # 原文件是注释，放开此配置
PasswordAuthentication yes # 原文件是注释，放开此配置
Port 22  # 可能原文件为`#Port 22`，即默认放开 22 端口给 ssh 用。
Port xxx # 如果 docker run 用的是 host 模式，这里直接指定一个合法端口给 ssh 用就可以，如 10086，宿主机和 docker 都是用这个端口，注意不要冲突。如果 docker run 命令中为 bridge 模式（默认）且用 -p <host_port>:<container_port>的<container_port>为22，此处`Port 22`；若<container_port>为其他值如10086，则此处需要改成`Port 10086`。放开多个端口需同时添加多条`Port xxx`。

# 7.启动 ssh，重启用`service ssh restart`
service ssh start
# 开机自动启动ssh命令
sudo systemctl enable ssh

# 8.ssh远程登录上述创建的容器
# 注意这里要用 root 用户登录
ssh root@xx.xx.xx.xx -p <port>
```

> NOTE：
>
> 一定要检查 `~/.ssh/config` 文件，不要添加 PreferredAuthentications publickey，否则连接远程服务器上 docker 时，会报错 **Connection refused**。
>
> `<font color=red>`被坑死了 -\_\_-!!!`</font>`
>
> ```shell
> # 上面步骤修改配置文件`/etc/ssh/sshd_config`时，部分 wiki 说要放开下面配置，实测未放开也可以，未深究
> PasswordAuthentication yes
> ```

### ssh 启动报错

如果 ssh 启动报错：

```shell
Badly formatted port number
```

说明 `/etc/ssh/sshd_config` 中端口号有问题，改正默认值 22，然后重启 ssh 服务即可。如

```shell
# 打开文件 /etc/ssh/sshd_config，将 Port 改成22
Port 22

# 重启 ssh 服务
service ssh start
```

### ssh 服务器指纹

服务器指纹（**SSH Fingerprint**）是在 SSH 连接中用于标识远程主机身份的“数字指纹”，它的作用类似于人的身份证，用来确认“你正在连接的是你想连接的那台服务器”。

> 服务器指纹是<font color=red>服务器的 SSH 公钥</font>经过摘要算法（如 SHA256）计算后的简短字符串，用于防止中间人攻击。

**它是怎么来的？**

- 当一台服务器启动 SSH 服务时，它会生成一对密钥对（公钥和私钥）。

- 公钥存储在服务器的 `/etc/ssh/ssh_host_*.pub` 中。

- **指纹**就是这个公钥经过哈希算法（MD5、SHA1、SHA256）计算出的摘要，例如：

  ```ruby
  SHA256:X3vUHT4ZBj3lRDb1K+F2G8HVzknD4Q7KpR4gzxZPbSg
  ```

可以用如下命令查看服务器的 SSH 指纹：

```bash
ssh-keygen -lf /etc/ssh/ssh_host_rsa_key.pub
```

**作用：**

1. **身份验证（防中间人攻击）**
   当你第一次连接某台服务器，SSH 客户端会显示指纹，让你确认这是不是你要连的机器。

2. **防止被假冒服务器欺骗**
   如果你连接到了一个伪装成目标主机的机器，它的公钥指纹会不同，SSH 就会提示你：

   > WARNING: POSSIBLE DNS SPOOFING DETECTED!

3. **后续连接时自动校验**
   第一次连接确认后，指纹被保存在你本地的 `~/.ssh/known_hosts` 文件中。下次连接时自动校验是否一致，如果变了，SSH 会警告你可能遭遇了攻击。

举个中间人攻击的例子：

1. 你连接服务器 A，结果网络中有人劫持了你的连接。
2. 他伪装成 A 给你发送了自己的公钥。
3. 如果你没有验证指纹并照样输入密码，你的密码就被泄露了！

**总结：**

| 项目         | 说明                               |
| ------------ | ---------------------------------- |
| 本质         | 服务器 SSH 公钥的哈希摘要          |
| 作用         | 确认远程主机身份，防止中间人攻击   |
| 首次连接     | 用户确认指纹，保存到 known_hosts   |
| 指纹变更警告 | 可能是服务器换密钥或遭遇攻击       |
| 推荐做法     | 第一次连接时比对确认，之后自动校验 |

**跳过指纹验证：**

在 vscode 的 ssh config 配置文件中，可以通过下面配置跳过指纹验证

```bash
# 跳过服务器指纹验证，建议仅用于脚本或临时场景
StrictHostKeyChecking no
UserKnownHostsFile /dev/null
```

### ssh 命令行指定跳板机

1. **`-J`（ProxyJump，推荐）**

   如果你使用的是 OpenSSH 7.3 或更高版本，直接在命令中加入 `-J` 即可。

   如果你需要经过多个跳板机才能到达目的地，`-J` 同样支持逗号分隔的列表。

   ```bash
   ssh -J <jump_user>@<jump_host>:<jump_port> -p <target_port> <target_user>@<target_host>
   ssh -J user1@jump1,user2@jump2 user@target	# SSH 会先连接 jump1，再从 jump1 连接 jump2，最后到达目标。
   ```

   对应 scp：

   ```bash
   ######## local -> remote
   scp -J <jump_user>@<jump_host>:<jump_port> \
   -P <target_port> \
   <src_path> \
   <target_user>@<target_host>:<dst_path>

   ######## remote -> local
   scp -J <jump_user>@<jump_host>:<jump_port> \
   -P <target_port> \
   <target_user>@<target_host>:<src_path> \
   <dst_path>
   ```

   对应 rsync：

   ```bash
   ######## local -> remote
   rsync -avzP \
   -e "ssh -J <jump_user>@<jump_host>:<jump_port>" \
   <src_path> \
   <target_user>@<target_host>:<dst_path>

   ######## remote -> local
   rsync -avzP \
   -e "ssh -J <jumpuser>@<jumpip>:<jumpport>" \
   <target_user>@<target_host>:<src_path> \
   <dst_path>
   ```

   - 语义清晰
   - 推荐程度仅次于 ssh config
   - 无法在一条命令里用 sshpass 同时为 jumpuser 和 workuser 指定两个不同的密码。是 OpenSSH 的设计限制问题。
   - 经尝试，无法用 sshpass 指定 workuser 密码。因为 sshpass 无法区分是 jumpuser 在要密码还是 workuser 在要密码。

2. **`ProxyCommand + -W`（底层但通用）**

   如果系统版本非常老（比如某些远古时期的 CentOS 6），不支持 `-J` 参数，则需要使用 `-o` 来调用 `ProxyCommand`。

   ```bash
   # 不带 sshpass
   ssh -o ProxyCommand="ssh -p <jump_port> <jump_user>@<jump_host> -W %h:%p" -p <target_port> <target_user>@<target_host>

   # 带 sshpass
   sshpass -p <target_password> ssh -o ProxyCommand="sshpass -p <jump_password> ssh -p <jumpport> <jumpuser>@<jumpip> -W %h:%p" -p <target_port> <target_user>@<target_host>
   ```

   注：`-W %h:%p` 的作用是将标准输入输出转发到目标主机的特定端口。

   对应 scp：

   ```bash
   ######## local -> remote
   # 不带 sshpass
   scp -o ProxyCommand="ssh -p <jump_port> <jump_user>@<jump_host> -W %h:%p" \
   -P <target_port> \
   <src_path> \
   <target_user>@<target_host>:<dst_path>
   # 带 sshpass
   sshpass -p <target_password> \
   scp -o ProxyCommand="sshpass -p <jump_password> ssh -p <jump_port> <jump_user>@<jump_host> -W %h:%p" \
   -P <target_port> \
   <src_path> \
   <target_user>@<target_host>:<dst_path>

   ######## remote -> local
   # 不带 sshpass
   scp -o ProxyCommand="ssh -p <jump_port> <jump_user>@<jump_host> -W %h:%p" \
   scp -J <jump_user>@<jump_host>:<jump_port> \
   -P <target_port> \
   <target_user>@<target_host>:<src_path> \
   <dst_path>
   # 带 sshpass
   sshpass -p <target_password> \
   scp -o ProxyCommand="sshpass -p <jump_password> ssh -p <jump_port> <jump_user>@<jump_host> -W %h:%p" \
   scp -J <jump_user>@<jump_host>:<jump_port> \
   -P <target_port> \
   <target_user>@<target_host>:<src_path> \
   <dst_path>
   ```

   对应 rsync：

   ```bash
   ######## local -> remote
   # 不带 sshpass
   rsync -avzP \
   -e 'ssh -p <target_port> -o ProxyCommand="ssh -p <jump_port> <jump_user>@<jump_host> -W %h:%p"' \
   <src_path> \
   <target_user>@<target_host>:<dst_path>
   # 带 sshpass
   sshpass -p <target_password> \
   rsync -avzP \
   -e 'ssh -p <target_port> -o ProxyCommand="sshpass -p <jump_password> ssh -p <jump_port> <jump_user>@<jump_host> -W %h:%p"' \
   <src_path> \
   <target_user>@<target_host>:<dst_path>

   ######## remote -> local
   rsync -avzP \
   -e 'ssh -p <target_port> -o ProxyCommand="ssh -p <jump_port> <jump_user>@<jump_host> -W %h:%p"' \
   <target_user>@<target_host>:<src_path> \
   <dst_path>
   # 带 sshpass
   sshpass -p <target_password> \
   rsync -avzP \
   -e 'ssh -p <target_port> -o ProxyCommand="sshpass -p <jump_password> ssh -p <jump_port> <jump_user>@<jump_host> -W %h:%p"' \
   <target_user>@<target_host>:<src_path> \
   <dst_path>
   ```

   - 所有 OpenSSH 版本可用
   - `%h:%p` 在 **ProxyCommand 内合法**

   > rsync 命令中，目的主机的端口号用 `-e 'ssh -p <port>'` 指定。
   > scp 命令中，目的主机的端口号用 `-P <port>` 指定。

### sshpass 用法

`sshpass` 是一个用于**非交互式 SSH 密码验证**的命令行工具。它允许你在命令行或 Shell 脚本中直接提供密码，让原本需要人工手动输入密码的 `ssh` 或 `scp` 命令能够自动运行，非常适合用于编写自动化运维脚本和定时任务。

**一、sshpass 帮助信息：**

```bash
$ sshpass --help
sshpass: invalid option -- '-'
Usage: sshpass [-f|-d|-p|-e] [-hV] command parameters
   -f filename   Take password to use from file
   -d number     Use number as file descriptor for getting password
   -p password   Provide password as argument (security unwise)
   -e            Password is passed as env-var "SSHPASS"
   With no parameters - password will be taken from stdin

   -P prompt     Which string should sshpass search for to detect a password prompt
   -v            Be verbose about what you're doing
   -h            Show help (this screen)
   -V            Print version information
At most one of -f, -d, -p or -e should be used
```

**二、使用示例**

```bash
# 无跳板
sshpass -p <target_password> ssh -o StrictHostKeyChecking=no \
<target_user>@<target_host>

# 使用 ProxyCommand 指定跳板
sshpass -p <target_password> ssh -o StrictHostKeyChecking=no \
-o ProxyCommand="sshpass -p <jump_password> ssh -W %h:%p <jump_user>@<jump_host>" \
<target_user>@<target_host>
```

命令解析：

- 外层的 `sshpass -p <target_password>` 用于为最终的目标机提供密码。
- `-o ProxyCommand="..."` 告诉 SSH 通过一个代理命令来建立连接。
- 内层的 `sshpass -p <jump_password> ssh -W %h:%p <jump_user>@<jump_host>` 负责连接到跳板机。其中：
  - `-W %h:%p`：告诉 SSH 将连接转发到最终的目标主机和端口。
  - `%h` 和 `%p` 会被外层 SSH 命令自动替换为目标机的 IP 和端口。

**三、进阶安全用法：使用环境变量和文件描述符**

要**完全不暴露密码明文**，最彻底的方法是使用 **SSH 密钥认证**。
但如果因为某些限制（比如目标服务器不支持密钥，或必须用密码），使用 `sshpass` 时，**只能做到“不在命令行参数中暴露”，无法做到“密码不在任何地方以明文存在”** ---- 因为 `sshpass` 本质上需要把密码传递给 SSH 进程。
不过，我们可以通过合理的方式，**避免密码出现在进程列表（ps）、shell 历史记录或脚本源码中**。

**一、最推荐：改用 SSH 密钥认证（彻底免密）**

把公钥复制到**跳板机**和**目标机**是更安全、更便捷的方案：

1. **在当前机器上生成密钥对**（如果没有）：

   ```bash
   ssh-keygen -t ed25519 -C "your_email"
   ```

2. **将公钥（`id_ed25519.pub`）复制到 <跳板机> 和 <目标机>**：
   - 分别放在 `C:\Users\用户名\.ssh\authorized_keys` 文件中。
   - 确保文件权限正确（Windows 上通常自动处理）。

3. **连接时直接用 `-J` 跳板**：

   `-J` 选项是 `ProxyCommand` 的简化版

   ```bash
   ssh -J <jump_user>@<jump_host> <target_user>@<target_host>
   ```

**二、使用密码 + sshpass，尽量安全方案**

1. 使用 `-f` 从文件读取密码（避免命令行暴露）

   将密码写入一个文件，并设置严格的权限：

   ```bash
   echo "你的密码" > /path/to/password_file
   chmod 600 /path/to/password_file

   # 然后在命令中使用 `sshpass -f /path/to/password_file`：
   sshpass -f /path/to/password_file ssh -o StrictHostKeyChecking=no \
    -o ProxyCommand="sshpass -f /path/to/jump_password_file ssh -W %h:%p <jump_user>@<jump_host>" \
    <target_user>@<target_host>
   ```

   **优点**：密码不会出现在 `ps aux` 或 `history` 中。
   **缺点**：密码文件本身是明文的，需确保文件权限和存储安全（例如放到加密分区）。

2. 使用环境变量（`-e`）

   > 注意：`sshpass` 默认只读取环境变量 `SSHPASS`，如果要为跳板机和目标机提供不同密码，则无法支持。

   将密码存入环境变量 `SSHPASS`，然后使用 `sshpass -e`。环境变量默认不会显示在进程列表中，但可能通过 `/proc/PID/environ` 被读到（需要 root 权限），风险比命令行略小。

   ```bash
   export SSHPASS="<target_jump_password>"

   # 内层跳板用 SSHPASS，外层用另一个变量
   sshpass -e ssh -o StrictHostKeyChecking=no \
    -o ProxyCommand="sshpass -e ssh -W %h:%p <jump_user>@<jump_host>" \
    <target_user>@<target_host>
   ```

3. 使用文件描述符（`-d`）并配合进程替换（不显式暴露）

   如果你想避免创建永久文件，可以使用进程替换配合文件描述符，但需注意密码会出现在脚本源码中。

   ```bash
   sshpass -d 123 ssh -o StrictHostKeyChecking=no \
   -o ProxyCommand="sshpass -d 124 ssh -W %h:%p <jump_user>@<jump_host>" \
   <target_user>@<target_host> \
   123<<<'目标机密码' 124<<<'跳板机密码'
   ```

   但这种写法**可能会因文件描述符顺序混乱而失败**，且密码仍以明文形式在脚本中。因此不推荐。

### ssh config 指定跳板机

**ssh config 配置文件的基本格式**

```shell
Host my-server-alias                # hostName的别名
  HostName xxx.xxx.xxx.xxx          # 远程服务器 IP 或域名
  Port xx                           # 默认是22，可以根据实际改
  User xxxxx                        # SSH 登录用户名
  IdentityFile ~/.ssh/xxxxxxxx      # 指定私钥路径

  # 跳过服务器指纹验证，建议仅用于脚本或临时场景
  StrictHostKeyChecking no
  UserKnownHostsFile /dev/null

  # 指定跳板机的用户名、主机地址、端口
  ProxyJump [user@]jump_host[:port]
  # 也可以把跳板机也定义成一个 Host 别名方便复用，然后
  ProxyJump my-server-alias

  # 关键配置：执行命令并保持交互
  RequestTTY yes
  RemoteCommand bash --rcfile <(echo 'source ~/.bashrc; cd /data/') # 环境加载完毕后再执行命令
  # RemoteCommand cd /data/ && exec $SHELL -l # 连接后执行命令
```

### ssh 远端执行命令写法

**一、结论**

- ssh 后面的“远端命令”，本质上是**一整条命令字符串**
- 是否加引号取决于你要“在哪一端展开”。
  - 本地 shell 变量 → 双引号
  - 远端 shell 变量 → 单引号
- 复杂命令建议：**数组 / here-doc**

**二、ssh 执行命令的真实执行流程（非常重要）**

```bash
ssh user@host CMD
```

真实流程是：

1. **本地 shell 先解析 CMD**
   - 变量替换
   - 通配符展开
   - 引号处理
2. ssh 把“解析后的字符串”发给远端
3. **远端 shell 再解析一次**

> :point_right: 所以你其实面对的是 **两层 shell**

**三、加不加引号分析**

1. 不加引号（仅限极简单命令）

   ```bash
   ssh user@host ls

   # 等价于：
   ssh user@host "ls"
   ```

   因为没有空格、变量、通配符，**加不加都一样**。

2. 必须加引号（99% 场景）
   1. 错误写法

      ```bash
      ssh user@host cd /data && ls
      ```

      本地 shell 会解析成：

      ```bash
      ssh user@host cd /data
      ls
      ```

      `ls` 在本地执行了

   2. 正确写法（整体双引号）

      ```bash
      ssh user@host "cd /data && ls"
      ```

**五、单引号 vs 双引号（核心区别）**

1. 双引号：**本地展开变量**

   ```bash
   DIR=/data
   ssh user@host "cd $DIR && ls"
   ```

   远端收到的是：

   ```bash
   cd /data && ls
   ```

2. 单引号：**变量留给远端**

   ```bash
   ssh user@host 'cd $DIR && ls'
   ```

   远端实际执行的是：

   ```bash
   cd $DIR && ls
   ```

   `$DIR` 必须在远端定义

**六、工程中最稳妥的 3 种写法**

1. 最常见（本地变量 → 双引号）

   ```bash
   ssh "$dst" "cd /data && python3 run.py --model=$MODEL"
   ```

   - 适合：路径 / 参数在本地已确定

2. 远端变量 / 配置 → 单引号

   ```bash
   ssh "$dst" 'source ~/.bashrc && echo $PATH'
   ```

3. ssh + 复杂命令，用 数组或here-doc
   1. 数组（强烈推荐）：

      ```bash
      ssh_cmd=(
        ssh "$dst"
        'cd /data && python run.py'
      )

      "${ssh_cmd[@]}"
      ```

      **优点**
      - 不怕空格
      - 不怕嵌套
      - 日志可复现
      - 工程级安全

   2. here-doc

      ```bash
      ssh "$dst" bash <<'EOF'
      set -euo pipefail
      cd /data
      python run.py \
        --input=xxx \
        --output=xxx
      EOF
      ```

      **关键点**
      - `<<'EOF'`：**禁止本地展开**
      - 所有变量都在远端解析
      - 可读性最高

### ssh 远端执行命令

**一、最简单的单条命令**

如果你只是想去远程看一眼就回来（不留在那里），直接在 `ssh` 命令后面跟上字符串即可：

```bash
ssh user@hostname "cd /data && ls -lh"
```

- **行为：** 登录 -> 执行 `cd` -> 执行 `ls` -> **立即断开连接回到本地**。

**二、在远程执行本地脚本 (非常实用)**

假设你本地有一个脚本叫 `setup_env.sh`，你不想把它拷贝到远程，但想在远程运行它：

```bash
ssh user@hostname 'bash -s' < ./setup_env.sh
```

- 这会把本地脚本的内容通过标准输入（stdin）“喂”给远程的 bash。

**三、执行命令后保持登录 (交互模式)**

关键在于 `-t` 参数（强制分配伪终端）：

```bash
ssh -t user@hostname "cd /data && exec $SHELL -l"
```

- **`-t`**: 告诉 SSH 即使我要运行命令，也请给我准备好交互界面。
- **`exec $SHELL -l`**: 这一步是在命令序列的最后，把当前的进程替换成一个全新的交互式 Shell。

**四、单引号 vs 双引号**

这是最容易踩坑的地方。

```bash
# 双引号：变量在本地解析。
ssh user@hostname "echo $USER"  # 输出的是你【本地电脑】的用户名

# 单引号：变量在远程解析。
ssh user@hostname 'echo $USER'  # 输出的是【远程服务器】上的用户名
```

所以，如果你要在 `cd` 后面跟一个远程的变量路径，记得用单引号。

**总结表**

| 场景             | 命令写法                               |
| ---------------- | -------------------------------------- |
| 只运行，不驻留   | `ssh host "cmd"`                       |
| 运行后停留在那里 | `ssh -t host "cmd; exec $SHELL"`       |
| 远端运行本地脚本 | `ssh host "bash -s" < local_script.sh` |
| 复杂的自动化逻辑 | 使用 `EOF` 多行块                      |

### ssh 连接后切换目录

**二、SSH 命令行中**

SSH 执行命令后保持登录 (交互模式)，关键在于 `-t` 参数（强制分配伪终端）：

```bash
ssh -t user@hostname "cd /data && exec $SHELL -l"
```

- **`-t`**: 告诉 SSH 即使我要运行命令，也请给我准备好交互界面。
- **`exec $SHELL -l`**: 这一步是在命令序列的最后，把当前的进程替换成一个全新的交互式 Shell。

**二、SSH 配置中**

在标准的 `~/.ssh/config` 文件中，可以利用 `RequestTTY` 和 `RemoteCommand` 在连接后执行命令，这是 SSH 协议原生支持的方式。

在 `~/.ssh/config` 中添加：

```log
Host my-server
    HostName 1.2.3.4
    User root
    # 关键配置：执行命令并保持交互
    RequestTTY yes
    RemoteCommand cd /var/www/html && exec $SHELL -l
    # 若 ~/.bashrc 有修改环境的代码（conda, cd等），尝试修改 RemoteCommand 为以下逻辑，极简环境可能不支持：
    RemoteCommand exec $SHELL --rcfile <(echo 'source ~/.bashrc; cd /data')
```

**配置解析：**

- **`RemoteCommand`**: 连接成功后立即执行的命令。
- **`&& exec $SHELL -l`**: 这步非常关键！如果不加这一句，SSH 执行完 `cd` 就会直接退出。加上它，会让你在 `cd` 之后重新打开一个交互式的 Shell。
- **`RequestTTY yes`**: 强制开启 TTY，否则你进不去交互界面。

### ssh 远程配置文件

在终端里（如 WezTerm 等），如果你想摆脱每次手动输入 `ssh user@host` 的繁琐过程，有几种非常优雅的实现方式。

1. 最推荐：利用 SSH Config（系统级方案）

   这是最标准的方法，不仅 WezTerm 能用，你以后在终端直接输入短别名也能登录。
   1. 在你的本地电脑上编辑（或创建） `~/.ssh/config` 文件。

   2. 添加如下内容：

      ```config
      Host my-server
          HostName 1.2.3.4
          User root
          Port 22
      ```

   3. **效果：** 以后你在 WezTerm 里只需要输入 `ssh my-server` 即可。

2. WezTerm 终端可以 **自动探测 (Automatic Discovery)**

   WezTerm 默认会自动读取系统标准的 SSH 配置文件`~/.ssh/config`。你不需要在 `wezterm.lua` 中为每个服务器写一遍配置，只需要开启“包含”开关或者直接调用即可。

   直接在 WezTerm 中：
   1. 按下 **`CTRL + SHIFT + P`** 打开指令调色板。
   2. 输入 **`Connect`**。
   3. 你会看到一个选项叫做 **`Connect to SSH Host`**。
   4. 选中后，WezTerm 会自动列出你 `~/.ssh/config` 里的所有 `Host` 别名。

3. WezTerm SSH Domains（原生集成）

   这是 WezTerm 最强大的功能。它不是简单的代发命令，而是让远程服务器像本地窗口一样被管理。

   在 `wezterm.lua` 中配置：

   ```Lua
   local wezterm = require 'wezterm'
   local config = wezterm.config_builder()

   config.ssh_domains = {
     {
       -- 这里的 name 是你在 WezTerm 里看到的显示名称
       name = 'my-server',

       -- 1. 自定义端口：直接在地址后加 :端口号
       remote_address = '1.2.3.4:2222',

       -- 2. 用户名
       username = 'root',

       -- 3. 自定义 SSH Key 路径
       -- 注意：这里的路径必须是本地电脑（WezTerm 运行端）的绝对路径
       ssh_option = {
         identityfile = 'C:/Users/YourName/.ssh/id_ed25519', -- Windows 示例
         -- 如果是 Linux/Mac: identityfile = '/home/user/.ssh/id_ed25519',
       },

       -- 4. 进阶：如果你想让连接更稳定，可以设置多长时间检测一次心跳
       -- Multiplexing 也是 WezTerm 的强项
     },
   }

   return config
   ```

   **效果：**
   - 你可以使用 `wezterm connect my-linux` 命令。
   - 更重要的是，配合 `CTRL+SHIFT+P` 然后输入 `Connect`，你可以直接选择服务器。
   - **优势：** 这种方式对多窗口管理和重新连接的支持更好。

## 查看端口占用

Linux 端口占用的查询命令，需要**根据系统环境选择工具**：

- 现代发行版首选 `ss`
- 需要反向追溯或查看完整信息时用 `lsof`
- 快速定位或终止进程用 `fuser`，
- 老旧系统则用 `netstat` 兜底。

以下是各命令的总结与典型用法，可直接作为 Wiki 条目使用。

### ss

现代发行版的首选

`ss` 属于 iproute2 套件，直接读取内核 socket 表，速度比 `netstat` 快，输出也更干净，是当前主流 Linux 发行版的默认推荐工具。

**核心命令**

```bash
# 查看所有 TCP 监听端口及对应进程（最常用）
sudo ss -tlnp

# 查询特定端口（推荐用过滤表达式，比 grep 更精确）
sudo ss -tlnp 'sport = :8080'

# 同时查看 TCP 和 UDP
sudo ss -tulnp
```

**参数速查**

| 参数 | 含义                                            |
| :--- | :---------------------------------------------- |
| `-t` | 只看 TCP                                        |
| `-u` | 只看 UDP                                        |
| `-l` | 只看监听（Listen）状态的 socket                 |
| `-n` | 以数字显示端口，不做域名/服务名解析（避免变慢） |
| `-p` | 显示占用端口的进程名和 PID（通常需要 `sudo`）   |

输出中 `users:(("nginx",pid=1234,fd=6))` 即为答案，直接给出了进程名和 PID。

**典型用法要点**

- 用 `'sport = :8080'` 过滤，可以避免 `grep 8080` 误匹配到 PID 中恰好含 “8080” 的行。
- 非 root 用户执行时 `-p` 列可能为空，加 `sudo` 即可看到其他用户的进程信息。
- 如果要看当前**已建立**的连接而非监听端口，用 `ss -tnp`，状态列会显示 `ESTAB`。

### lsof

从端口反查进程，信息最全

`lsof`（list open files）的理念是“一切皆文件”，socket 也是一种文件，因此可以用 `-i` 从网络连接反查进程。它的优势在于输出直观，且能区分监听与已建立连接，适合需要看到**完整命令和用户**的场景。

**核心命令**

```bash
# 查看谁占用了 8080 端口（含监听和已建立连接）
sudo lsof -i :8080

# 只限定监听状态（避免大量 ESTABLISHED 连接刷屏）
sudo lsof -iTCP:8080 -sTCP:LISTEN

# 查看某进程打开了哪些网络资源
sudo lsof -p <PID>
```

**典型输出字段**

`COMMAND`（进程名）、`PID`、`USER`、`NAME`（本地/远程地址及状态）一目了然。

**典型用法要点**

- 需要确认某个端口到底是被**监听**还是被**连接**时，`lsof` 比 `ss` 更直观；`ss` 适合先“扫一遍监听表”，`lsof` 适合“追到具体是谁”。
- 精简容器镜像中通常不预装 `lsof`，需要额外安装（`apt install lsof` / `yum install lsof`）。
- 查**已删除但仍占空间**的文件（磁盘满但 `du` 对不上 `df`）时，`lsof +L1` 是经典手法。

### fuser

一条命令直达 PID，可顺手终止

`fuser` 的设计目标是“找出使用某个文件/socket 的进程”，在端口排查中最大的价值是**输出极简**，并且自带 `-k` 终止能力。

**核心命令**

```bash
# 查询占用 TCP 8080 端口的 PID
fuser -n tcp 8080

# 查询并直接强制终止（生产环境慎用）
fuser -k -n tcp 8080
```

输出形如 `8080/tcp: 1234`，直接就是 PID。

**使用注意**

`-k` 默认发送 `SIGKILL`，会直接杀死进程，**不建议在生产环境未经确认就使用**。更稳妥的做法是先 `fuser -n tcp 8080` 拿到 PID，人工确认后再 `kill`。

### netstat

老系统的兜底

`netstat` 属于 `net-tools` 包，在现代精简镜像中往往默认不安装。但在 CentOS 7 之前的老系统或某些特定环境中，它仍是唯一选择。

**核心命令**

```bash
sudo netstat -tunlp | grep 8080
```

参数含义与 `ss` 基本一一对应：`-t` TCP、`-u` UDP、`-l` 监听、`-n` 数字显示、`-p` 显示进程。输出最后一列即为 `PID/进程名`。

**一个需要特别注意的坑**：`netstat -tlnp` 默认只展示 IPv4，如果某个服务只 bind 了 IPv6（如部分 Node.js / Java 应用），你会误以为“没人占用”。此时需要加 `-6`，或直接改用 `ss`（`ss` 默认同时展示 v4 和 v6）。

### 兜底方案：无工具时直接读 /proc

在极简容器中，`ss`、`lsof`、`netstat` 可能一个都没有。此时可以通过 `/proc` 文件系统手工反查：

1. **确认端口是否在监听**：将端口号转为十六进制（如 8080 → `1F90`），查看 `/proc/net/tcp`：
   `grep -i ':1F90' /proc/net/tcp`
2. **记下输出中的 inode**，再到各进程的 fd 目录中反查：
   `find /proc/[0-9]*/fd -lname 'socket:[<inode>]' 2>/dev/null`

这个方法步骤较多，但**没有任何外部工具依赖**，是最可靠的兜底手段。

**两个高频陷阱**

1. **只监听 IPv6 导致“看似无人占用”**
   `netstat` 默认只显示 IPv4，而 `ss` 默认同时显示 v4/v6。如果服务只 bind 了 `::`（IPv6），用 `netstat -tlnp` 会得出错误结论。排查时优先用 `ss`，或用 `netstat -6 -tlnp`。

2. **容器内的进程在宿主机上 PID 不可见**
   在宿主机执行 `ss -tlnp` 时，容器内进程的 PID 属于另一个命名空间，`-p` 列可能为空或无法显示进程名。正确做法是**进入容器内部排查**，或使用 `nsenter -t <容器 init 的 PID> -n ss -tlnp` 进入容器的网络命名空间再查。

**附：确定 PID 后如何释放端口**

| 方式           | 命令                     | 说明                                 |
| :------------- | :----------------------- | :----------------------------------- |
| 优雅终止       | `kill <PID>`             | 发送 `SIGTERM`，给进程清理机会       |
| 强制终止       | `kill -9 <PID>`          | 发送 `SIGKILL`，仅在进程无响应时使用 |
| fuser 直接终止 | `fuser -k -n tcp <端口>` | 便捷但高风险，生产环境慎用           |

终止后建议用 `ss -tlnp 'sport = :<端口>'` 再次确认端口已释放。
