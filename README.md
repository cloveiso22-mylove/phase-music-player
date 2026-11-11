# PHASE · 个人声音档案

独立于“余音”的实验 3 网页音乐播放器。React + TypeScript + Vite、Three.js、IndexedDB。无需业务后端，音频不上传。

## 启动

```powershell
cd "D:\大学\人机交互技术\实验3-音乐播放器"
npm.cmd install
npm.cmd run dev -- --port 5173
```

打开终端显示的地址。选择“导入音乐”，新建或选择歌单，再选择本地音频。建议始终使用相同地址与端口：浏览器存储按来源隔离，4173 与 5173 不共享曲库。清理站点数据会清除音乐；这里不是原文件的备份。

```powershell
npm.cmd run build
npm.cmd run preview -- --port 4173
node scripts/verify.mjs
```

验收脚本需要 Playwright Chromium（`npx.cmd playwright install chromium`）以及已启动的 4173 预览服务。脚本使用独立临时浏览器和内存生成的 WAV，不把测试歌曲放进用户曲库。

## 文件组织

- `src/pages/Pages.tsx`：发现页 `/`、歌单页 `/playlists/:id`。
- `src/features/GridWall.tsx`：实例化 3D 方格、鼠标距离反馈、静态降级。
- `src/features/Player.tsx`：常驻单音频实例、独立队列、进度和音量。
- `src/features/ImportDialog.tsx`：导入、逐文件结果、错误提示。
- `src/data/library.ts`：IndexedDB 三个存储区与原子导入事务。
- `docs/research/`：参考站拆解证据、桌面/手机截图、验证结果。

曲库默认为空。点击歌曲建立队列；浏览其他歌单不改变播放队列；队尾停止；刷新不会自动播放。歌单切换支持按钮、方向键和触摸横滑，首尾不循环。

## 参考范围

参考 https://fabiantjoeaon.com/ 的空间方格交互与详情页左右预览，音乐产品内容和抽象封面为本项目实现，未复制原站作品素材或运行原站生产代码。详细差异见 `docs/research/拆解与对照.md`。
