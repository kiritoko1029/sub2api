# Fork 部署与升级指南

本文面向 `kiritoko1029/sub2api` fork（上游为 [Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api)），只说明 fork 与上游部署方式的差异：镜像地址、脚本安装命令、内置更新和回滚。Docker Compose 的其它配置、Apple container 与环境变量说明仍见 [DOCKER.md](./DOCKER.md)、[APPLE_CONTAINER.md](./APPLE_CONTAINER.md) 和 [README.md](./README.md)。

## 镜像

fork 的容器镜像位于 GitHub Container Registry：

```text
ghcr.io/kiritoko1029/sub2api
```

以 `0.2.33` 为例，一次完整 Release 的镜像标签如下（镜像版本号不带 `v`）：

| 标签 | 说明 |
| --- | --- |
| `latest` | 最新 Release |
| `0.2.33` | 指定版本，多架构镜像索引（amd64 + arm64） |
| `0.2.33-amd64` / `0.2.33-arm64` | 指定架构的镜像 |
| `0.2` / `0` | 次版本 / 主版本滚动别名 |

并非每次 Release 都会生成全部标签（例如 simple release 只构建 amd64）。实际可用的标签以 fork 的 [GitHub Releases](https://github.com/kiritoko1029/sub2api/releases) 和 GHCR 页面为准；如果 fork 尚未发布对应的 Release，相应标签也不存在。

生产部署建议固定具体版本，例如 `ghcr.io/kiritoko1029/sub2api:0.2.33`，不要长期依赖会移动的 `latest`。若拉取时提示未授权，请先确认该 GHCR 包的可见性，或执行 `docker login ghcr.io` 登录有 `read:packages` 权限的 GitHub 账号（PAT）。

## 从原版 Docker Compose 切换到 fork

已经用原版 `deploy/docker-compose.yml`、`docker-compose.local.yml` 或 `docker-compose.standalone.yml` 部署的，只需修改 `sub2api` 服务的 `image` 一行，其它服务、环境变量和数据卷都不要动。

```yaml
services:
  sub2api:
    image: ghcr.io/kiritoko1029/sub2api:latest
```

然后重新拉取镜像并重建容器：

```bash
docker compose pull sub2api
docker compose up -d
```

如果使用了非默认的 compose 文件，请加 `-f`（以 `docker-compose.local.yml` 为例）：

```bash
docker compose -f docker-compose.local.yml pull sub2api
docker compose -f docker-compose.local.yml up -d
```

注意事项：

- 不要修改 `postgres`、`redis` 的镜像，也不要改 `.env`、挂载目录或数据卷。
- **不要执行 `docker compose down -v`**：`-v` 会删除命名卷并丢失数据。切换过程不需要 `down`，直接 `pull` + `up -d` 即可。
- 数据在 `sub2api_data` 命名卷或 `./data`、`postgres_data`、`redis_data` 等目录中，不要删除它们。升级前照常备份数据。
- `docker compose up -d` 会按新镜像重建 `sub2api` 容器，数据卷会原样挂载回新容器。

切换后确认版本：

```bash
docker compose ps
docker compose logs --tail=200 sub2api
docker compose exec sub2api /app/sub2api --version
```

`--version` 会打印 `Sub2API <版本> (commit: <提交>, built: <构建时间>)`。也可以登录管理后台，在版本徽章中查看当前版本。

由 Release 工作流构建的镜像还带有版本 label，可用下面的命令确认（把 tag 换成实际使用的标签）：

```bash
docker image inspect ghcr.io/kiritoko1029/sub2api:latest --format '{{ index .Config.Labels "org.opencontainers.image.version" }}'
```

本地自行构建的镜像可能没有该 label，此时以 `--version` 或后台显示为准。

## 内置「检测更新」

从 v0.2.31 起，fork 的内置「检测更新」读取的是 fork 仓库（`kiritoko1029/sub2api`）的 GitHub Releases，而不是上游 Releases。

操作入口：管理后台的版本徽章 → 点击「刷新」检测更新。检测到新版本后会显示「有新版本可用！」，可按界面提示点击「立即更新」。

更新过程：下载当前架构对应的 Release 归档与 `checksums.txt`，校验并预检新二进制通过后**就地替换容器内的 `/app/sub2api`**（旧文件备份为 `/app/sub2api.backup`），随后界面提示「请重启服务以应用更新」。

从 v0.2.33 起（引入上游 v0.2.31 的新进程模式），Unix 平台默认以 **Supervisor + Worker** 模式运行：点击「立即重启」时，Supervisor 会启动新 Worker，待其就绪并接管监听后，旧 Worker 再排空在途请求后退出（最长等待 `server.graceful_reload_timeout_seconds`，默认 600 秒），一般无需重启容器；页面会轮询新 Worker 的 boot id 并在切换完成后自动刷新。如果是从更早版本升级后的**首次**重启，或设置了 `SUB2API_NO_SUPERVISOR=1` 回退单进程，则仍沿用旧逻辑：服务进程退出后由 compose 的 `restart: unless-stopped` 拉起（也可手动执行 `docker compose restart sub2api`）。

需要了解的限制：

- **只改容器层**：内置更新写入的是容器可写层，不会修改镜像，也不会写入 `/app/data` 数据卷。之后如果重新创建容器（例如修改 compose 后 `docker compose up -d`、`docker compose down` 后再启动，或 `docker compose pull` 后重建），都会回到**镜像内的版本**；拉取新镜像后也以镜像为准。
- 如果希望升级结果长期生效，请在更新后把 compose 里的 `image` 改为对应版本的固定 tag，再 `docker compose pull sub2api && docker compose up -d`。
- 检测更新只能发现 fork 已发布的 GitHub Release；如果 fork 还没有发布 Release，就不会提示可更新。发布的状态以 fork 的 Releases 页面为准。
- 在线更新需要能访问 GitHub Releases 与 GitHub API；失败时界面会显示错误信息。

## 回滚

在线回滚：管理后台版本徽章 →「版本回退」→ 在「选择要回退到的版本（近 3 个版本）」中选择目标版本 → 确认。回退会下载并替换 `/app/sub2api`，完成后同样需要点击「立即重启」。可回退的版本来自 fork 的 Releases；没有可选版本时界面会提示「暂无可回退的版本」。

也可以在 Docker 中手动回滚：把 compose 文件里 `sub2api` 的镜像改为之前可用的版本 tag，再重建容器。

```bash
# 例如：docker-compose.yml 中改为
# image: ghcr.io/kiritoko1029/sub2api:0.2.33
docker compose pull sub2api
docker compose up -d
```

在线回滚同样只写入容器可写层；要长期固定某个版本，请以 compose 中固定的镜像 tag 为准。脚本安装的部署还可以使用 `install.sh rollback <version>`（实际可回退的版本以 fork Releases 为准）。

## 脚本安装与一键部署

fork 的安装脚本与一键 Docker 脚本请使用 `kiritoko1029` 的 raw URL；脚本内的仓库地址已经指向 fork，会从 fork 的 Releases 下载二进制和部署文件。请不要复用以前下载的上游脚本（它仍会请求上游仓库）。

```bash
# 二进制安装（systemd）
curl -sSL https://raw.githubusercontent.com/kiritoko1029/sub2api/main/deploy/install.sh | sudo bash

# 或先下载再执行，便于后续升级/回滚
curl -fsSL https://raw.githubusercontent.com/kiritoko1029/sub2api/main/deploy/install.sh -o install.sh
sudo bash install.sh
sudo bash install.sh upgrade
sudo bash install.sh list-versions
sudo bash install.sh rollback v0.2.30
```

```bash
# Docker 一键部署
curl -sSL https://raw.githubusercontent.com/kiritoko1029/sub2api/main/deploy/docker-deploy.sh | bash
```

使用仓库里的配置手动部署时，请 clone fork：`git clone https://github.com/kiritoko1029/sub2api.git`。Apple container 的默认镜像也已指向 `ghcr.io/kiritoko1029/sub2api:latest`（可在 `.env` 中通过 `APPLE_CONTAINER_SUB2API_IMAGE` 覆盖），详见 [APPLE_CONTAINER.md](./APPLE_CONTAINER.md)。

## 当前发布状态

最新 Release [v0.2.33](https://github.com/kiritoko1029/sub2api/releases/tag/v0.2.33) 已发布（合并上游 v0.2.31 / v0.2.32，并保留 fork 的 DeepSeek 全家桶 API）：GitHub Release 包含 linux/darwin 的 amd64、arm64 归档、windows_amd64 归档和 `checksums.txt`；GHCR 包 `ghcr.io/kiritoko1029/sub2api` 可见性为 public，`0.2.33`（多架构索引，amd64 + arm64）及 `latest`、`0.2`、`0` 标签均可匿名拉取，`latest` 当前指向 `0.2.33`。上一个 fork Release 为 [v0.2.31](https://github.com/kiritoko1029/sub2api/releases/tag/v0.2.31)。内置的检测更新和回滚也已指向 fork 的 Releases。

首次部署前可先在 [Releases](https://github.com/kiritoko1029/sub2api/releases) 页面确认目标版本，并用 `docker pull ghcr.io/kiritoko1029/sub2api:0.2.33` 验证镜像可拉取；后续版本的发布状态同样以 Releases 和 GitHub Packages 页面为准。
