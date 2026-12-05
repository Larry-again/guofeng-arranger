# 国风编曲器

一个单文件的“五声音阶编曲实验室”。打开网页就能用，不需要安装、不需要联网。

## 在线访问

https://你的用户名.github.io/仓库名/

## 本地运行

双击 `index.html`，用 Chrome 或 Edge 打开即可。所有音色已内嵌，无需联网。

## 它能做什么

- **选曲**：内置 13 首（小星星、春日影、青花瓷原谱双轨、周杰伦 9 首）
- **编曲**：一键把曲子按音高分成旋律 / 中声部 / 低音三轨
- **换音色**：9 件乐器，7 件为真实采样（钢琴、吉他、电吉他、二胡、古筝、笛子、架子鼓）
- **五声化**：一键把 4（fa）和 7（si）替换掉，改成宫商角徵羽
- **配器模板**：8 套预设组合，一键套用
- 每轨独立音量、静音、独奏、八度；支持撤销

## 操作

- 选一条音轨 → 在谱上**空白处单击**画一个音
- **拖动**一片 → 复制到当前轨（两条轨叠着响）
- **Alt + 拖动** → 搬走
- **右键点音符** → 删除
- **Shift + 拖动** → 抹掉本轨在这一段的音
- **Ctrl+Z** → 撤销

## 技术说明

- 纯前端：HTML + CSS + JavaScript，无框架、无构建、无后端
- 音频：Web Audio API，真实采样用 `decodeAudioData` + `playbackRate` 变调
- MIDI：自写 SMF 解析器（支持 VLQ、running status、变速）
- 采样以 base64 内嵌，整个作品就是一个 HTML 文件

## 开源资源引用

| 资源 | 来源 | 许可 |
| --- | --- | --- |
| 钢琴采样 | [tonejs-instruments](https://github.com/nbrosowsky/tonejs-instruments) | 免费使用 |
| 木吉他采样 | 同上 | 免费使用 |
| 电吉他采样 | 同上 | 免费使用 |
| 长笛采样（作笛子用） | 同上 | 免费使用 |
| 二胡采样 | [sfzinstruments/aliexpress-erhu](https://github.com/sfzinstruments/aliexpress-erhu) | CC0 |
| 古筝采样 | [sparklecatta-lang/XSXB-Band-Samples](https://github.com/sparklecatta-lang/XSXB-Band-Samples) | CC0 |
| 鼓组采样 | [sfzinstruments/TicTokMen.RetroDrums1](https://github.com/sfzinstruments/TicTokMen.RetroDrums1) | CC0 |
| 曲目 MIDI | [wfz2006/piano-scores](https://github.com/wfz2006/piano-scores)、[jaychou-musicbox-scores](https://github.com/wfz2006/jaychou-musicbox-scores) | 公开仓库 |

曲目仅作功能演示素材，作品本体是编曲工具。如涉及版权问题，请联系删除。

## 已知限制

- 音色为采样变调，超过 ±6 个半音会有失真
- 五声化会改变原曲旋律，部分歌曲（如小星星）改变后会明显“跑味”，这是设计上的对照实验，不是 bug
- 不支持多轨录音、混响、母带处理
