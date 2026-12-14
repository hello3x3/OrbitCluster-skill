---
name: orbitcluster
description: 安装和使用 OrbitCluster 用户终端，查看集群 GPU 余量与自己的申请排队状态、申请资源、连接容器、查看日志、不起容器查看和传输家目录/NAS 文件、管理个人镜像。适用于用户要求通过 orbit CLI 或 agent 操作 OrbitCluster 的任务，不用于集群管理员配置。
---

# OrbitCluster 用户终端

OrbitCluster 用户命令是 `orbit`，供用户与 agent 调用；没有 TUI，也不提供管理员能力。

**操作集群前先读门户发布的最新版本说明。** 本文件可能是旧副本，文末「本集群的目录、网络与使用规则」也只在从门户安装的副本里才有、而且随管理员设置变化。每次开始操作集群前运行 `orbit skill show`（CLI 0.8.0+），完整阅读输出；它与本文件不一致时以它为准。`orbit skill show` 只读不写，不需要登录；门户暂时连不上时它会打印本机副本并注明可能不是最新版。

## 安装与认证

先检查 `orbit --version`，命令不在 PATH 时检查 `~/.local/bin/orbit`；原生 Windows 默认 `%LOCALAPPDATA%\OrbitCluster\bin\orbit.exe`。客户端独立运行，无需 Python、pip、Git 或 Go。

安装脚本和对应平台压缩包仅从用户提供的门户地址下载。macOS/Linux/WSL 用 `/terminal/install.sh`（Bash），原生 Windows 用 `/terminal/install.ps1`（PowerShell）。门户 `/guide/terminal` 提供命令生成器。不要猜地址/HTTPS 端口，不要从别处 clone 仓库或临时 pip 安装替代包。

macOS/Linux 示例，替换为用户提供的真实地址：

```bash
(
  installer="$(mktemp)" || exit 1
  trap 'rm -f "$installer"' EXIT
  curl --fail --show-error --progress-bar 'http://用户提供的地址/terminal/install.sh' -o "$installer" &&
  bash "$installer" --server 'http://用户提供的地址'
)
```

HTTP 默认支持，适用于用户的实验室内网；HTTP 会明文传输凭证。HTTPS 正常校验证书，内部 CA 使用 `--ca-bundle '/本机证书路径'`，不跳过验证。安装器显示进度并校验 SHA256；下载缺包或失败时报告问题，不回退到 Git/Python 安装。服务器需要部署现有终端 API 和客户端发布包，skill 不代替管理员改配置。

本说明对应 CLI 0.9.0；`orbit --version` 更低时先请用户 `orbit update`。`files`、`skill show`、`jobs submit`、`images publish`、`status`、`queue` 等命令在旧版里不存在；没有 `skill show` 时先读本机安装的这份说明。验证码登录需要 CLI 0.5.0+，具体先看 `orbit login --help`；旧门户不支持终端验证码接口时请维护者升级，不回退到密码登录。

登录由用户本人在真实终端执行 `orbit login --username 用户名`：请求发送飞书验证码，再隐藏输入四位验证码。受控分步流程先 `orbit login --username 用户名 --send-code`，收到验证码后用 `--code-stdin` 验证已有验证码；不要把验证码放进命令行或聊天。不要再要求密码；不读取、复制或输出 `auth.json`，不使用浏览器 Cookie。

通过 `orbit whoami --json` 检查身份；已有有效终端凭证继续使用，按服务器返回时间到期，默认七天且不自动续期。若 CLI 报 `otp_not_supported`，说明所连门户版本过旧，让管理员升级门户，不回退到密码、不修改用户密码。

## 容器环境与存储

- 每个资源是独立的 enroot/pyxis 容器；代码、训练、调试和软件环境都在容器内运行。平台不提供容器内 Docker/Podman 或 Docker socket；需要外部 Docker 镜像时，由管理员用 `enroot import` 转成 `.sqsh`。
- **所有平台镜像（公共镜像，以及由它们保存的个人镜像）都已装好 Miniconda，位置是 `/opt/miniconda3`。不要在 home 或挂载存储里重装 Conda。**
- **只有交互式 shell 能直接用 `conda`。** SSH 登录后的交互终端会自动初始化并激活 base；非交互 shell（`ssh 主机 '命令'`、`orbit jobs submit` 的指令、脚本、IDE 远程执行的命令）不读这些初始化文件，`conda` 和 base 的 `python` 不一定在 PATH，看起来像「没有 conda」。这时先初始化再激活，或直接用环境的绝对路径（如 `/opt/miniconda3/envs/myenv/bin/python train.py`）：

