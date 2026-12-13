# Kiong Skills

一个面向 AI Agent 的个人 Skills 集合，沉淀可复用的提示词、任务规范与工作流。

将重复性的任务封装为独立 Skill，让支持 Skills 的 AI Agent 能够按照明确的输入、处理流程和输出约定完成工作，减少重复编写提示词的成本。

## 技能列表

| Skill | 功能 | 状态 |
| --- | --- | --- |
| [image-style-extractor](./skills/image-style-extractor/) | 从参考图片提取可复用的视觉风格、氛围与功能性色卡 | 可用 |

## 仓库结构

```text
kiong-skills/
├── README.md
└── skills/
    └── image-style-extractor/
        ├── README.md
        ├── SKILL.md
        └── agents/
            └── openai.yaml
```

每个 Skill 独立存放于 `skills/` 下的子目录中。根据任务需要，可以增加 `scripts/`、`references/`、`assets/` 等资源目录。

## 使用方式

### 获取仓库

克隆本仓库，或通过 GitHub 的 **Code → Download ZIP** 下载源码。

```bash
git clone <本仓库的 Git URL>
cd kiong-skills
```

### 在支持 Skills 的 Agent 中使用

1. 在 `skills/` 中选择所需的技能目录。
2. 按目标 Agent 的技能安装或发现规则，将完整目录导入或放入相应的 Skills 路径。
3. 在对话中调用对应 Skill，并提供任务所需的输入。

不同 Agent 的安装路径、调用方式和技能元数据支持情况可能不同，请以实际客户端的说明为准。

### 作为独立提示词使用

如果使用的模型不支持 Skills，可以直接阅读对应的 `SKILL.md`，将其正文作为任务指令或系统提示词，并提供所需输入。涉及脚本或其他资源的技能仍需按各自说明配置运行环境。

## 设计原则

- **独立性**：每个 Skill 尽量自包含，可单独使用和迁移。
- **明确性**：定义清晰的触发条件、输入、处理规则和输出约定。
- **轻量化**：优先使用清晰的指令，仅在必要时引入脚本和外部依赖。
- **可复用性**：将通用工作流与单次任务的数据分离。
- **可迭代性**：根据真实使用反馈持续完善规则和示例。

## 新增 Skill

在 `skills/` 下创建以小写字母和连字符命名的独立目录，至少包含 `SKILL.md`，并建议提供 `README.md`。按需添加运行资源与 Agent 元数据，完成基本测试后更新本页技能列表。

## 维护说明

本仓库记录个人实践中积累的 AI 工作流。不同模型对指令的遵循程度和输出质量可能存在差异，使用时请结合实际任务验证结果。
