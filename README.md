# 国风编曲器

一个单文件的「五声音阶编曲实验室」。打开网页就能用，不需要安装、不需要联网（音色全部内嵌）。

> 把一首歌拆开，再拼成你自己的国风——不是教你编曲，是让你亲手证明「中国味是调出来的」。

## 在线访问

https://larry-again.github.io/guofeng-arranger/

## 本地运行

双击 `index.html`，用 Chrome / Edge 打开即可。

## 它能做什么

- **曲库**：12 首（春日影、青花瓷原谱双轨、周杰伦 9 首）
- **编曲**：一键把曲子按音高分成旋律 / 中声部 / 低音三轨
- **音色**：9 件乐器，7 件为真实采样（钢琴、吉他、电吉他、二胡、古筝、笛子、架子鼓）
- **五声化**：一键把 4（fa）和 7（si）替换掉，改成宫商角徵羽，支持 12 个宫音
- **配器模板**：8 套预设组合，一键套用
- **混音**：每轨独立音量（0–150%）、静音、独奏、八度
- **视图**：乐谱支持 100%–800% 缩放与横向滚动，播放时自动跟随
- **主题**：白天（白金）/ 夜间（墨绿），选择会记住；白天带祥云与仙鹤装饰
- **辅助**：乐器悬浮说明、25 步撤销、导出 JSON / 单文件 HTML

## 操作

- 选一条音轨 → 在谱上**空白处单击**画一个音（即时发声）
- **拖动**一片 → 复制到当前轨（两条轨叠着响）
- **Alt + 拖动** → 搬走
- **右键点音符** → 删除
- **Shift + 拖动** → 抹掉本轨在这一段的音
- **Ctrl+Z** → 撤销

## 技术说明

- 纯前端：HTML + CSS + JavaScript，无框架、无构建、无后端
- 音频：Web Audio API。真实采样用 `decodeAudioData` + `playbackRate` 变调；鼓组按音高选鼓件
- MIDI：自写 SMF 解析器（支持 VLQ、running status、变速、变时基）
- 渲染：Canvas 2D 钢琴卷帘 + DOM 时间轴缩略条
- 全部采样以 base64 内嵌，整个作品就是一个 HTML 文件（约 5 MB）

## 开源资源引用

### 音频采样

| 资源 | 来源 | 许可 |
| --- | --- | --- |
| 钢琴采样（A2/A3/A4/A5） | [tonejs-instruments](https://github.com/nbrosowsky/tonejs-instruments) | 免费使用 |
| 木吉他采样（A2/A3/A4） | 同上 | 免费使用 |
| 电吉他采样（A2–A5） | 同上 | 免费使用 |
| 长笛采样（C4/A4/E5，作「笛子」） | 同上 | 免费使用 |
| 二胡采样（D5/G5/C6） | [sfzinstruments/aliexpress-erhu](https://github.com/sfzinstruments/aliexpress-erhu) | CC0 |
| 古筝采样（G3/G4/G5） | [sparklecatta-lang/XSXB-Band-Samples](https://github.com/sparklecatta-lang/XSXB-Band-Samples) | CC0 |
| 鼓组采样（5 件） | [sfzinstruments/TicTokMen.RetroDrums1](https://github.com/sfzinstruments/TicTokMen.RetroDrums1) | 开源采样 |

### 图标

| 资源 | 来源 | 许可 |
| --- | --- | --- |
| 编钟、祥云、仙鹤 | [game-icons.net](https://game-icons.net)（作者 GameIcons） | CC BY 3.0 |
| 二胡、笛子、葫芦丝、钢琴、吉他、电吉他、架子鼓、竖琴 | [UIX Icons](https://github.com/mdrakibshekh/uix-icons)（作者 MD Rakib Shekh） | MIT |

> 说明：图标库中没有古筝图标，古筝暂以竖琴图标代替。

### 曲目 MIDI

| 资源 | 来源 |
| --- | --- |
| 青花瓷（C 调简易版） | [wfz2006/piano-scores](https://github.com/wfz2006/piano-scores) |
| 周杰伦 9 首（八音盒版） | [wfz2006/jaychou-musicbox-scores](https://github.com/wfz2006/jaychou-musicbox-scores) |

曲目仅作功能演示素材，作品本体是编曲工具。如涉及版权问题，请联系删除。

### 背景图

白天 / 夜间两张国风背景图由作者提供（AI 生成）。

## 已知限制

- 音色为采样变调，超过 ±6 个半音会有明显失真
- 编钟、葫芦丝仍为合成音色（无可靠开源采样）
- 五声化会改变原曲旋律，部分歌曲改变后会明显「跑味」——这是设计上的对照实验，不是 bug
- 未适配移动端，建议 1280×800 以上桌面浏览器

## 许可证

代码部分为作者原创。第三方采样与图标遵循各自许可（见上表）。
