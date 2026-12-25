# duanyan 桌面版 UI 优化

端砚生命科学桌面端的界面重做版本，基于 [duanyan-life-science-desktop](https://github.com/qyr89yp8wf-create/duanyan-life-science-desktop) 的 `mvp` 分支。

**[在线预览](https://okrabing.github.io/duanyan-preview/)**：不用安装，直接在浏览器里使用。登录暂未连接账号服务，研究示例使用预置数据。

**[下载页](https://okrabing.github.io/duanyan-desktop-ui/)**：介绍和 Windows、Mac 安装包。更新内容见[版本说明](RELEASE.md)，历史版本在 [Releases](https://github.com/OkraBing/duanyan-desktop-ui/releases)。

## 改了什么

- **视觉**：海军蓝配蓝绿，浅色磨砂玻璃；登录页和首页用点阵演绎双螺旋和细胞。
- **对话**：执行过程一行一步，点一步在右侧看脚本、输入和输出，左右同时选中。右侧是分栏，放执行过程和产出文件，可以搜索、拖宽、复制和下载；每种格式只显示自己的内容，PDF 可以翻页和缩放。回答分步出现，可以停止。
- **序列组件**：整体评分、逐位解读、变异对照、续写结果、氨基酸与三维结构。
- **工作台**：按对话排列，每段对话下面列出它创建的批量任务和定时任务，可以展开、筛选和搜索。需要用户选择的对话显示“待确认”；部分失败和失败归入“待处理”，点“处理异常”先看失败的条目和原因。
- **定时任务**：每次执行留一条记录，可以下载结果、查看详情；错过的执行只补跑最近一次。
- **专家工具**：蛋白质、暗病毒、虚拟细胞、基因测序、脑机理和文献六位专家，各自带有该领域的分析能力；八种科研图表插件，用表格画图，可以调整选项，保存 PNG、SVG 和绘图数据。
- **交互**：标题和筛选固定，只有内容滚动；切换选项时控件尺寸不变。

新样式在 `desktop/v3.css`，设计变量在 `design/v3/tokens.json`，走查记录在 [review-log.md](design/v3/review-log.md) 和 [v1.2 的 20 轮审查](docs/Tricky审查_v1.2_20261224.md)，下载页源文件在 `design/landing/`。

## 运行

需要 Node.js 24。

```bash
npm ci
node node_modules/electron/install.js
npm start
```

`npm test` 运行自动检查，`npm run pack -- --mac --arm64` 打安装包（Windows 用 `--win --x64`）。

下面是原项目的说明。其中的客户端下载链接指向改版前的版本。

---

## 原项目：端砚生命科学 Desktop MVP v1.0

**[开始这里](开始这里.md)** · [下载 Windows 与 Mac 客户端](https://github.com/qyr89yp8wf-create/duanyan-life-science-desktop/releases/tag/desktop-mvp-v1.0) · [版本说明](RELEASE.md)

评审请从「开始这里」进入，按 M01–M24 核对产品需求、设计规范、DSH 还原资料和验收记录。下载源码后请完整解压，保留目录结构。

### 跨平台开发

使用 Node.js 24，在仓库根目录依次运行 `npm ci`、`node node_modules/electron/install.js` 和 `npm start`。运行 `npm test` 验证本地项目、技能、文件引用及重启恢复。浏览器走查还需要 Chrome，详见 [DSH 开发与验收](docs/DSH开发与验收.md)。

Windows 运行 `npm run pack -- --win --x64`。macOS 运行 `npm run pack -- --mac --arm64` 或 `npm run pack -- --mac --x64`。输出位于 release 目录。原生 Windows 宿主另用 desktop/build.ps1 构建。
