# 文档管理仓库

本仓库用于系统化管理 AI 生成的各类文档，按类别组织，便于检索和维护。

---

## 📁 目录结构

```
.
├── docs/                    # 文档主目录
│   ├── skills/             # Skill 开发文档
│   │   └── *.md           # 技能说明、最佳实践
│   ├── agents/             # Agent 架构文档
│   │   └── *.md           # 架构设计、协作模式
│   ├── guides/             # 学习指南与教程
│   │   └── *.md           # 入门到精通各类教程
│   ├── references/         # 参考资料
│   │   └── *.md           # API 文档、规范、速查表
│   └── assets/             # 资源文件
│       ├── templates/     # 文档模板
│       ├── images/        # 图片资源
│       └── diagrams/      # 图表、流程图
├── memory/                  # 记忆与日志
│   └── YYYY-MM-DD.md     # 每日对话记录
├── scripts/                 # 自动化脚本
│   └── *.sh / *.py       # 文档生成、整理脚本
├── archive/                 # 归档目录（旧文档）
├── .gitignore              # Git 忽略规则
└── README.md               # 本文件
```

---

## 📂 分类说明

### docs/skills/ - Skill 开发
存放 Skill 相关的技术文档：
- Skill 设计规范
- 触发机制详解
- MCP 工具集成指南
- Skill 案例库

### docs/agents/ - Agent 架构
存放 Agent 系统架构文档：
- Agent 设计模式
- 多 Agent 协作方案
- 调度策略
- 性能优化

### docs/guides/ - 学习指南
存放教程性质的文档：
- 入门教程
- 进阶指南
- 实战案例
- FAQ

### docs/references/ - 参考资料
存放速查性质的内容：
- API 速查表
- 命名规范
- 配置参数
- 错误码对照

### docs/assets/ - 资源文件
存放非文本资源：
- PPT/Word/Excel 模板
- 流程图源文件
- 截图、示意图
- 品牌素材

### memory/ - 记忆日志
按日期存放对话记录：
- `2026-04-09.md` - 当日对话摘要
- 重要决策记录
- 待办事项

### scripts/ - 自动化脚本
提升效率的小工具：
- 文档格式化脚本
- 目录索引生成
- 归档整理

---

## 🚀 使用规范

### 文件命名规范

| 类型 | 命名格式 | 示例 |
|------|----------|------|
| 文档 | `kebab-case.md` | `skill-design-guide.md` |
| 指南 | `领域-级别.md` | `feishu-beginner.md` |
| 日期文件 | `YYYY-MM-DD.md` | `2026-04-09.md` |
| 脚本 | `用途.sh/py` | `generate-index.sh` |

### 文档模板

新建文档时，建议包含以下结构：

```markdown
# 标题

> 一句话描述本文档用途

---

## 目录

- [要点1](#要点1)
- [要点2](#要点2)

---

## 要点1

内容...

## 要点2

内容...

---

*创建于：YYYY-MM-DD | 作者：xxx | 标签：#skill #guide*
```

### Git 提交规范

```
type: 简短描述

详细说明（可选）

type 类型：
- feat: 新文档
- update: 更新内容
- move: 移动文件
- archive: 归档旧文档
- chore: 维护性工作
```

---

## 🔍 快速查找

| 我要找... | 去这里 |
|-----------|--------|
| Skill 怎么写 | `docs/skills/` |
| 入门教程 | `docs/guides/` |
| API 参数 | `docs/references/` |
| 之前的对话 | `memory/` |
| PPT 模板 | `docs/assets/templates/` |

---

## 📝 维护日志

| 日期 | 操作 | 说明 |
|------|------|------|
| 2026-04-09 | 初始化仓库 | 创建目录结构 |
| 2026-04-09 | 添加文档 | 《Skill 与 Agent 开发手册》 |

---

> 💡 **提示**：使用 `tree -L 3` 命令查看目录结构
