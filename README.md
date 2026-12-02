# Latent Art Wallpaper

用 Canvas 在浏览器中生成程序艺术，可用作 Wallpaper Engine 的网页壁纸，也可在工作台中调节画面并导出作品。项目由 `latent-art-canvas` 演进而来。

## 打开壁纸

访问 [GitHub Pages](https://ccawmiku.github.io/Latent-Art/)，或下载仓库后直接打开 `index.html`。在 Wallpaper Engine 中导入网页项目时，以 `index.html` 为入口，保留其同目录下的 [project.json](project.json)、`src/css` 和 `dist`。也可以在网页壁纸中填入 Pages 地址。

- 壁纸模式可暂停、手动切换下一张、重启画布，并调整切换间隔、绘制轴向、铺满或居中显示、雾面模糊和配色。普通浏览器首次运行默认居中、每秒切换一次；Wallpaper Engine 可从 [project.json](project.json) 应用自己的属性默认值。
- 四种切换方式分别为步进成长、随机画布、逐条揭示和逐维过渡。步进可调旅程长度与过冲，逐条模式可调结构网格和揭示顺序。
- 使用右下角星形按钮进入工作台，使用 `BACK` 返回壁纸。工作台可切换绘制方式、调色板和激活函数，保存 PNG 或将帧序列导出为 ZIP。

设置和画布状态保存在当前浏览器的 `localStorage`。源码中的状态格式和存储键定义见 [state.js](src/js/state.js) 与 [constants.js](src/js/constants.js)。

## 开发与发布

需要 Node.js 24、npm 和 Python 3。浏览器入口载入 esbuild 生成的 IIFE，源码由 [main.js](src/js/main.js) 初始化。

```sh
npm ci
npm test
npm run build
npm run serve
```

打开 `http://127.0.0.1:18088` 预览。改动 JS 模块后重新构建，也可在另一个终端持续运行 `npm run build:watch`。

```sh
npx playwright install chromium
npm run test:e2e
```

单元测试覆盖渲染器和调色板注册、状态恢复及过渡逻辑。Playwright 检查连续生成的浏览器行为，并自动启动本地 HTTP 服务。

Pages 从 `dev` 的根目录直接发布文件。修改源码后需同时提交生成的 `dist/latent-art.js`，因为 Pages 和本地 HTML 均直接引用该文件。旧版 V3 单文件工作台仍可从 [standalone/index.html](standalone/index.html) 打开。原仓库历史保留在 `archive/latent-art-canvas/main` 和 `archive/latent-art-canvas/archive` 分支。

项目按 [MIT 许可证](LICENSE) 发布，保留原项目版权声明。
