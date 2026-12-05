---
type: project
updated: 2026-12-04
sources: 本仓初始化同步规范；骨架结构参考 minisAgent 库同主题档案（仓名 + 日期文字索引）
status: active
tags: [project, backup, sync]
---

# WorkBuddyAgent 经验沉淀库备份与同步

本仓为 WorkBuddy Agent 独立经验沉淀库（一 agent 一仓一挂载，见 [[00-首页/维护纪律|维护纪律]] §9）。

## 同步链路

```
GitHub Repository (公开)  ←push→  WorkBuddy（GitHub 连接器读写）
        ↑                                    ↑
        └──────── 手机 Obsidian Git 插件 pull/push ────────┘
```

- WorkBuddy 侧：经 GitHub 连接器写入并提交；手机 Obsidian 侧先 pull 再 push。
- 两侧共用同一 `.git` 历史，无冲突时快进合并；强推前 fetch 比对远端 head。

## 凭据约定

- token 仅通过一次性 URL 使用，不写入 `.git/config`。
- 敏感凭据（密码/API key/token）禁止入库；脱敏纪律见 [[00-首页/维护纪律|维护纪律]] §11。
- 提交者身份在仓库级配置，随库固定。

## 跨仓关系

其他 agent 仓（如 minisAgent、todayAgent）各自独立，本仓不与它们写跨仓双链；
确需引用时以仓名 + 日期做文字索引。

## 维护记录

- 2026-12-04：本仓骨架初始化，同步链路与凭据约定定版。
