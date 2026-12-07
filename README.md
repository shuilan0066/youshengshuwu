# 有声小说书屋

一款 Windows 端的有声小说阅读 / 听书工具：拖入 TXT、EPUB 小说自动分章，支持软件内朗读，也可生成本地藏书网站后用 Edge「大声朗读」同步显示，还能生成手机 APP、有声 MP3 与字幕。

## 使用说明

配套图文教程提供两种阅读方式，内容相同，按习惯选一种即可。

### 方式一：在 GitHub 直接读（推荐）

| # | 教程 | 正文 |
| --- | --- | --- |
| 1 | 如何导入小说，生成自己的藏书 | [docs/01](docs/01-使用简介1.md) |
| 2 | 如何朗读 TXT 小说 | [docs/02](docs/02-使用简介2.md) |
| 3 | 如何将 TXT 小说生成本地藏书网站 | [docs/03](docs/03-使用简介3.md) |
| 4 | 一键搭建本地书库：生词标注 + 翻译 + 朗读 + AI 伴读 | [docs/04](docs/04-使用简介4.md) |
| 5 | 本地书籍一键生成手机 APP | [docs/05](docs/05-使用简介5.md) |
| 6 | 如何 AI 伴读？ | [docs/06](docs/06-使用简介6.md) |
| 7 | 如何搜索书中内容 | [docs/07](docs/07-使用简介7.md) |
| 8 | 如何将 TXT 小说生成有声 MP3 及对应字幕 | [docs/08](docs/08-使用简介8.md) |
| 9 | 多角色语音朗读 TXT 小说 | [docs/09](docs/09-使用简介9.md) |

### 方式二：在微信里读

1. [使用简介 1｜如何导入小说，生成自己的藏书](https://mp.weixin.qq.com/s?__biz=MzYzMTYyMTg0Mg==&mid=2247485484&idx=1&sn=1d3bbbf836c18071b20159445245fd67&scene=21#wechat_redirect)
2. [使用简介 2｜如何朗读 TXT 小说](https://mp.weixin.qq.com/s?__biz=MzYzMTYyMTg0Mg==&mid=2247485517&idx=1&sn=866babf021db6778074fd8ceb366b430&scene=21#wechat_redirect)
3. [使用简介 3｜如何将 TXT 小说生成自己的本地藏书网站](https://mp.weixin.qq.com/s?__biz=MzYzMTYyMTg0Mg==&mid=2247485543&idx=1&sn=9a5b7642c835deed9c08785e384cc647&scene=21#wechat_redirect)
4. [使用简介 4｜一键搭建本地书库：生词标注 + 翻译 + 朗读 + AI 伴读](https://mp.weixin.qq.com/s?__biz=MzYzMTYyMTg0Mg==&mid=2247485703&idx=1&sn=d0312083fa7ad3ee460481c203b6060b&scene=21#wechat_redirect)
5. [使用简介 5｜本地书籍一键生成手机 APP](https://mp.weixin.qq.com/s?__biz=MzYzMTYyMTg0Mg==&mid=2247485871&idx=1&sn=f93820e3fd13856d51dfdbd9e7e72d04&scene=21#wechat_redirect)
6. [使用简介 6｜如何 AI 伴读？](https://mp.weixin.qq.com/s?__biz=MzYzMTYyMTg0Mg==&mid=2247485882&idx=1&sn=8b3d46e5ea50a47f9206382f1d1ef7c4&scene=21#wechat_redirect)
7. [使用简介 7｜如何搜索书中内容](https://mp.weixin.qq.com/s?__biz=MzYzMTYyMTg0Mg==&mid=2247485892&idx=1&sn=9fb1e8c0dc5561cb0ca645e2d4edd772&scene=21#wechat_redirect)
8. [使用简介 8｜如何将 TXT 小说生成有声 MP3 及对应字幕](https://mp.weixin.qq.com/s?__biz=MzYzMTYyMTg0Mg==&mid=2247486114&idx=1&sn=3566a25621f412f1d1dc6f21ce738f4b&scene=21#wechat_redirect)
9. [使用简介 9｜多角色语音朗读 TXT 小说](https://mp.weixin.qq.com/s/o9zVKz-YLwVpCoM03N-fbA)

> 微信链接在电脑浏览器里打开常提示「环境异常」，复制到微信中打开即可。

更完整的汇总说明见 [使用说明.md](使用说明.md)。

## 快速开始

1. 下载并运行 `有声小说书屋.exe`
2. 把 TXT / EPUB 小说拖进软件，自动分章形成藏书
3. 点击小喇叭在软件内听书；或右键「生成本地网站」，用 Edge 打开后开启「大声朗读 / 同步显示」
4. 进阶：生词标注与翻译、AI 伴读、全文搜索、一键打包手机 APP、导出有声 MP3 + 字幕（支持多角色朗读）

## 目录

- `有声小说书屋.exe` — 主程序
- `control/` — 运行控制、APK 与 JRE 环境
- `HTML/` — 本地网页模板与前端资源
- `藏书库/` — 内置古典小说书库（XML 书目）
- `docs/` — 使用教程正文（Markdown + 配图），可直接在 GitHub 阅读
