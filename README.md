# MinGo.AIWorkbench.DevOps

本仓库负责应用镜像构建发布，以及 WebHost 部署配置。

## 镜像构建与发布

手动运行 .github/workflows/docker-build.yml，输入主仓库 Git 标签。工作流按同一标签的源码分别构建两个目标，去掉 v 前缀作为镜像版本，并更新各自的 latest：

| Dockerfile 目标 | 镜像 | 内容 |
| --- | --- | --- |
| web | ghcr.io/fffirer/aiworkbench | WebHost、中心 API 和静态前端 |
| workspace | ghcr.io/fffirer/aiworkbench-workspacehost | 独立 WorkspaceHost |

构建发布工作流只生成并推送镜像，不执行部署。

## WebHost 部署

[deploy](deploy/README.md) 子模块用于 Portainer Git Stack / Docker Compose，仅部署 WebHost，消费 ghcr.io/fffirer/aiworkbench 镜像。

- Compose 入口为 deploy/docker-compose.yml。
- 发布后由部署环境选择 IMAGE_TAG 并更新 WebHost。
- 数据库和 Data Protection 密钥环使用既有 aiworkbench-data 卷。
- WorkspaceHost 镜像供各执行节点单独部署，不加入此 Stack，也不随 WebHost 部署启动。

WorkspaceHost 配置及独立部署示例随主仓库文档维护，位于 docs/workbench-deployment.md 和 docs/examples/workspacehost/。每个执行节点分别管理身份、令牌、工具和持久卷。
