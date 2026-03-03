---
name: "readme-generator"
description: "README文档生成器。分析Git提交历史和项目结构，自动生成或完善README文档。Invoke when user wants to create, update or improve project README documentation."
---

# README 文档生成器 (README Generator)

## 功能概述

本技能通过分析项目的Git提交历史和目录结构，自动生成或完善项目的README文档，确保文档内容准确、完整、专业。

## 使用场景

- 新项目需要创建README文档
- 现有README需要更新和补充
- 项目重构后文档需要同步更新
- 项目交接时完善文档

## 工作流程

### 第一步：收集项目信息

1. **分析项目结构**
   - 扫描项目根目录和主要子目录
   - 识别项目类型（Python/Node.js/Java等）
   - 查找配置文件（package.json, requirements.txt, pom.xml等）
   - 识别主要源代码目录

2. **分析Git历史**
   - 获取最近的提交记录
   - 提取关键功能变更
   - 识别版本里程碑
   - 分析贡献者信息

3. **分析现有README（如果存在）**
   - 读取现有内容
   - 识别需要补充的部分
   - 保留有价值的现有内容

### 第二步：生成README内容

根据收集的信息，生成包含以下部分的README：

```markdown
# 项目名称

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Version](https://img.shields.io/badge/version-1.0.0-green.svg)]()

## 项目简介

[项目功能概述]

## 功能特性

- 功能1
- 功能2
- 功能3

## 技术栈

- 语言：Python 3.x / Node.js / ...
- 框架：xxx
- 依赖：xxx

## 项目结构

```
project/
├── src/           # 源代码
├── tests/         # 测试文件
├── docs/          # 文档
├── config/        # 配置文件
└── README.md      # 项目说明
```

## 快速开始

### 环境要求

- Python 3.8+
- Node.js 16+
- ...

### 安装步骤

```bash
# 克隆项目
git clone <repository-url>

# 安装依赖
pip install -r requirements.txt
# 或
npm install
```

### 运行项目

```bash
# 启动命令
python main.py
# 或
npm start
```

## 使用说明

[详细使用说明]

## 配置说明

[配置项说明]

## 更新日志

### v1.0.0 (2024-01-01)
- 初始版本发布
- 功能A实现
- 功能B实现

## 贡献指南

欢迎提交Issue和Pull Request。

## 许可证

[MIT License](LICENSE)
```

### 第三步：智能补充

根据Git提交历史，自动补充：

1. **功能特性列表**
   - 从commit message提取功能点
   - 按模块分类整理

2. **更新日志**
   - 按版本整理提交记录
   - 提取关键变更

3. **配置说明**
   - 分析配置文件
   - 生成配置项说明

## 使用方式

### 基础用法

```
帮我生成项目的README文档
```

### 更新现有README

```
根据最近的Git提交更新README文档
```

### 指定内容

```
生成README，重点说明安装和配置部分
```

## 执行步骤

当用户请求生成README时，按以下步骤执行：

1. **检查Git状态**
   ```bash
   git log --oneline -20
   git log --pretty=format:"%h - %s (%cd)" --date=short -30
   ```

2. **分析项目结构**
   - 列出根目录文件
   - 识别项目类型和配置文件
   - 扫描主要代码目录

3. **读取配置文件**
   - package.json (Node.js项目)
   - requirements.txt / setup.py (Python项目)
   - pom.xml / build.gradle (Java项目)
   - Cargo.toml (Rust项目)

4. **读取现有README**（如果存在）

5. **生成/更新README内容**

6. **预览并确认**

## 输出选项

| 选项 | 说明 |
|------|------|
| `--full` | 生成完整README（默认） |
| `--update` | 仅更新变更部分 |
| `--changelog` | 仅更新更新日志 |
| `--structure` | 仅更新项目结构 |

## 注意事项

1. 生成前会保留现有README中有价值的内容
2. Git历史分析仅读取最近30条提交
3. 敏感信息（密钥、密码等）不会被写入文档
4. 生成的文档遵循Markdown最佳实践

## 示例

**用户**：帮我生成这个项目的README文档

**AI执行**：
1. 分析Git提交历史...
2. 扫描项目结构...
3. 读取package.json/requirements.txt...
4. 生成README内容...

**输出**：完整的README.md文档内容
