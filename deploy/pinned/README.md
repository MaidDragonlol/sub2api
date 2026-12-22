# Sub2API 固定摘要部署（deploy/pinned）

本目录是本仓库自己的可选全栈部署：官方 Sub2API、PostgreSQL 和 Redis。它不依赖其他项目的进程、数据库或编排。日常开发也可以继续用仓库自带的 [deploy/](../README.md) 或 Windows 原生程序。

官方 `deploy/docker-compose.yml` 仍使用浮动标签。本目录把镜像固定到摘要，并把 Compose 项目名定为 `sub2api-local`，避免和官方默认容器名冲突。

## 文件

| 文件 | 用途 | 是否入库 |
| --- | --- | --- |
| `compose.yaml` | 三个服务的独立定义，镜像按摘要固定 | 是 |
| `.env.example` | 变量名与非敏感占位值 | 是 |
| `upstream.txt` | 镜像来源、版本、摘要与选用理由 | 是 |
| `README.md` | 本说明 | 是 |
| `.gitignore` | 忽略本目录的真实配置、备份、日志与密钥 | 是 |
| `.env` | 真实配置，由 `.env.example` 复制后在受控环境填写 | 否 |
| `backups/` 等 | 数据库导出、卷归档、加密备份 | 否 |

## 固定参数

| 项 | 值 |
| --- | --- |
| Compose 项目名 | `sub2api-local` |
| Compose 文件 | `deploy/pinned/compose.yaml` |
| 环境文件 | `deploy/pinned/.env`（真实）或 `deploy/pinned/.env.example`（仅语法检查） |
| 容器名 | `sub2api-local`、`sub2api-local-postgres`、`sub2api-local-redis` |
| 卷名 | `sub2api-local-data`、`sub2api-local-postgres`、`sub2api-local-redis` |
| 网络名 | `sub2api-local-net` |
| 应用端口 | 宿主机 `127.0.0.1:18080` → 容器 `8080` |
| PostgreSQL / Redis 端口 | 不发布到宿主机，只在内部网络访问 |

所有命令都从本仓库根目录执行：

```bash
docker compose -p sub2api-local --env-file deploy/pinned/.env -f deploy/pinned/compose.yaml <子命令>
```

## 启动与停止

1. 确认 Docker Engine 与 Compose v2 可用，且不会覆盖同名容器、卷、网络或 `18080` 端口。
2. 复制 `.env.example` 为 `.env`，把所有 `CHANGE_ME` 换成随机值。
3. 校验：`docker compose -p sub2api-local --env-file deploy/pinned/.env -f deploy/pinned/compose.yaml config --quiet`

```bash
docker compose -p sub2api-local --env-file deploy/pinned/.env -f deploy/pinned/compose.yaml up -d
docker compose -p sub2api-local --env-file deploy/pinned/.env -f deploy/pinned/compose.yaml ps
curl -fsS http://127.0.0.1:18080/health
```

```bash
docker compose -p sub2api-local --env-file deploy/pinned/.env -f deploy/pinned/compose.yaml down
```

不要执行 `down -v`，也不要删除 `sub2api-local-*` 卷，除非已有备份并得到明确授权。

## 本机与云端数据

- Windows 原生运行目录使用 `%LOCALAPPDATA%\sub2api\dev`。
- 若仍使用此前准备的专用 PostgreSQL / Redis，由本项目自己保管连接信息和备份，不写入其他仓库。
- 真实密钥、`.env` 和数据库备份不进入 Git。

## 备份

```bash
docker compose -p sub2api-local --env-file deploy/pinned/.env -f deploy/pinned/compose.yaml \
  exec -T postgres pg_dump -U sub2api -d sub2api -Fc > <备份目录>/sub2api-db-<日期>.dump
```

升级前先备份，在隔离环境核对迁移后再切换现用实例。
