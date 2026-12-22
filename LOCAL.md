# 本仓维护说明

这是 Sub2API 的本地二次开发仓，和 Synora 没有仓库、运行时或部署依赖。

## 远程

| 远程 | 地址 | 用途 |
| --- | --- | --- |
| `origin` | 自己的 GitHub Fork | 推送自己的 `main` 和 `dev` |
| `upstream` | `https://github.com/Wei-Shaw/sub2api.git` | 只拉取官方分支和标签，不向官方仓推送 |

## 分支

| 分支 | 用途 |
| --- | --- |
| `main` | 自己的稳定线。起点是官方 `v0.2.30`（提交 `bbdd6de93857a7c3c1a678488f9a963ba4406896`） |
| `dev` | 日常二次开发。从 `main` 拉出，改动先落在这里 |

不要在官方 `main` 上直接改代码，也不要把本地 `main` 重新跟踪官方 `main`。

## 本机运行

- Windows 运行目录：`%LOCALAPPDATA%\sub2api\dev`
- 可选固定摘要部署：[`deploy/pinned/`](deploy/pinned/README.md)
- 当前源码基线是 `v0.2.30`。是否替换正在运行的程序，要单独决定，不因改仓自动升级。

## 拉取官方更新

先看目标发行说明和迁移影响，再选标签。不要默认合并官方 `main`，也不要在未确认时跳版本。

```text
git fetch upstream --tags
git switch dev
git merge v0.2.32
```

把 `v0.2.32` 换成当时选定的官方发行标签。解决冲突并完成本机验证后：

```text
git switch main
git merge dev
git push origin main dev
```

升级后至少核对本机登录、Key，以及一条已验收线路。自己的补丁尽量小，并记下保留原因。
