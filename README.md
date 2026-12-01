# Ratelog for TerraMaster TOS

Ratelog  是面向 TerraMaster TOS 的应用说明与部署文档。

## 应用简介

Ratelog 是自托管的视频游戏收藏与评分评论应用：用户搜索游戏、加入个人库并撰写评分评论，游戏资料来自 RAWG API。TOS 部署使用官方 PostgreSQL + migration + app 三服务栈。

- 上游项目：https://ratelog.org
- Docker 镜像：luism2302/ratelog:v0.1.0
- 项目仓库：https://github.com/waskevin/tnas-app-ratelog

## 双架构支持

本项目按双架构准备，目标平台为：

- linux/amd64（x86_64）
- linux/arm64（aarch64）

镜像版本固定为 v0.1.0，不使用 latest。发布前应分别在 amd64 与 arm64 节点完成镜像拉取和启动检查。

## Docker 运行示例

```bash
docker compose up -d
```

先复制 `.env.example` 并填写 RAWG API key、数据库密码及两个不同的应用角色密码；HTTP 应用入口为 `http://<NAS-IP>:10087`。PostgreSQL 数据持久化在 `ratelog_postgres:/var/lib/postgresql`。

## 配置与数据

- `db/init/01-roles.sh` 创建最小权限的 owner/app 数据库角色；migration 服务完成后 app 才启动。
- 不在仓库、镜像或 compose 文件中写入密码、令牌和私钥。
- 数据卷使用持久化目录，卸载时按用户选择保留或删除。

## 合规与维护

- 来源：上游项目和 Docker Hub 镜像。
- 版本：固定版本标签，变更时更新说明。
- 权限：默认不使用 privileged 和 host network。
- 许可证：以 Ratelog 上游项目许可证为准。

## 相关链接

- 上游：https://ratelog.org
- 镜像：https://hub.docker.com/r/luism2302/ratelog

## 仓库文件

- README.md：项目说明与双架构部署说明。
- app-metadata.json：镜像、版本和架构元数据。
- docker-compose.yml：基础容器启动示例。

## 仓库文件说明

`README.md` 为用户说明，`docker-compose.yml` 为部署配置，`app-metadata.json` 为应用元数据；其余文件按应用实际目录提供。
