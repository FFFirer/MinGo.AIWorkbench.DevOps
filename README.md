# MinGo.AIWorkbench.DevOps

本仓库负责 WebHost 镜像、WorkspaceHost 应用包发布，以及 WebHost 部署配置。

## 镜像构建与发布

手动运行 .github/workflows/docker-build.yml，输入主仓库 Git 标签。工作流按该标签的源码构建 WebHost 镜像，去掉 v 前缀作为镜像版本，并更新 latest：

| Dockerfile 目标 | 镜像 | 内容 |
| --- | --- | --- |
| web | ghcr.io/fffirer/aiworkbench | WebHost、中心 API 和静态前端 |

同一次工作流还会在本 DevOps 仓库的 GitHub Releases 中发布 WorkspaceHost，Release 标签与输入的主仓库标签一致。必须输入实际存在的完整标签（例如 `v0.0.38-dev`）。

## WorkspaceHost 应用发布

发布包为依赖框架的应用（`--self-contained false`），不携带 .NET 运行时，默认提供两个 x64 版本：

- `MinGo.AIWorkbench.WorkspaceHost-<版本>-linux-x64.tar.gz`
- `MinGo.AIWorkbench.WorkspaceHost-<版本>-win-x64.zip`
- `SHA256SUMS`：两个压缩包的 SHA-256 校验值。

目标机器需要安装 ASP.NET Core Runtime 10.0（包含 .NET Runtime）。解压后，Linux 运行 `./MinGo.AIWorkbench.WorkspaceHost`，Windows 运行 `MinGo.AIWorkbench.WorkspaceHost.exe`；也可运行 `dotnet MinGo.AIWorkbench.WorkspaceHost.dll`。身份、令牌、中心地址及持久化目录按主仓库部署文档配置。Git 和 Agent CLI 由各执行节点自行安装。

带预发布后缀的版本（例如 `v0.0.38-dev`）标记为 GitHub prerelease。重复运行相同标签会替换该 Release 的同名附件。Release 说明记录主仓库源码提交；GitHub Release 标签指向本 DevOps 仓库的工作流提交。

构建发布工作流只发布镜像和应用包，不执行部署。

## WebHost 部署

[deploy](deploy/README.md) 子模块用于 Portainer Git Stack / Docker Compose，仅部署 WebHost，消费 ghcr.io/fffirer/aiworkbench 镜像。

- Compose 入口为 deploy/docker-compose.yml。
- 发布后由部署环境选择 IMAGE_TAG 并更新 WebHost。
- 数据库和 Data Protection 密钥环使用既有 aiworkbench-data 卷。
- WorkspaceHost 应用包供各执行节点独立运行，不加入此 Stack，也不随 WebHost 部署启动。

WorkspaceHost 配置及独立部署示例随主仓库文档维护，位于 docs/workbench-deployment.md 和 docs/examples/workspacehost/。每个执行节点分别管理身份、令牌、工具和持久卷。
