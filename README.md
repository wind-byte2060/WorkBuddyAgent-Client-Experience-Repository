# WorkBuddy Agent 客户端经验沉淀库 · 远程备份仓库

本仓库是 Obsidian 知识库「WorkBuddy Agent 客户端经验沉淀」的远程备份与版本历史，
由 WorkBuddy（AI 助手）通过 GitHub 连接器读写，GitHub 负责异地留存。

## 定位

本仓为 WorkBuddy Agent 的独立经验沉淀库。按 [[00-首页/维护纪律|维护纪律]] §9「一 agent 一仓一挂载」
纪律，本仓只装 WorkBuddy 客户端的经验沉淀，不与其他 agent 混仓。库内容直接放仓库根
（`.obsidian`/`.gitignore`/`.git` 同处根）。

六层知识体系，详见 [[00-首页/首页|首页]]：

| 层 | 内容 |
|---|---|
| 00-首页 | 分层原则、两条铁律、维护纪律、元纪律 |
| 01-用户画像 | 用户画像、协作偏好 |
| 02-通用方法论 | 可跨任务复用的推理/执行/核验/表达方法（领域无关） |
| 03-领域规则 | 某领域的专项控制框架 |
| 04-任务工作流 | 某类任务的标准步骤（研究/开发/逆向等） |
| 05-项目档案 | 活跃项目的事实、约束、状态 |
| 06-案例沉淀 | 完整案例；分 `Agent教训/`（kind:lesson）与 `用户事件/`（kind:incident） |
| 99-附件 / templates | 附件与写作模板 |

## 同步链路

```
GitHub Repository (公开)  ←push→  WorkBuddy（GitHub 连接器读写）
        ↑                                    ↑
        └──────── 手机 Obsidian Git 插件 pull/push ────────┘
```

- **WorkBuddy 侧**：库内容有变动时，经 GitHub 连接器写入并提交；需要留存版本就 commit。
- **手机 Obsidian 侧**：装 Obsidian Git 插件，**先 pull 再 push**，避免与 WorkBuddy 侧历史分叉。
- 两侧共用同一个 `.git` 历史，无冲突时直接快进合并。

## 公开与反爬协议

仓库公开后仍属**个人知识资产**，非面向机器的公开语料。三层声明（权利声明/礼仪规范层）：

| 文件 | 层 | 作用 |
|---|---|---|
| `robots.txt` | 爬虫信号层 | 告知合规爬虫不抓取 |
| `AGENTS.md` | agent 指令层 | 禁止训练用途、禁止批量爬取；协同维护时遵守维护纪律 |
| `LICENSE` | 法律约束层 | 自定义许可（非 SPDX）：严禁商用，禁止批量抓取与训练/RAG 衍生 |

生效顺序：文件内显式声明 > AGENTS.md > robots.txt。具体权利义务以 `LICENSE` 为准。

## 约定

- `.gitignore` 已排除 `.obsidian/workspace*.json`、缓存、回收站等高频变动文件；
  新增此类噪音文件请追加到 `.gitignore`，不要提交。
- token 仅通过一次性 URL（`https://x-access-token:…@github.com/…`）使用，不写入 `.git/config`。
- 提交者身份固定（仓库级配置）。
- 敏感凭据（密码、API key）禁止入库——库内容会随 git 历史长期留存。

## 维护记录

- 2026-12-04：仓库骨架初始化（公开，六层同构骨架 00–06 + 99-附件 + templates）。
  骨架结构参考 minisAgent 库（来源：仓名 + 日期文字索引，非双链）；条文本地实例化，非字节复制。
