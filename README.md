# OrbitCluster agent skill

面向 Codex / Claude Code 的 OrbitCluster 用户操作说明。版本源为 `VERSION`，入口为 `SKILL.md`。

当前版本为 **1.9.0**，对应 CLI **0.9.0**：1.9.0 让 agent 用 `orbit files` 经门户直接查看、上传家目录和 NAS 里的文件，不再为看日志、传脚本申请 CPU 资源或提交作业。1.8.0 要求 agent 操作集群前先运行 `orbit skill show` 读取门户发布的最新版，以它为准（CLI 0.8.0 的 `orbit --help` 开头也有同样提示）。1.7.2 要求公共数据集和预训练权重先在 NAS 上找，并说明节点本地目录只放读 NAS 确实拖慢训练的热数据，预训练权重和读得过来的大数据集不要拷到本地。1.7.1 去掉了「NAS 数据集只读」的通用假设，提醒共享目录只在自己的子目录里写，并说明 GPU 低利用率会被自动终止、不用的资源尽快释放。管理员可调的数值（利用率检查、到期自动保存、镜像和容器上限）不写进本仓库，由门户按线上设置生成在文末「本集群的目录、网络与使用规则」。1.7.0 起存储说明改为通用规则，集群专属的目录、读写权限、清理规则和节点网速由门户按站点配置生成并附在 `SKILL.md` 末尾（「本集群的目录、网络与使用规则」一节，只有从门户安装的副本才有）。1.6.0 补充了 `orbit jobs submit`、镜像公开和他人公开镜像，1.5.0 补充了 `orbit status`、`orbit queue`。

`orbit status`、`orbit queue` 使用现有 `/api/terminal/v1/nodes`、`/instances` 接口，申请列表仅限当前用户。当前接口未提供精确排队名次、等待原因或预计启动时间；skill 明确禁止从列表顺序或空卡数猜测这些信息。

## 用户安装与更新

CLI 0.4.2+ 从用户配置的门户获取 `/terminal/skill.json` 和 `/terminal/skill.md`，校验大小与 SHA256 后写入 agent 目录；用户不需要访问 GitHub。

```bash
orbit skill show                    # 打印门户发布的最新 skill（含本集群规则），只读
orbit skill status --json
orbit skill install --agent codex   # 或 claude / all；省略时选择已配置的 agent
orbit skill update
orbit update --check
```

登录和每日检查会提醒未安装的用户；每日检查自动更新未被本地修改的副本。CLI 只提示新版，用户执行 `orbit update` 才安装。含本地修改的 skill 需明确同意后使用 `--force`，并保留备份。旧 CLI 没有以上命令时，先重新执行门户安装器。

## 三仓库发布顺序

依赖关系为 `OrbitCluster/terminal` → `OrbitCluster-CLI`，再由 CLI 的 `skills/orbitcluster` → 本仓库。

1. 修改 `SKILL.md` 并递增 `VERSION`，测试、提交并推送本仓库。
2. 在 **OrbitCluster-CLI 仓库根目录**运行 `git submodule update --remote skills/orbitcluster`，提交并推送子模块指针。
3. 在 **OrbitCluster 主仓库根目录**运行 `git submodule update --remote terminal` 和 `git submodule update --init --recursive`，重新 `mvn -f oa/cluster-portal/pom.xml clean verify` 并打包部署门户，提交 `terminal` 指针。

Maven 从两级子模块打包 skill 文档与版本；门户据此生成 skill 清单。仅更新 skill 不要求重新编译 CLI。集群专属内容不写进本仓库，改门户站点配置（`EXTRA_MOUNTS`、`MOUNT_NOTE`、`NODE_LINK_MBPS`、`STORAGE_NOTE`）或网页「系统设置」即可，已安装的副本会在每日检查时更新。若 CLI 源码也变更，则必须递增 CLI 版本并重新生成、部署对应安装包。推送 GitHub 本身不会更新已部署门户或用户文件。

## 与主项目文档对齐

每次更新前只读检查 OrbitCluster 主仓库最新 `main` 的 `docs/user-guide.md`、`oa/03-使用手册.md`、`base-cluster/images/README.md` 和两个基础镜像 Dockerfile，再核对独立 CLI 的 `--help` 与实际 API 支持。重点核对认证方式、资源操作规则、镜像保存上限/自动保存，以及预装 Conda 的位置与环境保存方式。

基础镜像预装 `/opt/miniconda3`；环境用显式 prefix 建在容器内的 `/opt/miniconda3/envs`，不能建在 home、`/data` 或 NAS 等挂载存储里。需要长期保留时保存个人镜像。主项目接口尚未支持的能力要列明依赖，不得把文档描述当作已经可用的客户端能力。

本次工作范围为 CLI 与 skill；主仓库保持只读。主项目后端接口与部署引用的变更由其维护者处理。

本次核对的主项目参考提交为 `91a2974`。
