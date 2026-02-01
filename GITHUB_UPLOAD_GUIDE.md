# GitHub 上传指南

## 前提条件

1. 已有 GitHub 账号
2. 已安装 Git
3. 已准备好 frontend-standard skill 文件

## 步骤 1: 创建 GitHub 仓库

1. 访问 [GitHub](https://github.com) 并登录
2. 点击右上角的 "+" 按钮，选择 "New repository"
3. 填写仓库信息：
   - **Repository name**: `frontend-standard-skill`（或你喜欢的名称）
   - **Description**: Frontend Standard Skill - 为 AI 编码助手提供前端代码生成规范
   - **Public/Private**: 选择 **Public**（SkillsMP 只会同步公开仓库）
   - **Initialize with README**: 不勾选（我们已经有了 README）
4. 点击 "Create repository"

## 步骤 2: 初始化本地 Git 仓库

在 PowerShell 中运行以下命令：

```bash
# 进入 skill 目录
cd "l:\TRAE-projects\playground\.trae\skills\frontend-standard"

# 初始化 Git 仓库
git init

# 添加所有文件
git add .

# 提交更改
git commit -m "Initial commit: Frontend Standard Skill v1.0.0"

# 添加远程仓库（替换 YOUR_USERNAME 为你的 GitHub 用户名）
git remote add origin https://github.com/YOUR_USERNAME/frontend-standard-skill.git

# 推送到 GitHub
git branch -M main
git push -u origin main
```

## 步骤 3: 验证上传

1. 访问你的 GitHub 仓库页面
2. 确认以下文件都已上传：
   - `SKILL.md`
   - `marketplace.json`
   - `README.md`

## 步骤 4: 更新 marketplace.json

在上传到 GitHub 后，更新 `marketplace.json` 中的仓库地址：

```json
{
  "repository": "https://github.com/YOUR_USERNAME/frontend-standard-skill"
}
```

然后提交并推送更新：

```bash
git add marketplace.json
git commit -m "Update repository URL"
git push
```

## 步骤 5: 等待 SkillsMP 同步

SkillsMP 会定期从 GitHub 同步公开的 skill 仓库。同步完成后，你的 skill 将出现在 [SkillsMP](https://skillsmp.com/) 上。

### 同步要求

- 仓库必须是公开的（Public）
- 仓库至少有 2 个 star（SkillsMP 的质量过滤要求）
- 仓库包含有效的 `SKILL.md` 文件
- 仓库包含 `marketplace.json` 文件（可选，但推荐）

### 加速同步

为了更快地被 SkillsMP 发现，你可以：

1. **获取 Star**: 请朋友或社区成员为你的仓库点赞
2. **添加 Topics**: 在 GitHub 仓库设置中添加相关标签（如 `claude-skill`, `frontend`, `code-quality`）
3. **优化 README**: 确保描述清晰，包含使用示例
4. **分享推广**: 在相关社区分享你的 skill

## 步骤 6: 验证在 SkillsMP 上的显示

1. 访问 [SkillsMP](https://skillsmp.com/)
2. 搜索 "frontend-standard" 或你的用户名
3. 确认 skill 已正确显示

## 维护和更新

### 更新 Skill

当需要更新 skill 时：

```bash
# 修改文件后
git add .
git commit -m "Update skill: 描述你的更改"
git push
```

SkillsMP 会在下次同步时自动更新。

### 版本管理

在 `marketplace.json` 中更新版本号：

```json
{
  "version": "1.1.0"
}
```

## 常见问题

### Q: 为什么我的 skill 没有出现在 SkillsMP 上？

A: 可能的原因：
- 仓库是私有的
- 仓库 star 数不足 2 个
- SkillsMP 还未同步（等待一段时间）
- SKILL.md 格式不正确

### Q: 如何加速同步？

A: 
- 确保仓库是公开的
- 获取至少 2 个 star
- 添加 GitHub topics
- 检查 SKILL.md 格式是否正确

### Q: 可以更新 skill 内容吗？

A: 可以！直接在 GitHub 上更新文件，SkillsMP 会自动同步最新版本。

## 下一步

- [ ] 创建 GitHub 仓库
- [ ] 上传 skill 文件
- [ ] 更新 marketplace.json
- [ ] 获取至少 2 个 star
- [ ] 在 SkillsMP 上验证显示
- [ ] 分享给社区