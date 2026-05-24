# Agent 协作操作手册

> 本文档记录本项目中的工作规范、目录结构和协作流程，确保人机协作的一致性和可复现性。

---

## 📁 项目目录结构

```
code-archaeology/
├── AGENTS.md              # 本文件：操作手册与协作规范
├── paper/                 # 论文目录：每个 paper 一个独立子文件夹
│   └── raft/              # 示例：Raft 共识算法论文
│       ├── README.md      # 该论文的阅读指南（阅读路线 + 笔记区）
│       ├── raft.md        # MinerU 解析后的论文正文（Markdown）
│       ├── pdf/
│       │   └── Raft.pdf   # 原始 PDF（对照用）
│       └── images/        # 论文中的 Figure 图片（本地离线可用）
│           ├── figure_01.jpg
│           └── ...
└── [其他项目文件...]
```

### 目录组织原则

- **每个 paper 一个文件夹**：`paper/<paper-name>/`
- **自包含**：每个 paper 文件夹内包含阅读指南、解析正文、原始 PDF、图片，不依赖外部路径
- **相对路径**：Markdown 中的图片链接使用相对路径（如 `images/figure_01.jpg`），确保离线可预览

---

## 🔄 PDF 论文处理流程

当用户放入一个新的 PDF 论文时，按以下步骤处理：

### Step 1：解析 PDF

1. **优先尝试 MinerU KIE SDK**（`mineru-kie-sdk`）
   - 需要 `pipeline_id`
   - **限制**：单文件 ≤ 10 页
   - 适用场景：短篇文档、关键信息提取

2. **若 KIE SDK 失败**（如页数超限）
   - 转用 **MinerU 通用解析 API**（`https://mineru.net/api/v4/extract/task`）
   - 需要 `Bearer Token`
   - **限制**：单文件 ≤ 200 页，≤ 200MB
   - 该 API 返回 `task_id`，需轮询获取结果

3. **用户已自行解析**
   - 用户可能已通过网页版 MinerU 解析并下载了 `.md` 文件
   - 直接将 `.md` 放入对应 paper 目录

### Step 2：提取并下载图片

解析后的 Markdown 中图片通常是 CDN 链接（如 `https://cdn-mineru.openxlab.org.cn/...`）：

1. 创建 `paper/<name>/images/` 目录
2. 从 Markdown 中提取所有图片 URL
3. 下载图片到本地，统一命名为 `figure_XX.jpg`
4. **替换 Markdown 中的链接**为相对路径：`images/figure_XX.jpg`
5. 验证预览是否正常显示

### Step 3：建立目录结构

```bash
paper/<paper-name>/
├── README.md      # 阅读指南（人工编写）
├── <paper-name>.md   # 解析后的论文正文
├── pdf/
│   └── <original>.pdf
└── images/
    └── figure_XX.jpg
```

### Step 4：编写阅读指南

为每篇论文编写 `README.md`，包含：
- **阅读路线**：分 Phase 规划，标注必读/选读/跳过
- **时间估算**：每 Phase 预计阅读时间
- **核心概念清单**：关键术语和机制
- **笔记区模板**：预留疑问记录、概念整理、复述练习

---

## 📝 阅读指南编写规范

### 内容结构

```markdown
# <论文标题> 阅读指南

## 📖 本文档作用
简要说明这份指南的用途。

## 🎯 阅读策略
- 先骨架后细节
- 带着问题读
- ...

## 🗺️ 核心阅读路线
### Phase 1：XXX（X 分钟）
- 阅读范围：§X.X
- 必看内容：...
- 关键问题：...
- 可跳过：...

### Phase 2：XXX（X 分钟）⭐
...

## 🚫 可直接跳过的章节
| 章节 | 跳过理由 |

## 📝 笔记区
### 疑问记录
### 关键概念整理
### 自己的话复述

## 🔗 文件索引
| 文件 | 说明 |
```

### 标记约定

