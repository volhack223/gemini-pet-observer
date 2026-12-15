<div align="center">

# 🐾 Gemini 桌宠观察窗 · Gemini Pet Observer

**常驻 `gemini.google.com` 与全网页右下角的 Q 版二次元 AI 桌宠与无感额度监控插件**  
*A cute Chibi AI desktop pet & silent quota monitor Chrome/Edge extension for `gemini.google.com` and the web*

[![Manifest V3](https://img.shields.io/badge/Manifest-V3-blue.svg)](#en)
[![Browser](https://img.shields.io/badge/Browser-Chrome%20%7C%20Edge-green.svg)](#en)
[![Version](https://img.shields.io/badge/Version-v2.3.0-orange.svg)](../../releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)

**[简体中文](#zh) &nbsp;|&nbsp; [English](#en)**

</div>

## 📸 预览截图 · Screenshots

| 日常待机与实时额度<br><sub>Idle & Real-time Quota</sub> | 戳一戳果冻 Q 弹互动<br><sub>Jelly Bounce Interaction</sub> |
| :---: | :---: |
| <img src="https://github.com/user-attachments/assets/8ee20c6d-7fdb-4422-a799-c87a4c702cd8" height="260" alt="日常待机与实时额度监控" /> | <img src="https://github.com/user-attachments/assets/38f4e21d-e212-42a1-ba35-d1d5db0de44e" height="260" alt="戳一戳果冻Q弹互动" /> |
| **AI 上下文实时吐槽气泡**<br><sub>AI Context-Aware Reaction</sub> | **右键可视化配置 & 多 Key 轮询**<br><sub>Right-Click Settings & Key Rotation</sub> |
| <img src="https://github.com/user-attachments/assets/1e983844-7ace-446a-a49d-6306ef6d8941" height="260" alt="AI上下文实时吐槽气泡" /> | <img src="https://github.com/user-attachments/assets/bdb67bab-73b0-4efb-9b82-745d0d0a701b" height="260" alt="右键可视化配置面板" /> |

---

<a id="zh"></a>
## 🇨🇳 简体中文

### ✨ 核心特性

* **无感自动校准官方额度**：每轮对话生成完毕后，通过同源隐形 `iframe` 静默读取 `/usage` 页面真实消耗并反算剩余百分比，**不弹窗、不抢焦点、不闪烁顶部标签栏**；支持点击思考气泡随时手动立即校准，并可选开启每轮结束自动冒泡播报本轮额度消耗。
* **🎨 双皮肤热切换 & 15 种情绪表情状态机（v2.2.0 / v2.3.0 升级）**：
  * 内置 **「粉金异瞳（默认）」**（`skins/heterochromia/`）与 **「经典紫瞳」**（根目录原版立绘）两套完整皮肤，右键设置面板一键热切换并跨标签页实时同步。
  * 扩展至 **15 种细腻情绪状态**：`idle`（待机）、`eat`（流式输出啃食 Token）、`xd`（开心）、`grin`（调皮）、`wait`（等待）、`think`（思考）、`love`（贴贴）、`shy`（害羞）、`smug`（得意）、`shock`（震惊）、`angry`（生气）、`cry`（委屈）、`disgust`（嫌弃）、`dizzy`（晕乎）、`sleep`（打盹），与 AI 回复情绪标签实时联动。
* **🔊 离线互动音效、飘散粒子与三连戳彩蛋**：
  * 戳一戳触发果冻 Q 弹物理形变 + 爱心/星星飘散粒子 + 离线本地音效（Q 弹叮咚 `boing_release.wav` / 软萌喵呜 `nya_release.wav` / 小黄鸭 `duck_release.wav` / 静音自由切换）。
  * **1.5 秒内三连戳**触发专属 `grin` 彩蛋动画与 `combo_chime.wav` 连击音效。
* **🌐 全网页冲浪 AI 陪伴 & 内存级识图**：
  * 突破 `gemini.google.com` 限制，可在任意网页陪伴冲浪（非 Gemini 页面自动隐藏额度气泡，不遮挡视野）；支持一键开关全网页模式或屏蔽指定网站。
  * **普通页实时截屏识图（阅后即焚零落盘）+ 视频页 `3s / 10s / 20s` 三帧连拍识图**：支持自定义冷却（默认 20s）与切走自动取消，随时单击桌宠即可主动点评当前网页或视频画面。
* **❤️ 正负双向好感度 & 趣味投喂道具**：
  * 支持 `-100`（憎恨 / 仇视 / 戒备 / 远离）到 `+100`（陌生 / 熟络 / 亲近 / 偏爱 / 满级羁绊）共 **9 档好感度**，可手动拖动滑块测试不同阶段反差台词。
  * 内置投喂道具：🐟 **小鱼干（+6）**、🍮 **焦糖布丁（+10）**、🍋 **超酸柠檬（-5）**、🥦 **苦瓜汁（-8）** 以及特殊道具 🥛 **主人的酸奶（好感 < 50 时 -10，好感 ≥ 50 时 +12）**。
* **🎭 性格 × 行为双维人设 & 🎲 随机心情**：
  * 自由组合性格（可爱 / 傲娇 / 腹黑 / 毒舌 / 冷漠 / 雌小鬼）与行为倾向（好奇 / 关心 / 冷漠 / 鼓励 / 摸鱼 / 认真辅导），支持新增自定义人设与口癖。
  * 开启 **「随机心情」** 后，可按每 15 分钟 / 30 分钟 / 1 小时或每次新网页自动随机切换性格与行为组合。
* **💬 独立大模型聊天窗 & 📜 历史吐槽记录 & 自由拖动缩放**：
  * 随时点击 **「💬 对话」**（或 `Alt + P`）单独和大模型多轮聊天，支持 Google / DeepSeek / 本地 Ollama（免 Key）；左侧气泡默认停留 9 秒（可调 `3s–30s`、悬停暂停消失），全部台词存入 **「📜 记录」**（最近 40 条）。
* **🧠 AI 实时互动大脑 & 多 Key 轮询**：
  * **可视化右键配置面板**：内置 **Google 免费版（`gemini-3.1-flash-lite`）**、**DeepSeek** 与本地 **Ollama** 一键预设，兼容所有 OpenAI 格式接口。
  * **多 API Key 自动轮询与故障转移**：支持粘贴多个 API Key（每行一个），遇到限流（`429`）或单个 Key 异常时自动无缝切换下一个 Key 重试；内置 14 种随机互动剧本与最近 6 句防复读记忆。
  * 基于 Manifest V3 与 `Shadow DOM` 构建，完全隔离网页原有样式。

### 📁 项目文件结构

```text
gemini-pet-observer/
├── manifest.json          # Chrome/Edge 扩展清单文件 (Manifest V3, v2.3.0)
├── background.js          # 后台 Service Worker (大模型 API 请求、截屏识图与多 Key 轮询)
├── content.js             # 页面注入脚本 (无感额度校准、Shadow DOM UI、双皮肤与音效状态机)
├── rules.json             # declarativeNetRequest 规则 (放行同源 iframe 读取用量)
├── LICENSE                # MIT 开源协议
├── icon.png / pet.png     # 扩展管理页图标与预览图
├── *.webp (14 张)         # 「经典紫瞳」皮肤全套情绪立绘 (idle/eat/xd/grin/angry/cry/...)
├── skins/
│   └── heterochromia/     # 「粉金异瞳（默认）」皮肤全套 15 张情绪立绘 (*.webp)
└── sounds/                # 离线互动音效 (boing_release / nya_release / duck_release / combo_chime)
```

### 📦 安装方法（Chrome / Edge）

1. 前往本仓库右侧的 **[Releases](../../releases)** 页面，下载最新版本的 `gemini-pet-observer-v2.3.0.zip`（或 `Source code (zip)`）并解压到一个固定文件夹（安装后请勿删除该文件夹）。
2. 打开浏览器地址栏，输入 `chrome://extensions/`（Edge 浏览器输入 `edge://extensions/`）。
3. 开启右上角的 **开发者模式（Developer mode）**。
4. 点击左上角的 **加载已解压的扩展程序（Load unpacked）**，选择刚刚解压出来的文件夹。
5. 打开或刷新 [Gemini 网页端](https://gemini.google.com/)（或任意网页），右下角即可看到常驻桌宠。

### 🎮 交互操作指南

| 操作方式 | 触发动作 | 效果说明 |
| :--- | :--- | :--- |
| **单击小人** | 戳一戳互动 | 触发果冻 Q 弹动画 + 粒子与离线音效 + 切换表情 + 左侧弹出卖萌或 AI 动态台词 |
| **1.5s 内三连戳** | 连击彩蛋 | 触发专属 `grin` 彩蛋动画与 `combo_chime.wav` 提示音 |
| **双击小人** | 面板切换 | 收起或重新展开头顶的额度思考气泡 |
| **右键小人** | 设置面板 | 打开/关闭 **可视化配置卡片**（皮肤、音效、好感度、人设、AI 接口与测试连接） |
| **单击思考气泡** | 手动校准 | 立即在后台无感同步 `/usage` 最新剩余百分比与重置倒计时 |

### ⚙️ 配置 AI 实时吐槽大脑（可选）

不配置 API Key 时，插件默认使用内置的本地卖萌词库，开箱即用；如需开启 AI 实时上下文吐槽与识图点评：

1. **鼠标右键点击**右下角的小人，打开配置面板。
2. 点击面板顶部的 **`填入 Google 免费版`**（推荐前往 Google AI Studio 申请免费 API Key，默认使用低延迟的 `gemini-3.1-flash-lite`）、**`填入 DeepSeek`** 或切换本地 **Ollama**。
3. 在 `API Keys` 输入框中粘贴你的密钥（**支持同时填入多个 Key，每行一个**，插件会自动轮询调用）。
4. 勾选 **`启用对话与点击实时吐槽`**，点击左下角 **`测试连接`** 确认返回绿色成功提示后，点击 **`保存生效`** 即可。

### 🎨 自定义皮肤与默认台词

* **更换角色立绘**：直接替换 `skins/heterochromia/` 或根目录中对应情绪名称的透明背景 `.webp` 图片（保持文件名一致），然后在 `chrome://extensions/` 点击插件的刷新图标即可生效。
* **修改本地台词**：打开 `content.js`，搜索 `CUTE_LINES` 数组，自由增删本地兜底卖萌台词。

### 🔒 隐私与免责声明

* **本地密钥安全**：所有填入的 API Key 均仅保存在当前浏览器的本地隔离存储（`chrome.storage.local`）中，仅在触发桌宠对话时直连你配置的 API 接口，绝不上传至任何第三方服务器。
* **阅后即焚识图**：页面截屏与视频抽帧仅在内存中临时编码并发送至你自行配置的大模型接口，不写入本地磁盘，也不经过任何中转服务器。
* **素材说明**：本项目仅供学习与个人效率辅助使用。如需二次分发或上架扩展商店，请确保立绘与音效素材符合对应授权规范。

### 🙏 开源参考与致谢

本项目在设计理念、交互细节与视觉体验上参考并致敬了以下优秀开源项目（感谢各位原作者的开源贡献）：

* [yunjuanyunshu114-byte/antigravity-observer](https://github.com/yunjuanyunshu114-byte/antigravity-observer)（核心参考与灵感来源：参考其桌面观察窗猫娘桌宠理念、双皮肤热切换、戳一戳果冻 Q 弹粒子与离线音效交互，以及额度悬浮气泡设计）
* [MeteorNOX/DeepSeek-Balance-Whale-Widget](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget)（上游桌面看板娘额度悬浮挂件交互灵感）
* [Void-LifeStream/dsh-gemini-kitten-widget](https://github.com/Void-LifeStream/dsh-gemini-kitten-widget)（上游 Gemini 猫娘桌宠状态机与互动表现灵感）
* [Sutera-Diffusus/dsh-whale-musume](https://github.com/Sutera-Diffusus/dsh-whale-musume)（上游双形态皮肤与彩蛋特效交互参考）

### 📄 开源协议

本项目基于 [**MIT License**](./LICENSE) 开源，欢迎 Fork、二次修改与公开发布衍生版本（请在分发时保留原始版权与许可声明；参考与复用的上游 MIT 开源组件亦遵循其各自原 MIT 许可）。

---

<a id="en"></a>
## 🇺🇸 English

### ✨ Key Features

* **Silent Official Quota Calibration**: Automatically reads real usage data from `/usage` via a same-origin invisible `iframe` after each chat turn and calculates remaining percentages—**no pop-up tabs, no focus stealing, and no tab bar flickering**. Click the thought bubble anytime to trigger an instant manual sync, with optional per-turn usage toast notifications.
* **🎨 Dual Hot-Swappable Skins & 15-Expression State Machine (New in v2.2.0 / v2.3.0)**:
  * Includes two complete skins out of the box—**Pink-Gold Heterochromia (Default)** (`skins/heterochromia/`) and **Classic Violet** (root `*.webp`)—switchable via right-click settings and synced across tabs.
  * 15 expressive states (`idle`, `eat`, `xd`, `grin`, `wait`, `think`, `love`, `shy`, `smug`, `shock`, `angry`, `cry`, `disgust`, `dizzy`, `sleep`) dynamically driven by Gemini streaming and AI emotion tags.
* **🔊 Offline Poke Sounds, Particle Effects & Triple-Poke Combo**:
  * Single clicks trigger squishy jelly bounce physics, floating heart/star particles, and selectable offline WAV sounds (`boing`, `nya`, `duck`, or `mute`).
  * **3 pokes within 1.5s** trigger a special `grin` easter-egg animation and `combo_chime.wav`.
* **🌐 Web-Wide Companion & Memory-Only Vision**:
  * Accompanies you across any webpage (auto-hides the quota bubble on non-Gemini tabs) with site blocklist support, customizable cooldown, and tab-switch cancellation.
  * Supports **zero-disk real-time screenshot vision** on regular pages and **3s/10s/20s 3-frame burst capture** on video pages.
* **❤️ Bidirectional Affection (-100 to +100), Feeding Items & Dual-Axis Persona**:
  * 9 affection tiers with feeding snacks/prank items, combinable Personality × Behavior presets, optional **Random Mood** timer, standalone multi-turn chat modal (`Alt + P`), and 40-item quote history.
* **🧠 AI Real-Time Interaction Brain & Multi-Key Rotation**:
  * Right-click visual settings card with one-click presets for **Google Free API (`gemini-3.1-flash-lite`)**, **DeepSeek**, and local **Ollama**, plus round-robin multi-key failover (`429` auto-retry) and Shadow DOM style isolation.

### 📁 Project Structure

```text
gemini-pet-observer/
├── manifest.json          # Chrome/Edge Extension Manifest (Manifest V3, v2.3.0)
├── background.js          # Service Worker (LLM requests, screenshot vision & multi-key rotation)
├── content.js             # Content Script (silent quota sync, Shadow DOM UI, skins & sounds)
├── rules.json             # declarativeNetRequest rules (allows same-origin /usage iframe)
├── LICENSE                # MIT License
├── icon.png / pet.png     # Extension icon & preview artwork
├── *.webp (14 sprites)    # Classic Violet skin sprites
├── skins/
│   └── heterochromia/     # Default Pink-Gold Heterochromia skin (15 *.webp sprites)
└── sounds/                # Offline WAV sound effects (boing / nya / duck / combo_chime)
```

### 📦 Installation (Chrome / Edge)

1. Go to the **[Releases](../../releases)** page, download `gemini-pet-observer-v2.3.0.zip` (or `Source code (zip)`), and extract it to a permanent folder (do not delete this folder after installing).
2. Open `chrome://extensions/` in Chrome (or `edge://extensions/` in Edge).
3. Enable **Developer mode** in the top-right corner.
4. Click **Load unpacked** in the top-left corner and select the extracted folder.
5. Open or refresh [Gemini Web](https://gemini.google.com/) (or any webpage)—your desktop pet will appear in the bottom-right corner.

### 🎮 Controls & Interactions

| Action | Trigger | Behavior |
| :--- | :--- | :--- |
| **Single-Click Pet** | Poke interaction | Plays jelly bounce + particles + offline sound + switches expression + shows speech bubble |
| **Triple-Click (1.5s)** | Combo easter egg | Triggers playful `grin` animation and `combo_chime.wav` |
| **Double-Click Pet** | Toggle panel | Collapses or expands the overhead quota thought bubble |
| **Right-Click Pet** | Settings card | Opens/closes visual config panel (skins, sounds, affection, persona, API & test) |
| **Click Thought Bubble** | Manual sync | Immediately calibrates remaining 5h/weekly quota & reset countdown in the background |

### 🔒 Privacy & Disclaimer

* **Local Key Storage**: All entered API keys are stored strictly in your browser's isolated `chrome.storage.local` and sent only to your configured API endpoint when triggered—never to any third-party server.
* **Ephemeral Vision**: Page screenshots and video frames are encoded purely in memory and discarded immediately after the request; nothing is written to disk.

### 🙏 Open-Source Credits & References

This project draws design inspiration and interactive ideas from the following open-source projects:

* [yunjuanyunshu114-byte/antigravity-observer](https://github.com/yunjuanyunshu114-byte/antigravity-observer) (Core inspiration: Gemini catgirl observer widget concept, hot-swappable dual skins, jelly-bounce particles/offline poke sounds, and quota thought bubble UX)
* [MeteorNOX/DeepSeek-Balance-Whale-Widget](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget) (Upstream desktop quota widget interaction inspiration)
* [Void-LifeStream/dsh-gemini-kitten-widget](https://github.com/Void-LifeStream/dsh-gemini-kitten-widget) (Upstream Gemini catgirl sprite state machine & interaction ideas)
* [Sutera-Diffusus/dsh-whale-musume](https://github.com/Sutera-Diffusus/dsh-whale-musume) (Upstream dual-skin & combo easter-egg reference)

### 📄 License

This project is open-sourced under the [**MIT License**](./LICENSE). Forks, modifications, and derivative releases are welcome—please retain the original copyright and license notice upon redistribution (referenced upstream MIT components remain subject to their respective MIT licenses).
