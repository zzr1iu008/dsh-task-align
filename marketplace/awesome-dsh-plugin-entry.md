# 提交给 awesome-dsh-plugin 的条目（草稿 / 待 PR）

目标仓库：**`awesome-dsh-plugin/awesome-dsh-plugin`**
文件路径：`data/plugins/zzr1iu008__dsh-task-align.yml`

> 文件名必须由 `url` 推出：`owner__repo.yml`。CI 会校验，不一致直接红叉。
> **不要**在仓库里编辑 README（由 `data/plugins/*.yml` 自动生成）。
> 建议直接复制下面 `---` 之间的内容，不要带本文件的说明文字。

---

url: https://github.com/zzr1iu008/dsh-task-align
name: zzr1iu008/dsh-task-align
category: ui
description:
  en: Pauses a multi-step task before it starts by restating the goal and a 3-5 step plan in a card above the composer, keeps every other tool blocked until you confirm, and then tracks the current step and a ticked-off checklist.
  zh: 复杂任务开工前先停一下：模型把目标与 3–5 步计划复述在输入框上方的卡片里，确认之前其余工具全部被拦下；确认后同一张卡片显示当前第几步与逐条清单进度。
icon: https://raw.githubusercontent.com/zzr1iu008/dsh-task-align/main/assets/icon-180.png

---

## 提交前自查（对照 contributing.md 的自动检查）

| 检查项 | 状态 |
|---|---|
| 文件名 `zzr1iu008__dsh-task-align.yml` 由 url 推出 | ✅ |
| `url` 是 `https://github.com/owner/repo` 形状 | ✅ 已验证 HTTP 200 |
| `name` 形如 `owner/repo` | ✅ |
| `category` 在枚举内（agi/ui/usage/theme/model/identity/session/memory/tools/wsl/browser/vision/voice/docs/skill/workflow/git/notify/dev/security/remote/market/fun） | ✅ `ui` |
| `description.en` 单行、非空、以句号结尾 | ✅ |
| `description.zh` 单行、以句号结尾 | ✅ |
| `icon` 是 GitHub 图床上的位图 | ✅ 已验证 HTTP 200 / image/png / 180×180 |
| 无注释行 | ✅ |
| 插件能满足"`dsh plugin add` 可安装" | ✅ 已实测 `github:` 安装并逐字节比对 |

## 分类备选

若维护者认为 `ui` 不合适，可换 `workflow`（流程控制）或 `tools`。本插件核心是"开工前闸门 + 卡片"，视觉产物是卡片，故取 `ui`。

## PR 描述建议（附在 PR 正文里）

> Adds 任务对齐 / task-align: it pauses a multi-step task before any tool runs and shows the restated goal plus a 3-5 step plan in a card above the composer; confirming opens the gate, and the same card tracks per-step progress.
>
> Notes:
> - In code-execution (PTC) sessions `run_code` itself stays allowed so the model can reach the confirm tool, but the tools dispatched inside it are blocked by the same gate (the program fails with a ToolCallError); documented in the README.
> - Chat/IM bridges (e.g. WeChat) have no card, so the gate records the plan and does not pause there — also documented.
> - Already checked that it installs with `dsh plugin add github:zzr1iu008/dsh-task-align`, and that the CLI runs on DSH 0.2.2-rc.5.
