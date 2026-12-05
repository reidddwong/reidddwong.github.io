# Ruidong Wang — Homepage

Personal academic homepage deployed on GitHub Pages.

## Directory

```
reidwong-site/
├── index.html          # 主页入口
├── images/avatar.png   # 头像（占位图，可自行替换同名文件）
├── assets/
│   ├── css/main.css    # 站点样式
│   ├── js/main.min.js  # 导航菜单脚本
│   └── fonts/          # Font Awesome 图标字体
└── README.md
```

## Deploy to GitHub Pages

1. 在 GitHub 新建仓库，仓库名必须为 **`reidddwong.github.io`**（与用户名一致，全小写）。
2. 将本目录下的 `index.html`、`images/`、`assets/` 全部推送到该仓库的 `main` 分支根目录：

   ```bash
   git init
   git add .
   git commit -m "personal homepage"
   git branch -M main
   git remote add origin https://github.com/reidddwong/reidddwong.github.io.git
   git push -u origin main
   ```

3. 仓库 **Settings → Pages**，Source 选择 `Deploy from a branch`，分支 `main` / 根目录 `(root)`。
4. 等待约 1–2 分钟，访问 <https://reidddwong.github.io/>。

## Customization

- **头像**：替换 `images/avatar.png`（保持同名即可）。
- **个人信息 / 经历 / 获奖**：直接编辑 `index.html` 对应板块。
- **论文**：目前为占位文案，有论文后在 `Publications` 板块按原有卡片结构补充。
- **邮箱 / GitHub**：在 `index.html` 顶部侧边栏链接处修改。
