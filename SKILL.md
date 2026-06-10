# Agent Project Workflow Skill

## 核心原则

**状态在文件里，对话只负责当次任务。**

拖着一个长对话的代价：
- 越靠后的消息权重越低，早期规则容易被忽略
- 自动压缩会丢失细节
- 上下文满了就得重新解释背景

解决方案：频繁开新对话，每次只加载最小的状态文件。

---

## 项目文件结构

在项目根目录维护三个文件：

```
my-project/
├── CLAUDE.md       ← 永久规则，agent 自动加载，不需要手动发
├── STATUS.md       ← 当前进度，每次对话结束前更新
└── DECISIONS.md    ← 重要决策记录
```

---

## CLAUDE.md — 写什么

只写**不会变的东西**：技术栈、代码规范、不能做的事。

```markdown
# 项目规则

## 技术栈
- 前端：React + TypeScript
- 后端：FastAPI
- 数据库：PostgreSQL

## 规范
- 函数式风格，不用 class component
- 每个 API endpoint 必须有集成测试
- 不引入新依赖，除非我明确同意

## 禁止
- 不修改 migration 文件，只新增
- 不动 .env 文件
```

Claude Code 会自动读取项目根目录的 CLAUDE.md，无需在对话里手动发送。

---

## STATUS.md — 写什么

记录**当前快照**，每次对话结束前让 agent 更新。

```markdown
# 项目状态

更新时间：YYYY-MM-DD

## 刚完成
- （上一次对话做完的事）

## 进行中
- （还没做完的，以及卡在哪里）

## 下一步
- （明确的下一个任务）

## 已知风险
- （部署前要注意的、还没处理的隐患）
```

---

## DECISIONS.md — 写什么

记录**做过的选择和原因**，防止下次重新讨论同一个问题。

```markdown
# 决策记录

## YYYY-MM-DD：选 X 不选 Y
原因：……
```

---

## 每次对话的流程

**开始时（一句话）：**
```
读 STATUS.md，继续做文件上传功能
```

**结束时（一句话）：**
```
更新 STATUS.md
```

加载成本约 200-400 token，远低于携带完整对话历史。

---

## 回滚机制

**核心规则写进 CLAUDE.md，agent 每次自动执行，不依赖你记得提醒。**

在项目 CLAUDE.md 里加：

```markdown
## Checkpoint 规则
每次开始新任务前，先执行：
git add -A && git commit -m "checkpoint: 任务开始前"
如果工作目录没有改动（git status 显示 clean），跳过。
```

出问题时回滚：

```bash
git log --oneline        # 找到目标 commit 的 hash
git checkout <hash> -- . # 把所有文件恢复到那个状态（不动分支）
git checkout <hash>      # 或者整个切回去（会进 detached HEAD）
```

**非 git 项目（如 Obsidian vault）的替代方案：**

- **File Recovery 插件**（Obsidian 内置）：设置 → 核心插件 → File Recovery 启用，默认每 5 分钟快照，保留 7 天。Ctrl+P → "File Recovery: Open saved snapshots" 按时间点恢复单个文件。
- **obsidian-git 插件**：定时自动 commit vault 到本地/远程 git 仓库，提供完整的版本历史。

---

## 状态字段模式（进阶）

对于有大量条目需要追踪的项目（类似数据库记录），在每个条目文件的 frontmatter 里加状态字段，比每次全量扫描更高效：

```yaml
status: pending   # 还没处理
status: done      # 已完成，跳过
```

agent 每次只扫 `status: pending` 的条目，处理完立即改为 `done`。不依赖对话记忆，不会重复处理。

---

## 与 Obsidian 的关系

Obsidian 对 agent 来说就是一个文件夹，`[[双链]]`、图谱等功能 agent 不感知。

这套模式适用于任何项目目录，不依赖 Obsidian。Obsidian 的价值是给**你自己**提供更好的浏览界面。
