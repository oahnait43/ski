# Ski Game - 滑雪大冒险

一个基于 Phaser 3 和 Matter.js 的 H5 滑雪游戏。支持手机重力感应控制。

## 特性

- **物理引擎**: Matter.js 提供真实的物理碰撞和滑行手感。
- **操作**: 手机左右倾斜控制方向，或者使用键盘左右键。
- **无限地图**: 动态生成的无限雪坡和障碍物。
- **配置**: 可通过 URL 参数调整游戏难度和手感。

## 部署到 Cloudflare Pages

1. 将本项目推送到 GitHub/GitLab。
2. 登录 Cloudflare Dashboard，进入 **Pages**。
3. 选择 **Create a project** -> **Connect to Git**。
4. 选择本项目仓库。
5. 构建配置：
   - **Framework preset**: Vite
   - **Build command**: `npm run build`
   - **Build output directory**: `dist`
6. 点击 **Save and Deploy**。

## 游戏配置 (URL 参数)

你可以通过 URL 参数来调整游戏设定：

- `slope`: 坡度带来的加速力 (默认 0.005)。值越大下滑越快。
- `turn`: 转向灵敏度 (默认 0.05)。
- `density`: 障碍物密度基数 (默认 2)。
- `friction`: 摩擦力 (默认 0.005)。

示例 URL: 
`https://your-game.pages.dev/?slope=0.01&density=5`

## 开发

```bash
npm install
npm run dev
```

构建生产版本：

```bash
npm run build
```
