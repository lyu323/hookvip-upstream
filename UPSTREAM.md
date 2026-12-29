# 上游与同名项目辨析

GitHub 上有多个名字含 hookVIP 的项目，容易混淆：

| 仓库 | 说明 | 维护状态 |
|---|---|---|
| `Xposed-Modules-Repo/top.hookvip.pro` | **NewHookVip**，本索引指向的现役主项目，2024-10-30 在前 HookVip 基础上重构 | 活跃 |
| `Xposed-Modules-Repo/Hook.JiuWu.Xp` | 老版 HookVip，v3.5.6 后停止维护 | 已迁移到 NewHookVip |
| `Xposed-Modules-Repo/com.bug.hookvip` | Fuck for VIP，另一个独立 Xposed 模块 | 独立项目 |
| `hongmengshikong/HookVip` | 同名的 LSPosed 学习项目，AGPL-3.0 明确开源 | 独立项目 |

LSPosed 模块仓库里 `Hook.JiuWu.Xp` 的页面已挂出「仓库迁移通知」，指向
`Xposed-Modules-Repo/top.hookvip.pro`，所以**要 hookVIP 模块应认准后者**。

## 上游入口

- 仓库：https://github.com/Xposed-Modules-Repo/top.hookvip.pro
- Releases：https://github.com/Xposed-Modules-Repo/top.hookvip.pro/releases
- 最新 Release：https://github.com/Xposed-Modules-Repo/top.hookvip.pro/releases/latest
- Issues（唯一反馈渠道）：https://github.com/Xposed-Modules-Repo/top.hookvip.pro/issues

## 版本沿革（官方 Releases，节选）

- v4.1.7 / `26101521-4.1.7`（2026-10-15）：新增悬浮歌词、微界多开、我要头像、inBox 笔记、
  嗷呜猫狗食谱等适配；修复番茄畅听、倒数日、蛋仔派对、123云盘、Xmind 等失效
- v4.1.6 / `26042500-4.1.6`（2026-04-25）

上游 Release 说明的更多条目以其官方页面为准，本文件不复制完整更新日志。

## 关于「放弃的项目」

`lyu323/aurora-home`（极光桌面）自本仓库建立起停止迭代，保留归档、未删除。
它是纯 Java framework View 桌面，与本索引仓库无任何代码或构建链关联。
