# PHASE

**在雨林与玻璃方格之间，探索自己的音乐收藏。**

PHASE 是一款以空间交互为核心的网页音乐播放器。将电脑中的音乐导入歌单，在会响应鼠标的方格墙中浏览收藏，进入唱片页面开始聆听。

项目使用 React、TypeScript 和 Three.js 构建。音乐文件与歌单保存在浏览器本地，无需账号或业务服务器。

![PHASE 交互歌单墙](docs/research/forest-home.png)

## 功能

- **交互歌单墙**：方格随鼠标移动产生位移、倾斜与平滑复位，点击歌单进入详情。
- **动态雨林场景**：植物模型、水面反射、雨线、涟漪与轻微风动。
- **本地音乐导入**：支持多文件导入，逐个报告成功或失败，不中断其他文件的导入。
- **歌单管理**：创建歌单、添加音乐、重命名；使用按钮、方向键或触摸横滑切换歌单。
- **持续播放**：播放、暂停、上一首、下一首、进度定位和音量控制；切换页面不打断音乐。
- **本地保存**：刷新后保留曲库，等待用户操作再开始播放。
- **响应式界面**：适配桌面与手机，支持键盘焦点与减少动态效果设置。

![PHASE 歌单与播放器](docs/research/local-detail.png)

## 快速开始

需要 Node.js 22.12+（或 20.19+）和 npm。

```bash
git clone https://github.com/cloveiso22-mylove/phase-music-player.git
cd phase-music-player
npm ci
npm run dev
```

打开终端输出的地址，点击 **导入音乐**，创建歌单并选择音频文件。初始曲库为空，仓库不附带音乐。

构建与预览：

```bash
npm run build
npm run preview
```

## 使用说明

推荐导入 MP3、WAV；FLAC、OGG、M4A 等格式取决于浏览器的解码支持。NCM、QMC 等加密音乐格式不能直接播放。

播放队列按照点选歌曲所在歌单的顺序建立，播放到队尾后停止。浏览其他歌单不会替换当前队列。

音频与歌单通过 IndexedDB 保存在当前浏览器、当前站点来源下。更换浏览器、域名或端口会进入另一份曲库；清除站点数据也会清除已保存的音乐。请保留原始音频文件。

项目尚未提供账号登录、云端同步或跨设备曲库。

## 技术结构

| 层级 | 实现 |
| --- | --- |
| 页面与路由 | React 19、TypeScript、React Router |
| 场景与交互 | Three.js、WebGL、CSS 动画 |
| 音频播放 | 全局 HTMLAudioElement、Blob URL |
| 数据存储 | IndexedDB、idb |
| 构建与验证 | Vite、Playwright |

```text
src/
├── pages/          # 发现页与歌单详情
├── features/       # 方格墙、雨林场景、播放器与编辑弹窗
├── data/           # 曲库读写与音频导入
├── main.tsx        # 应用入口与路由
├── style.css       # 基础布局
└── refinement.css  # 材质与界面样式
public/             # 场景模型、字体与解码资源
scripts/            # 浏览器检查脚本
docs/research/      # 交互研究与截图记录
```

## 流程验证

先安装测试浏览器并启动生产预览：

```bash
npx playwright install chromium
npm run build
npm run preview -- --port 4173
```

保持预览服务运行，在另一个终端执行：

```bash
npm test
```

脚本使用独立浏览器会话与临时生成的测试音频，检查导入、播放、暂停、进度定位、切歌、刷新恢复和移动端布局，不修改日常使用的曲库。

## 设计参考与素材来源

空间方格交互和雨林场景参考 [Fabian Tjoe-A-On 的个人网站](https://fabiantjoeaon.com/)。本项目用于人机交互课程实验，音乐播放器的页面、数据管理与播放逻辑为本项目实现。

雨林植物模型及其内嵌贴图来自参考站的 [plant-wall.glb](https://fabiantjoeaon.com/assets/models/meadow/plant-wall.glb)，Space Mono 字体文件也取自参考站。相关第三方素材的权利归各自权利人所有；仓库未声明这些素材可自由再分发或商用。

场景采用独立的 WebGL 实现，并未运行参考站的生产代码。水面、雾效与交互细节存在差异，不是原站的逐像素复刻。场景首次加载包含约 7.7 MB 的植物模型，实际流畅度取决于设备图形性能。
