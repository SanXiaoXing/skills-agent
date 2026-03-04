# Skills Agent 技能集合

面向 AI 助手的技能仓库，提供可复用的任务处理模板。每个技能通过 `SKILL.md` 定义触发条件、执行流程和输出规范，便于在实际对话中快速调用。

## 核心能力

- 知识辩论与掌握度评估
- 学习路线规划与章节化内容生成
- README 自动生成与增量更新
- 板卡驱动 Python 封装代码生成

## 目录结构

```text
skills-agent/
├── debate-learning/
│   └── SKILL.md
├── learning-route/
│   └── SKILL.md
├── readme-generator/
│   └── SKILL.md
├── driver-python-generator/
│   └── SKILL.md
├── LICENSE
└── README.md
```

## 技能清单

| 技能名 | 作用 | 典型触发语句 |
|------|------|------|
| `debate-learning` | 通过四轮辩论检验知识理解，并输出评估报告 | 我想辩论的知识点是：Python 装饰器 |
| `learning-route` | 生成并维护学习路线，支持章节详细内容展开 | 我想学习 Python 数据分析，帮我制定学习路线 |
| `readme-generator` | 分析项目结构与 Git 历史，生成或完善 README | 根据最近提交更新项目 README |
| `driver-python-generator` | 基于 `.h/.dll/.lib` 生成板卡驱动 Python 封装 | 根据头文件和 DLL 生成 Python 驱动 |

## 技能详情

### 1) debate-learning

- 目标：通过结构化反方质疑，帮助用户发现知识盲区
- 流程：概念定义 → 应用场景 → 深度原理 → 关联拓展
- 输出：包含评分、优势、薄弱环节、学习建议的评估报告

### 2) learning-route

- 目标：把学习目标拆解为章节化路线并持续跟踪
- 流程：收集需求 → 生成路线 → 写入 `LEARNING.md` → 章节展开
- 输出：学习路线文档与章节详细学习材料

### 3) readme-generator

- 目标：提升 README 的完整性、准确性和可维护性
- 流程：分析结构与提交历史 → 合成文档 → 补全更新日志与配置说明
- 输出：可直接落地的 README 内容

### 4) driver-python-generator

- 目标：快速产出可接入项目的板卡驱动 Python 文件
- 流程：解析头文件与动态库 → 生成 `ctypes` 映射 → 补齐 `open/close/setup/main`
- 输出：统一风格的驱动文件与最小自测链路

## 快速开始

### 环境要求

- Git
- 支持该技能体系的 AI 助手运行环境

### 获取项目

```bash
git clone <repository-url>
cd skills-agent
```

### 使用方式

1. 在对话中描述任务目标
2. AI 助手根据触发条件选择对应技能
3. 按 `SKILL.md` 中流程执行并返回结构化结果

示例：

```text
根据最近的Git提交历史和当前目录结构，完善这个项目的README
```

## 技能文件规范

每个技能目录都包含一个 `SKILL.md`，并遵循统一元数据格式：

```yaml
---
name: "skill-name"
description: "技能描述。Invoke when [触发条件]"
---
```

建议正文至少包含：

- 功能概述
- 适用场景
- 执行流程
- 输入输出约束
- 示例

## 更新日志

### 2026-03-03

- 初始化仓库结构
- 新增 `debate-learning`
- 新增 `learning-route`
- 新增 `readme-generator`
- 新增 `driver-python-generator`

## 贡献指南

1. Fork 仓库并创建分支
2. 新增或修改技能目录中的 `SKILL.md`
3. 保持触发条件与输出格式清晰可执行
4. 提交 Pull Request

## 许可证

MIT License