```bash
source /opt/miniconda3/etc/profile.d/conda.sh
conda activate base
conda create -p /opt/miniconda3/envs/myenv python=3.11
conda activate /opt/miniconda3/envs/myenv
```

- **Conda 环境建在容器 rootfs 的 `/opt/miniconda3/envs/<环境名>` 下。** 不要放在家目录、NAS、节点本地目录等挂载存储路径；挂载的数据不包含在保存的个人镜像里。基础镜像的包缓存位于 `/tmp/conda-pkgs`；保存前可用 `conda clean -afy` 清理缓存，减少镜像体积。
- 安装完依赖后，用 `orbit images save --instance ID --name NAME --json` 保存个人镜像，并等 `orbit instances wait ID --until saved --timeout 1800 --json` 成功。之后选择该个人镜像创建资源即可复用环境。镜像保存不包含运行中的进程、内存或挂载数据。
- 日常使用普通用户。需要 root（如 `apt-get install`、安装 CUDA toolkit）时，**在 SSH 登录后的交互终端里直接输入 `su`，不需要密码**，`exit` 回到普通用户。这个 `su` 是镜像提供的 shell 函数，只在交互式 shell 里有；非交互命令和脚本里用等价的 `unshare -Ur --map-root-user bash -c '命令'`。得到的 root 仅限容器内的用户命名空间，不是宿主机 root。不要索取 root 密码，也不要依赖传统 setuid `su` / `sudo`。
- 普通用户的 `apt-get update` 可能成功，因为展开的 rootfs 归用户所有；安装包所用的 `dpkg` 仍需上述 root shell。
- **具体目录以文末「本集群的目录、网络与使用规则」为准。** 那一节由门户按当前配置生成，列出容器里每个目录的读写权限、哪些节点有、用途和清理规则，各节点的网速，以及利用率检查、到期保存等管理员可调的规则；凡是那里给出的数值，直接引用，不要再去系统里查，也不要沿用本文或记忆中的旧数值；与本节通用说明冲突时以它为准。没有这一节（skill 不是从门户安装的）时，请用户执行 `orbit skill update`，或看门户快速入门「运行环境与存储」，也可以在容器里用 `mount`、`df -h` 核对；不要猜目录是否可写。
- 存放原则：代码、配置和重要结果放家目录 `/share/home/<用户名>`（长期保存、所有节点同一份、计入配额）；数据集从 NAS 数据集目录直接读取，不要整份复制到家目录，也不要塞进容器根目录；共享目录即使可写，也只在自己建的子目录里写，不要改动或删除别人的文件；大型中间结果放可读写的共享目录（如有），先确认清理约定。
- **公共数据集和预训练权重先在 NAS 上找。** 用到 ImageNet、COCO 之类的公开数据集，或 Hugging Face 等来源的预训练模型权重时，先在文末目录表里的 NAS 数据集和共享目录中查找（按名称 `ls`，或 `find 目录 -maxdepth 3 -iname '*关键字*'`；NAS 文件很多，不要不限深度地全盘搜索）。找到就直接从原位置读取，或用软链接、路径参数指向它，不要再下载一份。确认 NAS 上没有、需要下载时，先告诉用户，下载到可读写 NAS 目录里自己的子目录，方便以后复用。
- **节点本地目录（如有）是所有人共用的稀缺空间，只放读 NAS 确实拖慢训练的热数据。** 典型情况是每个 epoch 都要随机读大量小文件，GPU 因等数据而利用率明显偏低。预训练权重只在启动时读一次，直接从 NAS 加载；大数据集只要读取速度跟得上训练（顺序读、或数据加载不是瓶颈），也直接从 NAS 读，不要整份拷到本地。确需复制时只复制成为瓶颈的那部分，用 `--node` 固定同一节点复用，不用了及时删除。
- 容器里的 `/tmp` 在内存里（tmpfs），占用作业内存、停机即丢失，只放小的临时文件；基础镜像的 Conda 包缓存 `/tmp/conda-pkgs` 同样占内存，装完大量包后用 `conda clean -afy` 释放。
- 家目录和 NAS 都经网络读写，速度受节点网卡限制。需要大量读 NAS 的任务，先看文末网速表，优先用 `--node` 选高速节点；确认读数据成为瓶颈后，才考虑把热数据复制到节点本地目录。不要假定各节点读数据一样快。
- 某台 NAS 不可用时，申请仍会成功，但对应目录本次不挂载：创建结果的 `skipped_mounts` 和 `orbit instances logs ID` 的门户事件会列出这些目录，NAS 恢复后重新启动即可。
- 每人在每台节点上所有容器的根目录合计有空间上限，写满报 `Disk quota exceeded`；大文件放家目录、NAS 或节点本地目录。
- 个人镜像有单个大小上限和每人个数上限（数值见文末；满额后只能覆盖同名镜像，先删除不用的镜像）。到期时是否自动保存、是否提前提醒见文末「资源使用规则」。需要保留环境时提前手动保存，不要指望退出 CLI、停机或重启会保留未保存的环境修改。

