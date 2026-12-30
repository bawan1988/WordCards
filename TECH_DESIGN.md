# 单词卡 · Word Cards — 技术方案设计

> 版本：v1.0 · 日期：2026-12-30 · 状态：已实现（本文为开发后补的技术方案，忠实还原当前代码实现）
> 关联文档：产品设计见 `PRD.md`；打磨历史见 `polish-log.md`。

## 1. 技术选型与设计原则

| 维度 | 选型 | 理由 |
| --- | --- | --- |
| 交付形态 | 单文件 HTML（`Word Cards.html`） | 双击即用、零安装、零联网 |
| 语言 | 原生 JavaScript（无框架） | 体积小、无构建链、可离线 |
| 样式 | 内联 CSS + CSS 变量主题 | 单文件内聚，`data-theme` 换肤 |
| 数据 | 浏览器 localStorage | 无需后端，数据不出本机 |
| 语音 | Web Speech API（`speechSynthesis`） | 调用系统 TTS，完全离线 |
| 动画 | `requestAnimationFrame` + 内联 SVG | 实现「软纸卷起」弧面，非 CSS 动画 |

设计原则：**零依赖、零构建、零网络、数据本机化**。所有能力内聚在单个 HTML 文件，牺牲可维护性换取极低的使用门槛。

## 2. 整体架构

三层结构同处一个文件：

```
Word Cards.html
├── <style>            CSS（1–438 行）——主题变量 + 布局 + 组件样式 + 动画
├── <body>             DOM（440–603 行）——三栏骨架 + 两个模态面板
└── <script>           JS（605–1708 行）——解析 / 状态 / 渲染 / 交互 / 动画
```

### 数据流

```
Markdown 文本
   │  ingest() / readFile() / 粘贴
   ▼
parseMarkdown() ────────────► WORDS[]（词条数组）
   │                              │
   │ saveSource() → localStorage   │ buildSegments() 按日期分组
   ▼                              ▼
setWords() ◄────────────────── list（当前学习队列）◄── 选段/分批过滤
   │                              │
   ▼                              ▼
renderSegs() 左栏            i / stage（当前索引 / 三拍阶段）
   │                              │
   ▼                              ▼
render() 渲染卡片 ◄──────────── 点击 / 连读 / 翻页
   │
   ├── markLearned() ──► renderRail() 右栏 ──► localStorage
   └── speak() ──► speechSynthesis（系统 TTS）
```

## 3. 核心模块设计

| 模块 | 函数 | 职责 |
| --- | --- | --- |
| 解析器 | `parseMarkdown` / `splitHead` / `build` | Markdown → 词条对象 |
| 状态 | 全局变量（`WORDS`/`list`/`i`/`stage`/…） | 单一运行时状态 |
| 存取 | `saveSource`/`loadSource`/`saveLog`/`loadLog`/… | localStorage 读写 |
| 主题 | `applyTheme`/`loadTheme`/`cycleTheme` | CSS 变量换肤 |
| 静音 | `setMuted`/`soundAllowed`/`syncSoundBtns` | 声音开关 |
| 学习记录 | `markLearned`/`learnedToday`/`todayKey` | 每日计数去重 |
| 语音 | `pickVoice`/`speak`/`speakExample`/`englishFragments` | TTS 朗读 |
| 渲染 | `setWords`/`renderSegs`/`renderRail`/`render`/`apply` | 三栏 DOM 更新 |
| 连读 | `autoStart`/`autoStep`/`speakAndWait`/`autoAdvance` | 自动过段 |
| 翻页 | `drawLeaf`/`turnPage`/`cardSnapshotHTML` | SVG 翻页动画 |

## 4. 关键算法与实现细节

### 4.1 词条解析（`parseMarkdown`）

- **日期行识别**：`DATE_RE = /^\s*(\d{1,2})\s*[.\-/月]\s*(\d{1,2})\s*日?\s*$/`，命中则记为当前分组日期。
- **词头拆分**（`splitHead`）三级回退：
  1. `**word** rest`（粗体词头）；
  2. `word /phon/ rest`（词头后紧跟音标）；
  3. `word rest`（空格分隔）。
