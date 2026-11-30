# Christmas Tree · v17.6

一棵用纯 Canvas 2D 手写透视投影绘制的 3D 粒子圣诞树，单文件、零依赖，可以直接托管到 GitHub Pages。

![preview](preview.png)

## 特性

- 4600 颗按圆锥螺旋分布的针叶粒子，按深度排序绘制，有前后层次
- 320 颗随机闪动的彩灯、620 点金色灯串、顶部脉冲星
- 190 片带视差的飘雪，暗角与地光晕
- 拖动鼠标/手指旋转，松手后惯性回到自动匀速旋转
- 自适应 DPR、窗口缩放、移动端竖屏；尊重 `prefers-reduced-motion`
- 没有任何外部资源与第三方库，离线可用

## 本地预览

直接双击 `index.html`，或起一个本地服务：

```powershell
python -m http.server 8000
```

然后打开 <http://localhost:8000>。

## 部署到 GitHub Pages

1. 在 GitHub 新建仓库 `christmas-tree-v17.6`（Public，不要勾选初始化 README）
2. 在本目录执行：

```powershell
git init
git add .
git commit -m "feat: christmas tree v17.6"
git branch -M main
git remote add origin https://github.com/<你的用户名>/christmas-tree-v17.6.git
git push -u origin main
```

3. 仓库 **Settings → Pages → Build and deployment**：Source 选 `Deploy from a branch`，Branch 选 `main` / `(root)`，保存
4. 1 分钟左右访问：

```
https://<你的用户名>.github.io/christmas-tree-v17.6/
```

## 自定义

| 想要的效果 | 改哪里 |
| --- | --- |
| 树更高更瘦 | `TREE_H`、`TREE_R` |
| 更密/更亮的灯 | `LIGHT_SPRITES`、`lights` 里的 `s`（尺寸） |
| 自转速度 | 主循环里 `vel += (0.0075 - vel) * ...` 的 `0.0075` |
| 文案 | `<div class="caption">` 内的 `h1` / `p` |
| 配色 | 顶部 `SP` 里的 RGB 字符串 |
