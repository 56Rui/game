# LAST DROP · 最后一跳

一款可直接在浏览器运行的 3D 第一人称生存射击游戏。使用 Three.js 渲染，游戏代码为原生 HTML、CSS 和 JavaScript，无需打包构建。

## 游玩

将仓库部署到 GitHub Pages 后，打开站点即可游玩。也可以用任意静态文件服务器在本地预览，例如：

```bash
python -m http.server 8000
```

随后访问 `http://localhost:8000`。Three.js 通过 jsDelivr CDN 加载，运行时需要网络连接。

## 操作

- 桌面：WASD 移动，鼠标转向，左键开火，R 换弹，Shift 冲刺，Esc 暂停；右键锁定鼠标瞄准。
- 手机/平板：左侧虚拟摇杆移动，右侧区域滑动转向，开火按钮射击，瞄准按钮缩放，↻ 按钮换弹。
- 淘汰 11 名敌方作战人员并活到最后；90 秒后安全区开始收缩，离开安全区会持续损失生命值。

## GitHub Pages

仓库的 `index.html` 位于根目录。可在 GitHub 仓库设置中启用 Pages，并选择 `Deploy from a branch`、`main` 分支和 `/ (root)` 目录。
