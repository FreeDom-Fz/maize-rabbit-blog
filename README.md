<div align="center">

# 玉米兔仓库 · Maize Rabbit Depot

> *「把八竿子打不着的东西摆在一起，如果它居然好看了，那就是审美。」*

[![构建](https://img.shields.io/badge/构建-无需构建-3fb950?style=flat-square)](#本地打开)
[![依赖](https://img.shields.io/badge/依赖-零框架-ff6b35?style=flat-square)](#为什么只用一个-html-文件)
[![主体](https://img.shields.io/badge/index.html-66%20KB-B0693F?style=flat-square)](#目录结构)
[![主题](https://img.shields.io/badge/主题-日读%20%2F%20夜读-000000?style=flat-square)](#页面里的小机关)
[![Pages](https://img.shields.io/badge/GitHub%20Pages-在线-0969DA?style=flat-square&logo=githubpages&logoColor=white)](https://freedom-fz.github.io/maize-rabbit-blog/)

**一个童话风的单页个人博客：秋日森林封面、四篇文章、四个开源项目、一架能弹的钢琴，还有一堆碎碎念，全装进一个 `index.html`。**<br>
<sub>One file, one page, four colors. No build, no backend, hosted on GitHub Pages.</sub>

**[打开线上站点 →](https://freedom-fz.github.io/maize-rabbit-blog/)**

</div>

---

## 一句话说清它是什么

一个写给自己看的静态博客，堆了五样东西：文章、关于我、仓库项目、夜间花园、碎碎念。

不用装 Node，不用跑构建，不用配数据库。克隆下来双击 `index.html` 就能看，推上去 GitHub Pages 就上线。

## 分区直达

页面从上到下五段，线上站点每段都有自己的锚点，仓库里对应 `index.html` 的一个 `<section>`：

| 序号 | 分区 | 里面有什么 | 线上直达 |
| :--: | --- | --- | --- |
| — | 封面 | 秋日森林：太阳光晕、飘落的叶子、山脊剪影、三棵松树、一只小白兔 | [打开](https://freedom-fz.github.io/maize-rabbit-blog/#top) |
| 01 | 最新文章 | 四张文章卡片，笔记 / 随笔两类标签 | [打开](https://freedom-fz.github.io/maize-rabbit-blog/#blog) |
| 02 | 关于我 | 两段自述，右边一块「现在在做」的木牌 | [打开](https://freedom-fz.github.io/maize-rabbit-blog/#about) |
| 03 | 仓库项目 | 四个开源项目卡片，带技术栈标签和仓库链接 | [打开](https://freedom-fz.github.io/maize-rabbit-blog/#repos) |
| 04 | 夜间花园 | 仓鼠、书、长颈鹿、钢琴——四样和代码无关的私物 | [打开](https://freedom-fz.github.io/maize-rabbit-blog/#garden) |
| 05 | 碎碎念 | 三张手写便签 | [打开](https://freedom-fz.github.io/maize-rabbit-blog/#notes) |

> **文章正文还没落地。** 首页那四张卡片目前是 `#` 占位，点了不跳转。配套的 [Cat_Fox_junjun 个人博客](https://github.com/FreeDom-Fz/personal-blog) 已经准备好了 `Article/` 目录和一键生成索引的脚本，正文写完丢进去就能出页面——那个目录现在还是空的。

## 为什么只用一个 HTML 文件

写博客最大的摩擦不是写，是「写完还得跑一遍构建」。这里把这一层直接砍掉了：

- 结构、样式、脚本全在一个 `index.html` 里，没有 `package.json`、没有 `node_modules`、没有 CI 配置
- 所有图形都是手写 SVG：太阳、落叶、松树、仓鼠跑轮、长颈鹿、书、钢琴键，一个外链图片都没有
- 钢琴音色用浏览器自带 Web Audio 合成，不加载任何音频文件
- 除了 `<head>` 里一行字体 CSS，全页零外部请求；字体挂了就回退系统字体，版式不散

代价也写清楚：新增一篇文章＝手写一张 HTML 卡片，不是丢一个 `.md` 进去就完事。想改内容就得碰源码，这是单文件的税。

## 设计：四色硬边拼接

整站只用四个主色，色块之间硬切、不做渐变过渡，靠粗描边和纸感底色撑起童话调子。日读和夜读是两套值，同一套结构：

| 变量 | 色值 | 用在哪 |
| --- | --- | --- |
| `--cream` / `--paper` | `#FCF2DA` / `#FFF9E9` | 米白纸底，正文区块 |
| `--forest` | `#0F3B32` | 深林绿，深色区块与页脚 |
| `--pine` / `--moss` | `#1B5847` / `#4C8A6C` | 松绿与苔绿，第二层色块、山脊 |
| `--coral` | `#E4573A` | 珊瑚红，强调字与「兔」字 |
| `--marigold` | `#F5B93F` | 万寿菊黄，太阳、高亮标签 |
| `--chestnut` / `--nut` | `#B0693F` / `#A6552F` | 栗棕，第四块拼接色 |
| `--ink` | `#15251F` | 墨色，正文与描边 |

夜读模式把 `--cream` 压到 `#101C18`、`--ink` 翻成 `#F1E7CD`，再给标题换一套发光色，其余色块沿用量级——所以切主题时版面不会塌，只是换了天气。

## 页面里的小机关

| 位置 | 机关 | 怎么触发 |
| --- | --- | --- |
| 封面 | 太阳光晕、六片落叶、山脊、松树、排队走过的小动物 | 自动播放 |
| 全站 | 内容滚进视口才淡入上移（`IntersectionObserver`） | 往下滚 |
| 导航 | 日读 ☀ / 夜读 ☾ 切主题 | 点右上角按钮 |
| 夜间花园 · 仓鼠 | 跑轮一直在转，点它会翻个跟头 | 点击 |
| 夜间花园 · 书 | 鼠标移上去翻一页 | 悬停 |
| 夜间花园 · 长颈鹿 | 悬停低头吃叶子，点一下晃一晃 | 悬停 / 点击 |
| 夜间花园 · 钢琴 | 两个八度十六个白键加十个黑键，C / Am / F / G 和弦按钮，键盘 `q w e r t y u i o p a s d f g h` 直接弹，延音与声音可开关 | 点击 / 键盘 |
| 无障碍 | 系统开了「减少动态效果」就关掉动画；只有精确指针设备才挂鼠标跟随 | 跟随系统设置 |

## 目录结构

```
.
├── index.html     整站：结构 + 内联样式 + 内联脚本（66 KB）
├── README.md      这份说明
└── .nojekyll      告诉 GitHub Pages 别走 Jekyll
```

就三个文件。想找某一段，直接在 `index.html` 里搜 `<!-- ===` 分隔注释，五个分区都有各自的标题横幅。

## 本地打开

双击 `index.html` 即可，不需要服务器。想要个正经地址：

```bash
python -m http.server 8000
```

然后开 `http://localhost:8000`。

## 怎么改内容

| 想改什么 | 改哪里 |
| --- | --- |
| 文章卡片 | `#blog` 里四个 `<a class="post">`，把 `href="#"` 换成正文地址就是真链接 |
| 项目卡片 | `#repos` 里四个 `<article class="tile">`，标题、简介、标签、`查看仓库` 链接各占一行 |
| 关于我 / 现在在做 | `#about` 的两段 `<p>` 和右侧 `<aside class="plaque">` 列表 |
| 碎碎念 | `#notes` 里三块 `<div class="note">` |
| 配色 | `:root` 的 CSS 变量；夜读值在 `html[data-theme="night"]` 里 |
| 字体 | `<head>` 里那行 Google Fonts CSS，换成别的字体或直接删掉都行 |
| 钢琴音域 / 音色 | 键位上的 `data-f` 是频率，脚本里 `tone()` 的 `type` 和 `peak` 决定音色与音量 |

## 部署到 GitHub Pages

1. 推到 `main`
2. Settings → Pages → Source 选 `Deploy from a branch`，分支 `main`、目录 `/ (root)`
3. 等一分钟左右，站点地址是 `https://<用户名>.github.io/maize-rabbit-blog/`

> **`.nojekyll` 必须保留。** 少了它 GitHub 会拿 Jekyll 过一遍，下划线开头的文件和某些路径会被吞掉。
> 想换自定义域名，在根目录加 `CNAME` 写一行域名即可。

## 说明与边界

- 首页四张文章卡片链接是 `#` 占位，只做展示，点了不会跳转；正文尚未上传，计划放进 [personal-blog 的 `Article/`](https://github.com/FreeDom-Fz/personal-blog/tree/main/Article)。
- 没有评论、没有搜索、没有 RSS、没有分页。单文件换来的清爽，就是这些功能得自己加。
- 唯一的外链是字体 CSS。GitHub Pages 在国内访问时字体可能加载慢，但页面本身不受影响。

## 版权与声明

- 页面结构、SVG 图形与文字由作者 **周玄 / Cat_Fox_junjun** 手写。
- 站内提到的四个项目各自独立开源，授权协议以对应仓库为准：[寻烬工具箱](https://github.com/FreeDom-Fz/xunji-toolbox-flutter)（GPL-3.0）、[校园吸烟 AI 识别](https://github.com/FreeDom-Fz/Campus-Smoking-AI-Recognition-System)（AGPL-3.0）、[购件助手](https://github.com/FreeDom-Fz/goujian-assistant)（AGPL-3.0，已归档）、[树莓派农业监测](https://github.com/FreeDom-Fz/Raspberry-dome)（MIT）。

## License

本仓库暂未附 LICENSE 文件。页面代码与文案归作者所有；想借用其中某段 SVG 或版式，开个 issue 说一声就行。

---

<div align="center">

**还做过的东西**

[Cat_Fox_junjun 个人博客](https://github.com/FreeDom-Fz/personal-blog) · [寻烬工具箱](https://github.com/FreeDom-Fz/xunji-toolbox-flutter) · [校园吸烟 AI 识别](https://github.com/FreeDom-Fz/Campus-Smoking-AI-Recognition-System) · [购件助手](https://github.com/FreeDom-Fz/goujian-assistant) · [树莓派农业监测](https://github.com/FreeDom-Fz/Raspberry-dome) · [全部仓库](https://github.com/FreeDom-Fz?tab=repositories)

<sub>周玄 · 寻烬工作室 ｜ 玉米兔仓库 Maize Rabbit Depot ｜ since 2026</sub>

</div>