| 标记 | 含义 |
|------|------|
| ⭐⭐⭐ | 核心必读，理解算法的支柱 |
| ⭐⭐ | 重要，建议阅读 |
| ⭐ | 补充内容，可选 |
| 🚫 | 可直接跳过 |

---

## 🤖 Agent 工作规范

### 1. 先确认，后执行

涉及文件结构变更、删除文件、覆盖内容前，先向用户确认。

### 2. 命名规范

- 文件夹：`小写 + 连字符`，如 `raft`, `distributed-systems`
- 文件：与文件夹同名，如 `raft/raft.md`
- 图片：`figure_XX.jpg`（两位数字，不足补零）

### 3. 路径规范

- Markdown 中的图片链接必须使用**相对路径**
- 禁止依赖绝对路径或外部 CDN 链接（下载后替换）

### 4. 验证步骤

- 文件移动后，检查 Markdown 中的链接是否需要更新
- 图片下载后，在 Markdown 预览中验证是否能正常显示

### 5. 清理临时文件

- 脚本文件（如 `parse_raft.py`, `download_images.py`）执行后应删除
- 只保留最终产物和必要的工具脚本

---

## 🛠️ 常用工具

### MinerU 文档智能抽取

- **KIE SDK**：`pip install mineru-kie-sdk`
  - 适用：≤ 10 页文档
  - 需要：`pipeline_id`

- **通用解析 API**：`POST https://mineru.net/api/v4/extract/task`
  - 适用：≤ 200 页文档
  - 需要：`Bearer Token`

### WebBridge

- 用于访问需要浏览器渲染的网页（如 MinerU 文档）
- 状态检查：`~/.kimi-webbridge/bin/kimi-webbridge status`

---

## 🎓 论文阅读协作流程（结对问答式）

每读完一个 Phase，按以下流程进行：

### Step 1：Agent 讲解
- Agent 精读对应章节，用大白话讲解核心机制
- 配合 Figure 图片辅助理解
- 讲完后提出 2-3 个深入思考题

### Step 2：构建问答笔记
- 在 `notes/` 下创建 `phaseX-<topic>.md`
- Part 1：概念理解题（基于讲解内容）
- Part 2：深入思考题（Agent 提出的拓展问题）
- 附加：自检清单 + 遗留疑问区

### Step 3：用户逐条回答
- 用户在聊天中口头回答（或打字）
- Agent 现场判断对错、补充遗漏
- 有疑惑的地方即时结对讨论
- **必须等用户确认"理解了"之后，再进入下一题**

### Step 4：确认理解
- 用户所有问题回答正确、理解到位
- **用户主动表示"没问题了"后，Agent 再出下一题**
- 遗留疑问记录到笔记中
- 进入下一个 Phase

### 笔记模板结构

```markdown
# Phase X：<主题> — 理解性问答

## Part 1：概念理解（基于讲解内容）
### Q1：...
### Q2：...

## Part 2：深入思考题
### Q7：...

## 自检清单
- [ ] ...

## 遗留疑问
```

---

## 📌 协作 checklist

### 处理新论文时

- [ ] 确认解析方式（KIE SDK / 通用 API / 用户已解析）
- [ ] 创建 `paper/<name>/` 目录结构
- [ ] 提取并下载图片到 `images/`
- [ ] 替换 Markdown 中的图片链接为相对路径
- [ ] 移动原始 PDF 到 `pdf/`
- [ ] 编写 `README.md` 阅读指南
- [ ] 清理临时脚本文件
- [ ] 验证 Markdown 预览正常

### 阅读每个 Phase 时

- [ ] Agent 讲解核心内容
- [ ] 提出深入思考题
- [ ] 创建 `notes/phaseX-<topic>.md` 问答笔记
- [ ] 用户逐条回答，Agent 现场判断
- [ ] 补充遗漏、讨论疑惑
- [ ] 确认理解后进入下一 Phase

---

> **最后更新**：2026-05-24  
> 本文档随工作流程的演进而更新。
