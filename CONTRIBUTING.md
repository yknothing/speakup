# 贡献指南

感谢您对本项目的关注！

## 重要说明

**本项目的PR应该提交到 `yknothing/speakup` 仓库，而不是上游的原始仓库。**

## 如何贡献

### 1. Fork 和 Clone

```bash
# Fork 本仓库到您的账号下
# 然后克隆您fork的仓库
git clone https://github.com/YOUR_USERNAME/speakup.git
cd speakup
```

### 2. 设置 Remote

确保您的remote配置正确：

```bash
# 查看当前remote
git remote -v

# origin应该指向yknothing/speakup
# 如果需要添加上游仓库作为参考（可选）
git remote add upstream https://github.com/nishuzumi/gemini-teacher.git
```

### 3. 创建分支

```bash
# 从主分支创建新的功能分支
git checkout -b feature/your-feature-name
```

### 4. 进行修改

- 编写清晰的代码
- 遵循现有的代码风格
- 添加必要的测试
- 更新相关文档

### 5. 提交更改

```bash
git add .
git commit -m "简洁清晰的提交信息"
```

### 6. 推送到您的Fork

```bash
git push origin feature/your-feature-name
```

### 7. 创建Pull Request

**重要：创建PR时，请确保：**
- **Base repository（目标仓库）选择：`yknothing/speakup`**
- **Base（目标分支）：通常是 `main` 或主开发分支**
- **Head repository（源仓库）：您的fork仓库**
- **Compare（源分支）：您的功能分支**

### PR规范

- 使用清晰的标题描述PR的目的
- 在PR描述中详细说明改动内容
- 关联相关的Issue（如果有）
- 确保所有测试通过
- 响应reviewer的评论和建议

## 代码规范

- 遵循Python PEP 8编码规范
- 添加必要的注释
- 保持代码简洁易读

## 问题反馈

如有问题或建议，请在 `yknothing/speakup` 仓库中创建Issue。

## 许可证

通过贡献代码，您同意您的贡献将在MIT许可证下发布。

本 fork 中由 yknothing 拥有的修改和新增内容采用 MIT + NO CLAUDE License (MITNC-1.0)，详见 [LICENSE](LICENSE)。
