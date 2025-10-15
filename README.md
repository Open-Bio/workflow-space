# Workflow Space 项目

这是一个包含多个Git子模块的工作流项目，用于管理和同步多个相关的GitHub仓库。

## 项目结构

本项目包含以下子模块：

- **DemoPackage** - 演示包
- **FlowBasePackage** - 流程基础包
- **OpenCVPackage** - OpenCV相关包
- **PandasPackage** - Pandas数据处理包
- **uflow** - 工作流核心库

## 初始设置

### 1. 克隆项目（包含子模块）

```bash
# 克隆主项目并同时初始化子模块
git clone --recursive <主项目仓库URL>

# 或者先克隆主项目，再初始化子模块
git clone <主项目仓库URL>
cd workflow-space
git submodule update --init --recursive
```

### 2. 如果已经克隆了主项目但没有子模块

```bash
cd workflow-space
git submodule update --init --recursive
```

## 日常使用

### 更新所有子模块

```bash
# 更新所有子模块到最新版本
git submodule update --remote

# 或者更新特定子模块
git submodule update --remote DemoPackage
```

### 拉取主项目和所有子模块的最新更改

```bash
# 方法1：使用脚本（推荐）
git pull --recurse-submodules

# 方法2：分步执行
git pull
git submodule update --remote --merge
```

### 提交子模块更改

```bash
# 进入子模块目录
cd DemoPackage  # 或其他子模块

# 进行更改并提交
git add .
git commit -m "你的更改说明"
git push

# 返回主项目目录
cd ..

# 更新主项目中的子模块引用
git add DemoPackage
git commit -m "更新DemoPackage子模块"
git push
```

### 添加新的子模块

```bash
# 添加新的子模块
git submodule add <仓库URL> <目录名>

# 例如：
git submodule add https://github.com/username/new-package.git NewPackage
```

### 删除子模块

```bash
# 1. 删除.gitmodules中的条目
git config -f .gitmodules --remove-section submodule.<子模块名>
git config -f .git/config --remove-section submodule.<子模块名>

# 2. 从Git索引中删除
git rm --cached <子模块目录>

# 3. 删除目录
rm -rf <子模块目录>

# 4. 提交更改
git add .gitmodules
git commit -m "删除子模块 <子模块名>"
```

## 常用命令参考

### 查看子模块状态

```bash
# 查看所有子模块状态
git submodule status

# 查看子模块详细信息
git submodule foreach git status
```

### 子模块分支管理

```bash
# 进入子模块并切换到特定分支
cd <子模块目录>
git checkout <分支名>

# 返回主项目并更新引用
cd ..
git add <子模块目录>
git commit -m "更新子模块到 <分支名> 分支"
```

### 强制更新子模块

```bash
# 强制更新所有子模块（会丢失本地更改）
git submodule foreach git reset --hard
git submodule update --remote
```

## 注意事项

1. **子模块是独立的Git仓库**：每个子模块都有自己的Git历史，修改子模块内容需要在子模块目录内进行Git操作。

2. **主项目只跟踪子模块的特定提交**：主项目只记录子模块的特定提交哈希，不会跟踪子模块内的文件内容。

3. **团队协作**：团队成员需要确保在拉取主项目后运行 `git submodule update --init --recursive` 来获取子模块。

4. **子模块更新**：当子模块有更新时，需要手动更新主项目中的子模块引用。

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

## 项目维护

定期执行以下操作以保持项目同步：

1. 更新所有子模块到最新版本
2. 测试所有子模块的兼容性
3. 更新主项目的依赖配置
4. 提交并推送所有更改

---

**最后更新**: $(date)
**维护者**: 项目团队
