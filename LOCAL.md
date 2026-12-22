# 本仓维护说明

这是 Sub2API 的本地二次开发仓，和 Synora 没有仓库、运行时或部署依赖。

## 远程

| 远程 | 地址 | 用途 |
| --- | --- | --- |
| `origin` | `https://github.com/MaidDragonlol/sub2api.git` | 推送自己的稳定线与开发线 |
| `upstream` | `https://github.com/Wei-Shaw/sub2api.git` | 只拉取官方分支和标签，不向官方仓推送 |

## 分支

| 本地分支 | 远程分支 | 用途 |
| --- | --- | --- |
| `main` | `origin/stable` | 自己的稳定线。起点是官方 `v0.2.30`（提交 `bbdd6de93857a7c3c1a678488f9a963ba4406896`） |
| `dev` | `origin/dev-local` | 日常二次开发。从 `main` 拉出，改动先落在这里 |

GitHub Fork 会带上官方已有的 `main` 和 `dev`。官方 `main` 目前是 `v0.2.32`，官方也已有 `dev` 分支。普通推送无法把本地 `main`/`dev` 快进到这两个远程分支，因此自己的提交推到 `stable` 和 `dev-local`，不强制覆盖 Fork 上的官方分支。

不要在官方 `main` 上直接改代码，也不要把本地 `main` 重新跟踪官方 `main`。

## 本机运行

- Windows 运行目录：`%LOCALAPPDATA%\sub2api\dev`
- 可选固定摘要部署：[`deploy/pinned/`](deploy/pinned/README.md)
- 当前源码基线仍是 `v0.2.30`。本机 Windows 运行程序已换成官方 `v0.2.32`，数据目录未改。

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
git push origin main:stable dev:dev-local
```

升级后至少核对本机登录、Key，以及一条已验收线路。自己的补丁尽量小，并记下保留原因。
