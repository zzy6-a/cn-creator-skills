# 中文创作者 Skills 包 · cn-creator-skills

[![Stars](https://img.shields.io/github/stars/zzy6-a/cn-creator-skills?style=flat-square&color=2e7d32)](https://github.com/zzy6-a/cn-creator-skills/stargazers)
[![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](LICENSE)

给 AI Agent 装上中文内容创作的专业技能：抖音、小红书、B站、公众号四平台的选题、脚本、标题、评论区和数据复盘，一套打通。

英文圈已经有营销 Skills 包了，中文创作者的平台逻辑完全不同——抖音的 3 秒钩子、小红书的搜索收藏、B站的完播三连、公众号的转发金句。这个包把这些平台规则写成了 Agent 能直接执行的技能文件。

## 技能清单

| 技能 | 干什么 | 触发说法 |
|---|---|---|
| [topic-mining](skills/topic-mining/SKILL.md) | 选题挖掘，按爆款潜力÷成本排序 | 「帮我想选题」「没灵感了」 |
| [douyin-script](skills/douyin-script/SKILL.md) | 抖音脚本：钩子+口播+分镜表 | 「写个抖音脚本」 |
| [xiaohongshu-note](skills/xiaohongshu-note/SKILL.md) | 小红书笔记：搜索词标题+收藏型正文 | 「写篇小红书」 |
| [bilibili-video](skills/bilibili-video/SKILL.md) | B站策划：大纲+章节+三连设计 | 「策划个B站视频」 |
| [wechat-article](skills/wechat-article/SKILL.md) | 公众号文章：观点标题+转发金句 | 「写篇公众号」 |
| [title-cover](skills/title-cover/SKILL.md) | 标题封面生成+评分，四平台适配 | 「起个标题」 |
| [comment-ops](skills/comment-ops/SKILL.md) | 评论区运营：置顶/回复/争议处理 | 「评论区怎么回」 |
| [data-review](skills/data-review/SKILL.md) | 数据复盘：漏斗诊断+下一条改法 | 「数据不好，复盘一下」 |

## 安装

技能是标准的 `SKILL.md` 格式（YAML frontmatter + Markdown），兼容支持 Agent Skills 的工具。

```bash
git clone https://github.com/zzy6-a/cn-creator-skills.git

# Claude Code（个人技能目录）
cp -r cn-creator-skills/skills/* ~/.claude/skills/

# Codex
cp -r cn-creator-skills/skills/* ~/.codex/skills/
```

其他支持 SKILL.md 的 Agent（DeepSeek Harness、Cursor 等）把 `skills/` 下的文件夹复制到对应的技能目录即可。装好后直接对 Agent 说「帮我想几个选题」，它会自动匹配技能。

只想用单个技能也可以，只复制那一个文件夹。

## 设计原则

- **不编造**：没有真实案例和数据时，技能会要求你补充，而不是替你虚构
- **不标题党**：标题承诺必须在正文兑现
- **守红线**：广告法极限词、医疗金融免责、带货标注合作，每个技能都内置了检查
- **给判断不给废话**：输出带排序、评分和理由，不是一堆平铺的选项

## 参与

欢迎 PR 新技能（快手、视频号、知乎、播客……）或改进现有技能。提 PR 前请确保技能包含：触发条件、输出格式、红线三部分。

好用的话点个 ⭐ Star，是继续更新的动力。

## License

MIT
