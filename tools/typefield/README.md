# 字场 TYPEFIELD / 歌词 PV 动效工作台

入口：[index.html](index.html)。下载或解压后使用 Chrome 或 Edge 打开；无需安装、构建、登录或网络服务。手机可使用支持本地 HTML 文件的浏览器，导出建议使用桌面浏览器。

## 使用
1. 导入或粘贴 LRC、SRT、VTT，也可使用普通文本（每句 3 秒）。时间戳为歌词出现时间。SRT/VTT 使用开始时间；下一句或末句停留决定持续时间。
2. 选择时间线中的一句，点击左侧预设。每句可设置独立字体、字号、字重、动效速度（0.2–4 倍）、入场占比和转场（硬切、交叉淡化、横向推移、遮罩擦除、缩放接力）。速度不改变歌曲或歌词时间戳。
3. 文字、底层构成、顶层装饰、附加图形分别改色和开关。遮罩本身用于裁切，不直接显示；附加层的色彩用于可见的遮罩装饰及其他图形。
4. 可选导入音频，离线检测瞬态峰值并估计 BPM。强度可调整，手动 BPM 与节拍偏移可覆盖检测结果。导入字体支持 TTF/OTF/WOFF/WOFF2，能否使用取决于浏览器和字体格式。
5. 导出 PNG 单帧、PNG 序列 ZIP 或 WebM。画布始终为 16:9，支持 540p/720p/1080p、24/30/60fps、透明/黑/白/自定义背景。PNG 序列保留透明通道；WebM 透明依赖浏览器编码器，须在剪辑软件验证。视频不含音轨。PNG 序列最多 1800 帧或 250MB，长曲分段导出。WebM 实时编码，不要切换到后台。
6. 保存 JSON 工程；音频与自定义字体文件不会嵌入，打开后需重新导入（字体重新导入后需要在相应歌词中重新选择）。

## 预设
七大类，每类十套；图册内可搜索及悬停或键盘聚焦播放。所有预设由原生 Canvas 绘制，无外部素材或网络调用。

- 01–10：几何构成与网格
- 11–20：自然现象与粒子
- 21–30：影视片头与叙事
- 31–40：实验字体与程序化设计
- 41–50：副歌与大场面
- 51–60：印刷、数字界面与装饰艺术
- 61–70：React Bits 灵感，独立 Canvas 重写（无 React 依赖）；[组件参考](https://reactbits.dev/get-started/index)。渐变、粒子、彗星刻度等随时间线运行。

## 已知限制
节拍检测是瞬态峰值估计，并非专业节拍跟踪或逐字歌词对齐。竖排和超长歌词的排版仍需人工检查。此版本不是 AE 工程，也不提供任意图层关键帧编辑。实际手机、Safari 和剪辑软件兼容性尚未验证。独立本地版本，开发分支待审核，未合并或部署。

参考：[Creative Bloq 动态字体案例](https://www.creativebloq.com/typography/examples-kinetic-typography-11121304)、[Kinetic Typography Experiments](https://www.behance.net/gallery/72905057/Kinetic-Typography-Experiments?locale=en_US)、[MDN Canvas captureStream](https://developer.mozilla.org/en-US/docs/Web/API/HTMLCanvasElement/captureStream)、[MDN MediaRecorder](https://developer.mozilla.org/en-US/docs/Web/API/MediaRecorder)。
