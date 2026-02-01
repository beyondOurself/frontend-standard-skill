# Frontend Standard Skill

为 AI 编码助手提供前端代码生成规范，确保生成的前端代码符合现代语法、组件化开发和最佳实践。

## 简介

Frontend Standard Skill 是一个为 AI 编码助手设计的规范工具，它确保生成的前端代码遵循以下核心原则：

- 数据处理采用结构化方式
- 使用现代 ES6+ 语法
- Vue 组件化开发
- 代码简洁高效（DRY 原则）
- CSS 样式优先级（原子化 CSS 优先）
- 遵循 LoongZero 前端开发规范

## 功能特性

### 1. 数据处理规范
- 解构赋值
- 展开运算符
- 数组方法（filter、map、sort 等）
- 函数参数解构和默认值

### 2. 现代语法规范
- ES6+ 特性（箭头函数、模板字符串、async/await）
- 可选链和空值合并运算符
- 浏览器兼容性指南

### 3. Vue 开发规范
- Composition API 优先
- 组件化原则（单一职责、可复用性）
- 组件结构规范
- Props 和 Emits 规范

### 4. 代码简洁性规范
- DRY 原则
- 函数式编程
- 条件判断简化

### 5. HTML 规范
- 代码格式规范
- 标签和属性规范

## 安装

### Claude Code
将 skill 文件夹复制到你的项目或个人目录：

```bash
# 项目级
cp -r frontend-standard ~/.claude/skills/

# 个人级
cp -r frontend-standard .claude/skills/
```

### OpenAI Codex CLI
```bash
cp -r frontend-standard ~/.codex/skills/
```

### 一键安装
如果使用支持 marketplace.json 的插件，可以运行：

```bash
/plugin install frontend-standard
```

## 使用

当 AI 编码助手需要生成前端文件时，会自动调用此 skill，确保生成的代码符合规范。

示例触发场景：
- 创建 Vue 组件
- 编写 JavaScript 函数
- 处理数据结构
- 编写 HTML 模板
- 编写 CSS 样式

## 规范参考

本 skill 参考 [LoongZero 前端开发规范](https://doc.loongzero.com/)，结合了团队日常业务需求和最佳实践。

## 兼容性

- Claude Code >= 1.0
- OpenAI Codex CLI >= 1.0
- ChatGPT >= 1.0

## 许可证

MIT License

## 贡献

欢迎提交 Issue 和 Pull Request 来改进这个 skill！

## 作者

Your Name

## 相关链接

- [LoongZero 前端开发规范](https://doc.loongzero.com/)
- [SKILL.md 标准](https://github.com/anthropics/skills)
- [SkillsMP](https://skillsmp.com/)