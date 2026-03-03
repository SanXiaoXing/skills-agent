---
name: "learning-route"
description: "Manages learning roadmap and generates detailed chapter content. Invoke when user wants to create learning plans or needs chapter-specific learning materials."
---

# Learning Route Manager

This skill helps you create and manage structured learning roadmaps, save them to LEARNING.md, and generate detailed learning content for specific chapters.

## When to Use

**CRITICAL: Invoke this skill when:**
- User wants to create a new learning roadmap
- User needs to plan their learning objectives and chapters
- User asks to save learning content to LEARNING.md
- User needs detailed learning materials for specific chapters
- User wants to break down learning content into smaller, manageable pieces

## Core Workflow

### Phase 1: Create Learning Roadmap

1. **Gather Learning Requirements**
   - Ask user about their learning topic/subject
   - Understand their current skill level
   - Identify their learning goals
   - Determine timeframe and priorities

2. **Structure the Roadmap**
   - Create main learning objectives
   - Break down into logical chapters/sections
   - Estimate difficulty and time for each chapter
   - Define prerequisites and dependencies

3. **Save to LEARNING.md**
   - Use the existing LEARNING.md template structure
   - Fill in basic information section
   - Create chapter sections with:
     - Chapter name and learning objectives
     - Estimated time and difficulty
     - Initial knowledge points (can be refined later)
     - Learning resources (can be added later)
     - Practice exercises (can be added later)

### Phase 2: Generate Detailed Chapter Content

When user requests detailed content for a specific chapter:

1. **Analyze the Chapter**
   - Review the chapter's learning objectives
   - Understand the knowledge points listed
   - Consider the difficulty level and target audience

2. **Generate Comprehensive Learning Materials**
   - **Theoretical explanations**: Clear, step-by-step explanations of concepts
   - **Practical examples**: Code samples, diagrams, or real-world applications
   - **Hands-on exercises**: Progressive exercises from basic to advanced
   - **Common pitfalls**: Typical mistakes and how to avoid them
   - **Additional resources**: Links to documentation, tutorials, or reference materials

3. **Organize Content Structure**
   ```markdown
   ## [Chapter Name] - Detailed Learning Content

   ### 📚 Core Concepts
   - Concept 1 explanation
   - Concept 2 explanation

   ### 💡 Practical Examples
   - Example 1 with code/diagram
   - Example 2 with code/diagram

   ### 🎯 Hands-on Exercises
   - Exercise 1: [Description]
     - Difficulty: ⭐
     - Estimated time: X minutes
   - Exercise 2: [Description]
     - Difficulty: ⭐⭐
     - Estimated time: Y minutes

   ### ⚠️ Common Pitfalls
   - Pitfall 1 and how to avoid it
   - Pitfall 2 and how to avoid it

   ### 🔗 Additional Resources
   - [Resource 1](link)
   - [Resource 2](link)
   ```

### Phase 3: Update LEARNING.md

After generating detailed content:

1. Update the chapter's knowledge points if new ones were discovered
2. Add or update learning resources
3. Refine practice exercises based on generated content
4. Update chapter status if appropriate
5. Add learning notes section with key takeaways

## LEARNING.md Template Structure

The LEARNING.md file should follow this structure:

```markdown
# 学习路线：[主题名称]

## 基本信息
- **学习目标**: [具体目标]
- **当前水平**: [初级/中级/高级]
- **预计完成时间**: [日期]
- **开始日期**: [日期]
- **结束日期**: [日期]
- **状态**: [规划中/进行中/已完成]

## 学习章节

### 第 X 章：[章节名称]
- **学习目标**: [具体目标]
- **预计时间**: [时长]
- **难度**: ⭐⭐⭐
- **状态**: [未开始/进行中/已完成]

#### 知识点
- [ ] [知识点 1]
- [ ] [知识点 2]

#### 学习资源
- [ ] [资源 1]
- [ ] [资源 2]

#### 实践练习
- [ ] [练习 1]
- [ ] [练习 2]

#### 学习笔记
> 记录学习过程中的重点、难点和心得体会

## 学习进度追踪

| 章节 | 状态 | 开始时间 | 完成时间 | 备注 |
|------|------|----------|----------|------|
| 第 1 章 | 未开始 | - | - | - |

## 学习总结

### 已完成章节
- 暂无

### 遇到的问题
- 暂无

### 心得体会
> 记录整体学习心得和建议
```

## Best Practices

1. **Start with a clear roadmap**: Always create the high-level structure first before diving into details
2. **Make chapters progressive**: Ensure each chapter builds on previous ones
3. **Be realistic with time estimates**: Consider the user's skill level and available time
4. **Provide actionable content**: Every chapter should have clear, practical learning materials
5. **Track progress**: Regularly update the status and notes in LEARNING.md
6. **Adapt to user needs**: If user requests changes to the roadmap, update LEARNING.md accordingly

## Example Interaction

**User**: "我想学习Python数据分析，帮我制定一个学习路线"

**Skill Actions**:
1. Ask about current Python knowledge level
2. Create a roadmap with chapters like:
   - Chapter 1: Python基础回顾
   - Chapter 2: NumPy数组操作
   - Chapter 3: Pandas数据处理
   - Chapter 4: Matplotlib数据可视化
   - Chapter 5: 实战项目
3. Save to LEARNING.md with estimated times and difficulties
4. Offer to generate detailed content for any chapter

**User**: "我想详细学习第3章Pandas"

**Skill Actions**:
1. Read Chapter 3 from LEARNING.md
2. Generate comprehensive content covering:
   - DataFrame和Series基础
   - 数据读取和写入
   - 数据清洗和预处理
   - 数据筛选和分组
   - 实战示例代码
   - 练习题
3. Provide the detailed learning materials
4. Update LEARNING.md with any new resources or refined knowledge points

## Important Notes

- Always read the existing LEARNING.md before making changes to avoid overwriting
- When updating LEARNING.md, preserve the structure and formatting
- If LEARNING.md doesn't exist, create it using the template above
- Be flexible: users may want to modify their roadmap as they learn
- Focus on practical, actionable content rather than just theory
- Consider including code examples, diagrams, or other visual aids when appropriate
