# GitHub 设置

状态：等待用户确认

## 推荐仓库设置

- 仓库名：`ai-web3-school-learning`
- 可见性：公开
- 描述：`AI x Web3 School 学习笔记、proof-of-work、实验和 Handbook 反馈。`
- License：可选，只有在你希望别人复用内容时再选择。

## 确认后可执行的本地命令

```powershell
git add .
git commit -m "初始化 AI x Web3 School 学习仓库"
gh repo create ai-web3-school-learning --public --source . --remote origin --push --description "AI x Web3 School 学习笔记、proof-of-work、实验和 Handbook 反馈。"
```

当前机器没有安装 `gh` CLI。如果你更喜欢先在 GitHub 网站上手动创建仓库，可以创建后再执行：

```powershell
git remote add origin https://github.com/YOUR_NAME/ai-web3-school-learning.git
git branch -M main
git push -u origin main
```

## 需要确认

- GitHub 用户名或组织名：
- 仓库名：
- 公开还是私有：
- 是否推送当前本地文件：
