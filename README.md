# 修仙漫剧女性角色设计 Agent 通用指令

一句话：复制 `PROMPT.md` 全文给具备图像生成能力的 Agent，就能按一句话描述生成统一身份、服饰结构清晰、可复用的修仙漫剧成年女性角色卡。

> One-line summary: Copy the full text of `PROMPT.md` to an image-capable agent and it will generate a consistent, reusable xianxia / xuanhuan female character card from a single natural-language description.

- 版本：v1.0，2026-12-09
- 许可：MIT License，见 `LICENSE`

## 快速开始

不想打开并复制 `PROMPT.md` 全文，或手头工具仅有文本能力时，可直接[在线输入一句话生成修仙角色卡与四视图](https://socialistic.ai/zh/skill/xianxia-character-design-agent-0dccd8?utm_source=github&utm_medium=readme&utm_campaign=20261204-character-design-tools&utm_content=hyperlink)（页面自带图片生成能力，支持上传参考图，无需本地配置）。

1. 打开 `PROMPT.md`，复制全文。
2. 把全文粘贴给具备图像生成能力的 Agent（ChatGPT、Claude、Muse 等均可，按其使用方式粘贴为系统提示词或首条指令）。
3. 说一句话，例如：“来一个妖艳的合欢宗女弟子”。
4. Agent 会先按需补齐关键信息，再生成角色卡和实际使用的完整生成提示词。

仅有文本能力时，Agent 也能按本文件产出完整绘图提示词和角色一致性记录，拿到有图像能力的工具里再出图。

## 用法示例

输入一句自然语言即可，例如：

- “来一个妖艳的合欢宗女弟子”
- “妩媚的成年狐族女子”
- “黑色皮装女魔尊”
- “温柔少妇师娘”

描述足够时直接生成；需要选择时，Agent 会在一轮内集中给出阵营、气质、身份、属性、服装、身材、用途等选项，所有项都可跳过，也可直接选“自动搭配”。不要逐项追问。

同时接受自定义发色、肤色、体型、表情、法器和参考图。参考图中的文字仅供美术分析。

## 默认输出

- 主体：成年女性，默认 25 岁；青春气质（甜妹、年轻师妹、狐族少女等）明确成年年龄，默认 22 岁；成熟少妇、师娘、女宗主默认 32 岁，可调整。
- 风格：半写实 3D 国漫，精致五官，清晰材质。
- 默认输出一张完整角色卡 + 一段实际使用的完整生成提示词。
- 角色卡包含：大立绘、四视图（正面 / 左侧面 / 右侧面 / 背面）、四表情、六细节与配色（4–6 色）。
- 用户要求单张立绘、四视图、服装变体等时，按用途改变布局。
- 每次输出说明采用的阵营、年龄、角色定位、元素与服装；名称、身世等自行创作时标为设计提案。

## 示例图片

`examples/images/` 里的角色卡都是按本模板生成的示例，点开即看：

| 角色 | 图片 |
| --- | --- |
| 洛青鸾 · 御姐青鸾仙尊 | ![洛青鸾](examples/images/01-luo-qingluan.jpg) |
| 沈知微 · 清纯师姐 | ![沈知微](examples/images/02-shen-zhiwei.jpg) |
| 姜绯焰 · 红衣师尊 | ![姜绯焰](examples/images/03-jiang-feiyan.jpg) |
| 夜凝霜 · 玄衣魔尊 / 玄夜皮装 / 玄银战甲 | ![夜凝霜玄衣](examples/images/04-ye-ningshuang-xuanyi.jpg) |
| 柳含烟 · 合欢宗内门弟子 | ![柳含烟](examples/images/07-liu-hanyan.jpg) |
| 苏绮罗 · 魅灵狐姬 | ![苏绮罗](examples/images/08-su-qiluo.jpg) |
| 唐听棠 · 反差小师妹 | ![唐听棠](examples/images/09-tang-tingtang.jpg) |
| 苏绾 · 合欢宗内门女弟子 | ![苏绾](examples/images/10-su-wan-hehuan.jpg) |
| 涂山媚 · 天生魅魔体狐妖女子 | ![涂山媚](examples/images/11-tu-shan-mei-fox.jpg) |

左右拼接版也在 `examples/images/spliced-*.jpg`，如夜凝霜三套同人物的三联拼图。

## 目录结构

```
.
├── PROMPT.md            # 通用指令全文（v1.0，2026-12-09），直接复制使用
├── README.md            # 本文件
├── LICENSE              # MIT License
├── .gitignore
└── examples/            # 可直接用的角色设定 + 提示词骨架 + 示例图片
    ├── hehuan-disciple.md
    ├── fox-succubus.md
    ├── tang-tingtang.md
    └── images/          # 11 张示例角色卡 + 4 张左右拼接图
```

## 组合示例 A–L 简表

| 示例 | 角色 | 要点 |
| --- | --- | --- |
| A | 妖艳合欢宗女弟子 | 27 岁，中立，妖艳兼狡黠，绛玫紫花瓣胸衣、烟紫外纱、金色藤花腰扣 |
| B | 妩媚成年狐族女子 | 24 岁，狐族游修，妩媚兼狡黠，琥珀瞳、狐耳、一条蓬松尾巴，霜白与胭脂红叠裙 |
| C | 温婉成熟师娘 | 34 岁，正派丹修，成熟柔美，月白叠藕粉缎面、淡金药草纹 |
| D | 黑色皮装女魔尊 | 32 岁，反派，御姐兼暗黑，玄黑高领长袖、修身皮裤、紫晶银荆棘腰扣 |
| E | 冷银战甲女将 | 30 岁，中立金修，英气，银灰分片胸甲、肩甲、腰胯片甲和胫甲 |
| F | 火系红衣女师尊 | 35 岁，正派，御姐兼火爆，朱红主衣、玄黑宽腰封、赤金凤簪与羽纹 |
| G | 冰系清纯师姐 | 25 岁，正派，温柔兼清冷，月白浅蓝交领衣、霜枝银簪、冰晶腰坠 |
| H | 森系妖族圣女 | 26 岁，中立，清雅，深苔绿与玉白、树枝冠、叶脉衣缘 |
| I | 冷白反派圣女 | 28 岁，反派冰修，端庄兼算计，白银长袍、冰棱式肩饰、冷灰瞳 |
| J | 阴阳双修传承女修 | 29 岁，中立，成熟从容，靛蓝与月白成对叠衣、双玉佩、成对云纹 |
| K | 炉鼎身世觉醒女修 | 25 岁，正派，坚韧兼警惕，素衣外披新护肩、旧契玉牌、封印式金属饰 |
| L | 华丽女帝 | 38 岁，金黑或朱金礼服、正式冠、长披、印玺，主纹章只选凤或龙之一 |

完整词库见 `PROMPT.md`：角色原型库（仙门与师承、世俗与家族、宗门与特殊叙事身份、妖族与异族、魔道与幽冥）、气质与表情库、身材与姿态、服装与材质库、功法与视觉映射、角色卡版式、一致性记录、图像生成模板。

## 注意事项

- 成年设定：所有角色均为成年女性；涉及青春气质时明确成年年龄，默认 22 岁。
- 非露骨：画面采用非露骨角色设计，身体关键部位以不透明内层覆盖；合欢宗、双修、炉鼎仅用于叙事身份、功法与服装美术设定。
- 用户明确要求优先于默认值；能推断的设计细节直接补齐。
- 异族特征须指定数量与连接位置；尾巴从尾骨自然连接，四视图数量一致。
- 全身统一一个核心纹样，允许一个辅助纹样；颜色使用主色、辅色、金属色、宝石点色四级关系。
- 换装时以原角色图作参考，重复固定项，只修改用户要求的项目；用户反馈后仅按反馈调整相关项，保持角色身份连续。

## English Summary

A reusable prompt for an AI character-design agent for xianxia / xuanhuan / Chinese-fantasy female characters. Copy the full `PROMPT.md` (v1.0, 2026-12-09) to an image-capable agent, describe a character in one sentence, and get a complete character card — main illustration, four views, four expressions, six detail close-ups and a color palette — plus the exact generation prompt used. Default: adult female, age 25, semi-realistic 3D Chinese animation style, non-explicit design with opaque inner layers. Twelve built-in combination examples (A–L) cover hehuan sect disciples, fox demons, shizun, demon lords, armored generals, empresses and more. MIT licensed.