## 查询与申请

优先使用 `--json`。成功写 stdout，错误写 stderr。先查询实际可用项，不猜套餐、镜像或账户：

```bash
orbit whoami --json
orbit status --json
orbit queue --json
orbit plans --json
orbit images list --json
orbit accounts --json
orbit nodes --json
orbit quota --json
orbit instances list --json
```

申请使用用户需求中的名称、套餐、镜像、账户和时长，具体参数以 `orbit --help` 为准；默认自动调度，只有用户要求时才用 `--node` 指定节点。任务名 3–20 个字符，同一用户下不区分大小写；排队、运行或正在保存的同名任务存在时不能再用这个名字，已停止的同名记录会在新申请成功时被替换（旧记录和它的操作日志一并删除）。创建、提交作业、重启和保存镜像会产生真实集群操作，应在用户请求授权的范围内执行。

镜像用 `orbit images list` 查到的名称或完整路径；其他用户公开的镜像写 `作者/镜像名` 或完整路径（旧版门户的列表里没有这类镜像，可用网页「镜像管理」上的完整路径，由服务器校验）。

不需要登录容器的批量任务用「提交作业」：

```bash
orbit jobs submit --name 任务名 --plan 套餐ID --image 镜像 --hours N --command-file run.sh --json
orbit instances wait ID --until terminal --timeout 秒数 --json
orbit instances logs ID --lines 300 --json
```

指令在所选镜像里用非交互 bash 执行（`conda` 不在 PATH，`su` 不可用：先 `source /opt/miniconda3/etc/profile.d/conda.sh && conda activate 环境`，或用环境的绝对路径），任意一条失败立即停止，执行完自动结束；也可用 `--command '指令'` 或 `--command-file -`（标准输入）。最多 8000 个字符，长脚本放家目录、指令里只写 `bash 路径`。作业没有 SSH、不占端口、不能保存镜像，结果写到家目录、NAS 或 `/data`；`instances show` 显示退出码。要重新运行就再次 `jobs submit`。

## 查看和传输文件（不用起容器）

看日志、看结果、传脚本、建目录这类只读写文件的事，**不要为此申请 CPU 资源或提交作业**：每次都要解包整个镜像、排队启动，又慢又占节点磁盘，还会拖慢别人的 GPU 作业启动。用 `orbit files`（CLI 0.9.0+）经门户直接读写家目录和 NAS：

```bash
orbit files roots --json                         # 能访问哪些目录、是否可写
orbit files ls ~/project --json
orbit files tail ~/project/train.log --lines 200
orbit files cat /mnt/nas/share/某目录/config.yaml
orbit files put run.sh ~/project/ --json          # 远程路径以 / 结尾时沿用本地文件名
orbit files get ~/project/results.csv ./ --json
orbit files mkdir /mnt/nas/scratch/用户名/exp1 --json
```

- 以用户自己的身份读写，权限和容器里相同；远程路径写绝对路径或 `~/`（家目录）。
- 只能访问家目录和 `files roots` 列出的 NAS 目录；计算节点本地盘（如 `/data`）只在节点上，看不到。
- 单个文件上传、下载上限 20 MiB，`cat` 最多显示开头 2 MiB；数据集、权重等大文件和批量复制仍在容器里用 `cp`/`rsync`。
- 上传默认不覆盖同名文件；`--force` 覆盖用户已有文件前先确认用户同意。`get` 默认也不覆盖本地文件。没有删除命令，删除在容器里做。
- 作业输出用 `orbit instances logs ID`；已经有运行中的容器时，在那个容器里查看即可，不要另起作业。门户较旧、没有这个接口时，才退回到已有容器里操作。

后续操作使用创建结果中的门户实例 **id**，不是 Slurm `job_id`：

```bash
orbit instances wait ID --until ssh-ready --timeout 300 --json
orbit instances connection ID --json
orbit instances logs ID --lines 300 --json
orbit images save --instance ID --name 保存名称 --json
orbit instances wait ID --until saved --timeout 1800 --json
```