- **音标提取**：`/.../` 或 `[...]` 包裹。
- **标签切分**：`TAGS = 例句|例|短语|区分|词根|句型|习语`，用带标签的正则切出释义与补充段。
- **`｜` 分隔**：整行「释义｜例句」。
- **去重**：按词头（归一化：小写、撇号统一、去末尾句点），保留「评分」更高的一条（`meaning长度 + extra长度 + 音标10分`）。

### 4.2 音色选择（`pickVoice`）

- `PREFERRED` 按自然度优先序列出 Siri 系（Flo/Eddy/Reed/Sandy/Shelley 美英音）→ Google/Ava → 经典音色兜底。
- `BLOCKED` 正则排除机械/特效音色（Bad News、Bells、Zarvox、Albert 等 20+）。
- 用户手动选择的音色存 `LS_VOICE`，优先于 `PREFERRED`。

### 4.3 英文片段提取（`englishFragments`）

按字符扫描，用 CJK 正则切分「英文 ↔ 中文」，只保留英文片段；再清理括号中文注释、标点噪声，要求片段至少含两个连续英文字母。保证例句朗读时「只读英文、不读中文」。

### 4.4 翻页动画（`drawLeaf` + `turnPage`）

- `TURN_MS = 1150`（常规），连读时传入 `620` 加速。
- 缓动：`easeInOut`（前半 4p³，后半 1-(−2p+2)³/2）。
- 每帧用 SVG 绘制：纸面（`var(--card)`）、纸背（`--card-back2`）、投影、纤维纹理、前缘亮暗双线（厚度）。
- 旧内容随纸前缘被 `clip-path: inset(0 0 0 cut%)` 裁掉；新词从 `FOCUS_START = 0.42`（42%）处开始，用 smoothstep 从 `blur(7px)/opacity .25/scale 1.012` 聚焦到清晰。
- 层级：纸（z-index 9）> 旧内容（z-index 2）> 新词快照（z-index 0）。
- `turning` 锁防止连点重入；`prefers-reduced-motion` 时直接切换。

### 4.5 连读（`autoStep` / `speakAndWait`）

- `auto = { on, timer, token }`，`token` 自增用于中断校验（任何打断使旧 token 失效）。
- 用语音 `onend` 链式驱动：读单词 → 220ms 呼吸 → 读例句 → 翻页 → 下一词，到段末停止。
- 兜底：部分浏览器不触发 `onend`，按 `字数 × 78 / 语速 + 900ms` 估算时长强制推进。

### 4.6 静音机制

- `muted` 布尔 + `tempSound` 临时出声标记；`soundAllowed() = !muted || tempSound`。
- `?silent=1` / `?sound=1` URL 参数覆盖，否则读 `LS_MUTED`。
- 静音时点朗读按钮 = 临时出声一次；连点两下 = 打开声音。

## 5. 状态模型

全局状态变量（脚本顶部集中声明）：

| 变量 | 类型 | 含义 |
| --- | --- | --- |
| `WORDS` | `Array` | 全部词条（解析结果） |
| `list` | `Array` | 当前学习队列（受选段/分批过滤） |
| `i` / `stage` | `number` | 当前索引 / 三拍阶段（0/1/2） |
| `activeSeg` / `batchSize` | `string|null` / `number` | 选中日期段 / 分批大小 |
| `sourceName` / `counted` | `string` / `boolean` | 词表名 / 当前卡今日是否已计 |
| `muted` / `tempSound` | `boolean` | 静音 / 临时出声 |
| `auto` | `object` | 连读状态 `{on, timer, token}` |
| `turning` | `boolean` | 翻页动画锁 |
| `voicesReady` | `boolean` | 音色列表就绪标记 |

## 6. 数据持久化

全部 localStorage，8 个键（见 `PRD.md` §5.10）：`wordcards.source.v1 / pos.v1 / log.v1 / goal.v1 / theme.v1 / muted.v1 / voice.v1 / rate.v1`。

