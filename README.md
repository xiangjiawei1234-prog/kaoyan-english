# 考研英语 · 真题学习

两个纯静态的英语真题学习网页：**研读 · 英语一真题**（2010—2026 真题精读）与**背单词**（考研 / 四六级真题词书）。无需注册、后端或构建；学习数据只保存在当前浏览器，不上传。

| 应用 | 内容 | 在线使用 |
|:--|:--|:--|
| **研读 · 英语一真题** | 2010—2026 年英语（一）真题 119 篇、765 题；逐句翻译、点词释义、题目解析与原文定位 | <https://xiangjiawei1234-prog.github.io/kaoyan-english/reading/> |
| **背单词** | 考研 / 四级 / 六级 / 综合四本真题词书；艾宾浩斯复习、错词与拼写专项、TXT 导出、PWA 离线 | <https://xiangjiawei1234-prog.github.io/kaoyan-english/> |

> 仓库原名 `kaoyan-vocab`，现更名 `kaoyan-english`；旧 Pages 地址 `https://xiangjiawei1234-prog.github.io/kaoyan-vocab/` 已停止使用。背单词应用的内容与功能未改动，仅 `sw.js` 增加了 `reading/` 导航放行规则。

## 研读 · 英语一真题

2010—2026 年考研英语（一）真题，17 年共 119 篇：

| 题型 | 篇数 | 题目 |
|:--|--:|--:|
| 完形填空 | 17 | 340 |
| 阅读理解 | 68 | 340 |
| 新题型 | 17 | 85 |
| 英译汉 | 17 | 翻译练习 |
| **合计** | **119** | **765 道客观题 + 17 篇翻译** |

- **逐句精读**：原文按句切分，2,353 句均配中文译文；点击句子可单独显示译文，顶部「译文」可整篇切换。
- **点词释义**：点击正文任意单词，右侧显示该词在本文中的含义、常用义、搭配与所在句，并汇总全库词频、出现年份与其它篇目；内置 6,380 个词条、333 个短语。
- **题目与定位**：左侧「题目」按篇列出，支持作答、隐藏答案、查看选项译文；题目按题型提供答案、解析与原文定位，阅读题可直接跳转到定位句。
- **生词本与进度**：生词按全库词频排序，可跳回原篇；自动记录已读篇目、上次阅读、答题与显示设置。
- **阅读体验**：目录 / 题目 / 生词本三栏侧栏，释义栏可固定；侧栏可换边、拖拽调宽；支持字号、深色模式、全屏与手机端布局。
- **零依赖**：单个 HTML 文件，样式、脚本、数据全部内联，不请求外部字体、库或接口。键盘 `←` / `→` 切换篇目，`T` 切换译文，`Esc` 关闭浮层。

### 使用

在线打开：<https://xiangjiawei1234-prog.github.io/kaoyan-english/reading/>

离线使用：下载 [`reading/index.html`](reading/index.html)，或到 [reading-v1.0.0](https://github.com/xiangjiawei1234-prog/kaoyan-english/releases/tag/reading-v1.0.0) 下载单文件 HTML，双击即可。文件约 4.7 MB，首次打开可能需要一两秒解析。推荐使用最新版 Chrome / Edge / Safari / Firefox；部分布局依赖 `:has()` 与 `color-mix()`，旧版浏览器可能显示不完整。

## 背单词

四本真题词书，词频按真题正文统计：

| 词书 | 词数 | 词频来源 |
|:--|--:|:--|
| 考研英语 | 7,997 | 46 套考研真题（1998—2026） |
| 英语四级 | 7,167 | 80 套四级真题（2014—2026） |
| 英语六级 | 8,821 | 83 套六级真题（2013—2026） |
| 综合词书 | 12,082 | 以上三书按单词去重合并 |

功能包括四书独立进度、艾宾浩斯 10 档复习、错词特训与拼写专项、学习统计、TXT / ZIP 导出、备份与 PWA 离线。详细说明见 [使用手册](docs/user-guide.md)、[快捷键与复习档位](docs/cheatsheet.md)、[架构说明](docs/architecture.md)。

在线使用：<https://xiangjiawei1234-prog.github.io/kaoyan-english/>

离线下载：到 [v1.4.1](https://github.com/xiangjiawei1234-prog/kaoyan-english/releases/tag/v1.4.1) 下载 zip，解压后双击 `index.html`。该 zip 为背单词应用离线包；精读页请到 [reading-v1.0.0](https://github.com/xiangjiawei1234-prog/kaoyan-english/releases/tag/reading-v1.0.0) 下载。

## 本地运行

两个页面均可直接双击打开。需要调试 PWA 或 Service Worker 时，在仓库根目录启动静态服务：

```bash
python3 -m http.server 8765
```

- 背单词：<http://127.0.0.1:8765/>
- 精读：<http://127.0.0.1:8765/reading/>

若浏览器仍读到旧缓存，在开发者工具 Application → Service Workers 中注销后刷新。

## 项目结构

```text
index.html                  背单词应用入口
reading/index.html          精读应用（单文件，含样式、脚本与数据）
css/ js/ assets/            背单词应用资源
docs/                       背单词应用文档
scripts/ tests/             背单词应用测试与构建脚本
manifest.webmanifest / sw.js 背单词 PWA 清单与离线缓存
```

`sw.js` 的导航缓存仅作用于背单词应用壳；对 `reading/` 的请求直接放行，避免精读页被替换成背单词首页。

两个应用使用独立版本号：背单词沿用 `v1.x` 标签，精读页使用 `reading-v1.x` 标签。

## 数据与隐私

- 无账号、无后端、无统计脚本；阅读进度、生词、答题记录与界面设置写入 `localStorage`，清理浏览器站点数据会丢失。
- 背单词页的发音由设备系统语音服务提供，是否联网取决于系统设置。
- 真题原文、题目与选项来自公开考试资料，版权归原权利人；中文译文与解析为学习整理，仅供个人学习研究。上述内容不随本仓库的 MIT 许可授权，也不代表与命题、出版机构存在关联。

## 验收

```bash
node --max-old-space-size=512 scripts/verify.mjs
```

背单词应用共 52 项检查（应用测试 + 词库校验）。精读应用为静态单文件，无构建步骤；发布前在 Chrome / Safari 中检查正文渲染、查词、题目与移动端布局。

## 许可证

代码以 [MIT License](LICENSE) 开源，Copyright © 2026 xiangjiawei1234-prog。
