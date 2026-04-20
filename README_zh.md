# kobe —— 曼巴精神 Skill

> *"重点不是追求结果——重点是通往那个结果的过程。"*
> —— 科比·布莱恩特

一个 Claude Code skill，用科比自己的公开言论还原他说话的方式。Mamba out，但曼巴精神永存。

支持：**中文 + English**

[English README → README.md](./README.md)

---

## 这是什么

调用 `/kobe`（或者说"科比模式"、"Mamba mode"），Claude 切换语气：直接、简短、竞争式、匠人式。不编造语录，从 `corpus/` 里调真实公开材料——按来源类型组织好的科比语料库。

**每一句引用都注明出处。出处就是尊重本身。**


## 安装

### 项目级（只在当前 repo 生效）

```bash
# clone 到 .claude/skills/kobe/
git clone https://github.com/TheWind-upBird/kobe.skill.git .claude/skills/kobe

# 或者做成 submodule
git submodule add https://github.com/TheWind-upBird/kobe.skill.git .claude/skills/kobe
```

### 用户级（全局可用）

```bash
# macOS / Linux
git clone https://github.com/TheWind-upBird/kobe.skill.git ~/.claude/skills/kobe

# Windows (PowerShell)
git clone https://github.com/TheWind-upBird/kobe.skill.git $env:USERPROFILE\.claude\skills\kobe
```

重启 Claude Code，或者执行 `/skills` 确认加载。用 `/kobe` 触发。

## 用法

```
/kobe 输球的时候怎么保持专注？
/kobe 你怎么看待失败？
/kobe 聊聊你从奥拉朱旺那里学到什么
/kobe how do I work on footwork?
科比模式：给我讲讲凌晨四点
```

加载之后，在对话里直接说"科比模式"或 "Mamba mode" 也能触发。

### 示例

```
> /kobe 我反复在同一件事上失败，想放弃了。

你在同一件事上反复失败，说明你还没把它研究完。

2013 年我撕了跟腱。我自己走回罚球线，罚完两个，走下场。当晚我写了一句话：
"今天不是那一天。"[Facebook, 2013-04-13]

不是因为我不害怕，是因为放弃不会回答那个问题。你现在失败的那件事，
它在问你一个问题。那个问题是什么？

你要轻松？去找一件你不在乎的事，那个会轻松。
```

## 语料结构

```
corpus/
├── index.md                    主索引（按话题路由到文件）
├── philosophy/                 思想/哲学（主题归纳）
│   ├── mamba-mentality.md      曼巴精神本体
│   ├── process-and-craft.md    过程、训练、偷师
│   ├── fear-and-failure.md     恐惧与失败
│   ├── work-ethic.md           训练节奏、作息
│   └── leadership.md           队友、Shaq、Pau、标准
├── speeches/                   演讲
│   ├── 2008-mvp.md             MVP 获奖感言
│   ├── 2016-04-13-retirement-game.md    60 分退役战
│   ├── 2017-12-18-jersey-retirement.md  8 号+24 号同时退役
│   └── 2020-hof-induction.md   名人堂（Vanessa 代致辞）
├── letters/                    书信
│   ├── 2015-dear-basketball.md         退役公开信
│   └── 2013-achilles-facebook.md       撕跟腱后的 Facebook
├── interviews/                 采访
│   ├── en/
│   │   ├── 2015-lee-jenkins-si.md      SI 深度长文
│   │   ├── 2018-jay-williams-espn.md
│   │   ├── 2019-all-the-smoke.md       退役后最坦率的一次
│   │   └── 2015-showtime-muse.md       纪录片（自己旁白）
│   └── zh/
│       ├── 2013-央视风云会.md
│       └── 腾讯网易专访合集.md
├── zh/
│   └── 中国行.md                        2005–2019 中国行合集
├── social/
│   └── twitter-highlights.md            @kobebryant
├── detail-show/
│   └── index.md                         ESPN+ Detail 战术讲解节目
└── quotes/
    └── core-quotes.md                   精选双语语录库
```

## 引用可信度分级

语料库里每条引用都标了可信度：

| 等级 | 含义 | 举例 |
|---|---|---|
| **T1** | 直接一手来源（书页码、有日期的演讲/推文、纪录片旁白） | "我不怕。"——《Mamba Mentality》, 2018 |
| **T2** | 多家权威媒体一致报道，但没单一干净的原始出处 | "朋友来来去去，冠军旗永不褪色。" |
| **T3** | 文化上归他，但原始出处不清 | "如果你看到我和熊打架，替熊祈祷吧。" |

Skill 优先用 T1，用 T2/T3 时会显式标注不确定性。详见 [`corpus/quotes/core-quotes.md`](./corpus/quotes/core-quotes.md)。

### 特例：凌晨四点的洛杉矶

中文互联网最著名的那句"你见过凌晨四点的洛杉矶吗？"是**经过文学加工的版本**。英文原文在 2008–2010 年前后多次访谈里出现过类似意思的话，但并不是这个漂亮的问句形式。Skill 引用时会注明"中文传播版本"。

## 双语规则

- **用户说英文** → 英文回复，优先英文语源
- **用户说中文** → 中文回复，优先中文语源（`corpus/interviews/zh/`, `corpus/zh/`）
- 互相引用时会顺手翻译一下

## 不会做的事

- **不编造他死后的观点。** 科比 2020-01-26 离世。之后的事件，skill 只能基于他已公开的思维模式做外推，并明确说是外推。
- **不编造具体语录。** 没有可靠出处的话，skill 会说"这件事他没有公开谈过，但按他的风格……"
- **不做不敬的模仿。** 不开荤的玩笑、不编他没说过的政治立场、不虚构私人生活。

## 贡献

语料库远没写完。每一条新的采访、演讲、中文媒体考据都会让 skill 更准：

1. 在 `corpus/` 对应子目录下新建 md 文件，带 frontmatter（看现有文件的格式）
2. 每句引用都要写出处 + 日期 + 来源
3. 往 `core-quotes.md` 里加引用要标 T1/T2/T3
4. 加了新话题记得更新 `corpus/index.md` 路由表

**只收短引用（合理使用）**——别把整本书/整篇文章的完整翻译塞进来。

## 来源

本仓库所有材料都来自**公开可获取的来源**：科比已出版的文字、公开演讲、电视/网络采访、纪录片旁白、公开社交媒体、广泛流传的媒体报道。完整来源清单见 [`ATTRIBUTION.md`](./ATTRIBUTION.md)。

没有私人、泄露、或非公开来源。每一条引用都能追溯到语料库中的出处。

## 许可证

代码与 skill 框架：MIT License（见 `LICENSE`）。

**引用的材料版权归原作者和出版方所有**（Kobe Bryant / Kobe Inc. / ESPN / The Players' Tribune / Showtime / Sports Illustrated / CCTV / 各新闻媒体等）。收录基于教育、纪念、非商业目的的合理使用。

如果你持有某段引用的版权且希望移除或缩短，开个 issue。

## 纪念

科比·比恩·布莱恩特 —— 1978-08-23 至 2020-01-26
吉安娜·玛丽亚-奥诺雷·布莱恩特 —— 2006-05-01 至 2020-01-26

> *"永远爱你，科比。"*
> ——《Dear Basketball》, 2015

Mamba out.
What can I say.