- `log.v1` 结构：`{ "2026-12-30": ["settled", ...] }`，词头按天去重。
- 所有读写均有 `try/catch` 兜底（隐私模式等导致 localStorage 不可用时降级为内存态）。

## 7. 性能分析

- **优点**：单文件无网络依赖，首屏即用；翻页用 `rAF` 单帧绘制，无定时器抖动。
- **潜在开销**：`drawLeaf` 每帧重建 SVG `innerHTML`（大量字符串拼接 + DOM 解析），高频下可能有 GC 压力；`render` 全量重建卡片 DOM。

## 8. 安全分析

- **数据**：无网络请求，词表与记录只存本机，无上传风险。
- **XSS 隐患**：`render()` 中词头/释义/例句用 `textContent` 写入（安全）；但翻页快照 `cardSnapshotHTML()` 用模板字符串 + `innerHTML` 插入 `w.head / w.meaning / w.extra`，若词表内容含恶意 HTML（如 `<img onerror>`）存在注入风险。因词表通常为本人本地文件，风险有限，但分享词表场景需修复（转义 HTML）。

## 9. 兼容性

- 依赖 Web Speech API 与系统音色，macOS（Siri 系音色）体验最佳；Windows/移动端音色列表差异大。
- 响应式覆盖桌面三栏与 ≤900px 单栏，最小字号 12px。
- `prefers-reduced-motion` 降级翻页动画。

## 10. 已知技术债

1. 单文件 1710 行，HTML/CSS/JS 混杂，可维护性差；
2. 状态以全局变量散落，缺乏集中管理与变更追踪；
3. `cardSnapshotHTML` 的 `innerHTML` 未做 HTML 转义（XSS 隐患）；
4. 解析器依赖正则，边界 case（多音标、嵌套标签）健壮性有限；
5. 翻页动画每帧重建 SVG `innerHTML`，性能有优化空间；
6. 无单元测试，回归依赖人工/Playwright 脚本（脚本已移出仓库）；
7. 文案硬编码中文，无国际化。

## 11. 未来优化建议

### 11.1 工程化（优先级高）

- **拆分文件**：将 HTML/CSS/JS 拆为 `index.html` + `styles.css` + `app.js`（或 ES modules），提升可维护性；
- **构建链**：引入轻量构建（如 esbuild）做压缩与校验，产出仍保持单文件交付；
- **单元测试**：将 `parseMarkdown`、`englishFragments`、`pickVoice`、`buildSegments` 等纯函数抽离，接入测试框架（如 Vitest），配合 CI。

### 11.2 安全（优先级高）

- 统一 HTML 输出走转义函数（`escapeHtml`），修复 `cardSnapshotHTML` 的 `innerHTML` 注入隐患；
- 所有用户数据写入一律用 `textContent` 或转义后模板。

### 11.3 状态管理

- 引入集中式状态对象 + 单一 `render()` 入口，或用轻量响应式（如基于 Proxy 的订阅），减少散落的 DOM 手动同步。

### 11.4 渲染性能

- 翻页 SVG 改为**预构建结构 + 只更新属性**（而非每帧 `innerHTML` 重建）；
- `render` 改用增量更新，避免每次翻页全量重建卡片。

### 11.5 解析器健壮性

- 从「正则堆叠」演进为「行级状态机」，显式处理音标/标签/续行/多词头等边界；
- 解析错误时给出可读的告警而非静默丢弃。

### 11.6 存储演进

- localStorage 容量（约 5MB）受限，大词表可迁移到 IndexedDB，并对词表做结构化存储（而非整段原文）。

### 11.7 可访问性 / 国际化

- 完善 ARIA 与键盘焦点管理；
- 文案抽取为 i18n 词典，支持中英切换。

### 11.8 能力扩展（对应 PRD §10 规划）

- SRS 记忆算法、多词表、导入导出、统计图表、PWA 等，需在状态模型与存储层预留扩展点（如引入 `deck/entry` 结构化 schema，替代当前「整段原文 + 内存解析」）。
