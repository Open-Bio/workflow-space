# Workflow Space 项目

这是一个包含多个Git子模块的工作流项目，用于管理和同步 [Open-Bio](https://github.com/Open-Bio) 组织下的多个相关仓库。

## 项目结构

本项目包含以下子模块：

- **DemoPackage** - 演示包 ([Open-Bio/DemoPackage](https://github.com/Open-Bio/DemoPackage))
- **FlowBasePackage** - 流程基础包 ([Open-Bio/FlowBasePackage](https://github.com/Open-Bio/FlowBasePackage))
- **OpenCVPackage** - OpenCV相关包 ([Open-Bio/OpenCVPackage](https://github.com/Open-Bio/OpenCVPackage))
- **PandasPackage** - Pandas数据处理包 ([Open-Bio/PandasPackage](https://github.com/Open-Bio/PandasPackage))
- **uflow** - 工作流核心库 ([Open-Bio/uflow](https://github.com/Open-Bio/uflow))

## 快速开始

### 克隆项目

```bash
# 克隆主项目并同时初始化所有子模块
git clone --recursive https://github.com/Open-Bio/workflow-space.git
cd workflow-space
```

### 如果已经克隆了主项目但没有子模块

```bash
cd workflow-space
git submodule update --init --recursive
```

## 日常使用

### 拉取最新更新

```bash
# 拉取主项目和所有子模块的最新更改（推荐）
git pull --recurse-submodules

# 或者分步执行
git pull
git submodule update --remote --merge
```

### 更新所有子模块到最新版本

```bash
# 更新所有子模块到最新版本
git submodule update --remote

# 更新特定子模块
git submodule update --remote DemoPackage
```

### 检查子模块状态

```bash
# 查看所有子模块状态
git submodule status

# 查看子模块详细信息
git submodule foreach git status
```

### 开发工作流

```bash
# 1. 拉取最新更新
git pull --recurse-submodules

# 2. 进入需要修改的子模块
cd DemoPackage  # 或其他子模块

# 3. 进行开发工作
# ... 修改代码 ...

# 4. 提交子模块更改
git add .
git commit -m "你的更改说明"
git push

# 5. 返回主项目并更新子模块引用
cd ..
git add DemoPackage
git commit -m "更新DemoPackage子模块"
git push
```

### 切换到特定分支

```bash
# 进入子模块并切换到特定分支
cd <子模块目录>
git checkout <分支名>

# 返回主项目并更新引用
cd ..
git add <子模块目录>
git commit -m "更新子模块到 <分支名> 分支"
git push
```

## 故障排除

### 子模块显示为未跟踪文件

```bash
git submodule update --init --recursive
```

### 子模块更新失败

```bash
# 清理并重新初始化
git submodule deinit --all
git submodule update --init --recursive
```

### 子模块分支问题

```bash
# 检查子模块当前分支
git submodule foreach git branch

# 切换到主分支
git submodule foreach git checkout main
```

## 重要提醒

1. **子模块是独立的Git仓库**：每个子模块都有自己的Git历史，修改子模块内容需要在子模块目录内进行Git操作。

2. **主项目只跟踪子模块的特定提交**：主项目只记录子模块的特定提交哈希，不会跟踪子模块内的文件内容。

3. **团队协作**：团队成员克隆项目时使用 `git clone --recursive` 来获取所有子模块。

4. **定期更新**：建议定期运行 `git pull --recurse-submodules` 来保持所有子模块同步。

---

**项目地址**: [Open-Bio/workflow-space](https://github.com/Open-Bio/workflow-space)  
**维护者**: [Open-Bio](https://github.com/Open-Bio) 组织
