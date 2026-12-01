# xm-platform-titles

中文内容平台的标题生成 Skill。把选题、场景、已拍素材或现成标题，按平台的**推荐池 / 搜索池 / 同城与人群池**分池出稿。覆盖抖音、小红书、哔哩哔哩、今日头条、微信公众号。

写它是因为市面上能拿到的标题工具基本都出自英文语境——结构公式是英文语序，心理触发器停在"身份跃迁""时间承诺"，还明确要求语气极化、夸张。这套东西搬进国内平台，撞的是两类硬墙：标题党判定，和绝对化用语的法律风险。

## 它和通用标题生成器差在哪

| 通用标题器 | 本项目 |
| --- | --- |
| 一次铺 30 条，靠数量取胜 | 默认 7 条，按池位分配：推荐 3、搜索 3、同城/人群 1 |
| 心理触发器（身份跃迁、内幕感） | 投放触发条件（关键词前置、反差、可验证数字、动作可视化） |
| 语气要求"极化、夸张" | 合规红线表，绝对化用语与夸大承诺逐条给改法 |
| 通用爆款库当参考 | 只认该账号自己的历史标题，外加本地词公式 |

## 目录

```
xm-platform-titles/
├── SKILL.md                       # 三个池子的判断、六步工作流、八项自查
└── references/
    ├── platforms.md               # 五平台字数与语气对照 + 四种内容形态的差异
    ├── formulas.md                # 12 个中文公式、触发器映射、正反例
    ├── compliance.md              # 八类红线与改法
    └── account-library.md         # 标题库建法、本地词公式、A/B 方法
```

## 安装

把 `xm-platform-titles/` 整个目录放进你的 skills 目录，例如：

```
<你的 agent 工作区>/workspace/.user_skills/xm-platform-titles/
```

目录名与 `SKILL.md` 里的 `name` 必须一致，否则加载时读到的是旧名。

## 使用

不需要命令，正常说一句需求就会触发：

> 抖音，拍的是超市里拿起两盒牛奶对比日期

最少给三样：**一个能拍出来的动作**、**发在哪个平台**、**谁在看**。人群不知道就别给，它会用中性身份词，不会替你编年龄和身材标签。

默认输出 7 条，每条标主攻池、所用钩子、一句投放理由。只要一条就说"只要一条"，它不会凑数。

三条可选增强：

- 说清平台（不说它会先问，不猜）
- 给出城市（说了才出本地词标题，不说就不带地名）
- 给出后台数据（爆款标题、推荐量），它才会复用已验证句式

## 设计上的三个取舍

1. **一稿一池。** 一条标题同时想吃推荐、搜索、同城，结果三个都不成立。
2. **形容词换细节。** "很新鲜"没有信息量，"盒底那行日期是后印的"才是。
3. **不假设用户信息。** 城市、年龄、账号历史，只在明确给出时才用。编错地名会把内容推给错的人，比不带地名伤得更重。

## 许可

MIT，见 [LICENSE](LICENSE)。拿去改、拿去商用都行，保留版权声明即可。

## 问题与反馈

[![x@planxyou](https://x.com/planxyou/photo)](https://x.com/planxyou)

## English summary

A title generator for Chinese content platforms (Douyin, Xiaohongshu, Bilibili, Toutiao, WeChat Official Accounts). Unlike generic YouTube-style title tools, it assigns each title to one traffic pool — recommendation, search, or local — and ships a compliance checklist instead of "be polarizing and hyperbolic" instructions.