把 `ID` 换成实际门户实例 id。SSH 连接使用已登记公钥对应的本机私钥，私钥不上传平台。

### 占用与排队判断

- `orbit status --json` 汇总全体节点和**当前用户**申请：`cluster` 为节点原始数据，`instances` 为自己的资源，`scope: current_user` 指申请列表。两次查询可能有时间差；旧 CLI 没有该命令时分别用 `nodes` 与 `instances list`，不要假定所有节点仅供当前用户使用。
- `orbit nodes --json` 查看 `partitions`、`state`、`avail`、`reason`、`gres_total/used/free`、CPU 和内存余量；`--details` 展开完整字段。卡数是 Slurm 分配量，不是 GPU 利用率。`null`/文本 `—` 是未知，不算作 0；查询失败不能解读为没有占用。
- `orbit queue --json` 只筛选当前用户的 `PENDING` 申请，返回 `instances` 数组；无排队时为空数组。`instances show ID` 查看单个申请当前状态；`instances wait ID --until ssh-ready` 等待分配并启动 SSH，超时不取消申请。
- **当前终端 API 不提供全体用户作业队列、精确名次、等待原因或预计启动时间。** 不按列表顺序推算“前面还有几人”，不把空卡数当作立即调度承诺。需要精确信息时说明该接口限制，由主项目维护者扩展接口；不读取网页 Cookie、索要管理员权限或临时绕过终端 API。
- 排队时结合 `nodes`、`quota`、`accounts` 和申请的套餐/指定节点检查。未分配 GPU 也可能位于离线/维护节点或停用分区，或不满足 CPU/内存及账户限制；`PENDING` 不能直接解释为“卡满了”。先查询状态，不重复创建同一申请。

## 写操作与恢复

- 停机、删除资源/镜像/公钥、强制覆盖镜像、公开镜像（`images publish`，所有用户都能读取镜像里的文件）等操作在用户已经授权后使用 `--yes`，不要把查询请求当作写操作授权。授权已经明确时无需重复询问。`images unpublish` 取消公开，不需要 `--yes`。
- `instances wait --until saved` 只在门户报告「已保存个人镜像」时成功；保存失败、因门户重启中断都返回退出码 1，此时如需保留环境请重新保存。
- **GPU 闲着会被自动终止，不用的资源尽快释放。** 门户定期检查运行中 GPU 资源（含 `jobs submit` 的作业）的平均利用率，连续两次低于阈值就自动终止，未保存的环境随之丢失；本集群是否开启、开始时间、间隔和阈值见文末「资源使用规则」。只开着 SSH 调试、装环境或等待时也会被计入，需要保留环境就先保存镜像。任务完成或用户不再需要时，提醒并在用户同意后用 `orbit instances stop ID --yes` 释放；不要为了躲避检查在 GPU 上跑空负载。
- 手动停机不会自动保存环境。用户需要保留修改时，先保存镜像并确认成功；保存不包含进程、内存和挂载数据。
- 重启使用原镜像并重新分配 SSH 端口，不恢复未保存的修改。退出 CLI 不会停止任务。
- 写请求超时后先查询任务、镜像、日志，判断是否已成功，不盲目重试创建、重启或镜像导出。
- 退出码 3 表示需登录，让用户在终端重新认证；2 是配置/参数问题，4 是网络问题，1 是业务拒绝或等待超时，0 成功。

个人镜像、显示名与 SSH 公钥的其他命令先读对应的 `--help`。资产页中的数据集和模型仓库目前是前端占位，不能声称已通过 CLI 查询或管理这些资产。

## 更新与卸载

- `orbit skill status --json` 检查安装状态与门户版本；`orbit skill install --agent codex|claude|all` 安装本 skill，`orbit skill update` 更新已安装的副本。
- 登录后和每日首次运行时检查；未安装会提示安装，未被本地修改的已安装 skill 会在每日检查时更新。`orbit config set auto_update false` 可关闭每日检查。含本地修改的副本只有用户同意后才用 `--force` 覆盖，并保留 `.bak` 备份。
- `orbit update --check` 只检查；用户要求更新 CLI 时执行 `orbit update`，同时更新已安装的 skill，保留配置和凭据，不延长认证期限。旧版没有这些命令时重新执行同一门户安装命令升级一次。
- 用户要求卸载时用 `orbit uninstall`，明确要求清除本机配置和登录时再加 `--purge`；已获授权的非交互执行加 `--yes --json`。`orbit logout` 撤销当前服务器令牌；卸载不停止集群任务、不删除服务器资产，默认保留本机配置和已安装的 skill。
