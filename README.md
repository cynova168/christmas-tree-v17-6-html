# christmas-tree-v17.6

🎄 单文件粒子圣诞树页面，零依赖，Canvas 2D 实时渲染。

## 效果

- 3600+ 针叶粒子构成的旋转锥体树，带深度透视与呼吸感
- 螺旋灯带 + 彩色装饰球，独立闪烁相位
- 树顶星：辉光 + 旋转光芒
- 星空与飘雪双层粒子，随鼠标轻微视差

## 交互

| 操作 | 效果 |
| --- | --- |
| 拖动 | 旋转树体 |
| 滚轮 | 缩放 |
| 点击 | 切换配色（松绿 / 极光 / 曦金 / 紫酱） |

## 使用

双击 `index.html` 直接用浏览器打开，无需构建、无需服务器。

## 部署

推送 `main` 分支会触发 `.github/workflows/pages.yml`，通过 GitHub Actions 发布到 GitHub Pages。首次部署需在仓库 Settings → Pages 把 Source 设为 **GitHub Actions**。
