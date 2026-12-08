# image-guide

把生图玩法存成下次能直接用的配方。先看样图选方向，再打开对应配方，换成自己的主题或照片。

| 手绘知识插图 | 文章封面底图 |
| --- | --- |
| [![简笔小人把乱线团变成三个台阶](previews/handdrawn-explainer.webp)](references/handdrawn-explainer.md) | [![穿过深蓝色纸窗的橙红花朵，左侧留白](previews/editorial-cover.webp)](references/editorial-cover.md) |
| [把抽象概念画成一个动作](references/handdrawn-explainer.md) · 文生图 | [给标题留出干净的版面](references/editorial-cover.md) · 文生图 |

| 旅行明信片 | 移除背景路人 |
| --- | --- |
| [![丝网印刷风海边小镇旅行明信片](previews/travel-postcard.webp)](references/travel-postcard.md) | [![清理背景游客后的海边观景台](previews/background-cleanup.webp)](references/background-cleanup.md) |
| [保留地标，重画成复古印刷品](references/travel-postcard.md) · 图生图 | [只改干扰区域，保留照片构图](references/background-cleanup.md) · 图生图 |

两个图生图案例使用[同一张生成的旅行原图](previews/coastal-town-input.webp)，可以对照地标、构图和编辑范围。

## 日常怎么用

- **直接出图**。打开配方，复制提示词到你常用的工具。图生图先上传自己的照片。
- **交给 Codex**。在此仓库里工作时，让 Codex 读 [SKILL.md](SKILL.md)。如果想在其他项目中也调用它，可克隆为 Agent Skill。

```sh
mkdir -p ~/.agents/skills
git clone https://github.com/Basic-XYZ/image-guide.git ~/.agents/skills/image-guide
```

已克隆的用户可以用 `git -C ~/.agents/skills/image-guide pull --ff-only` 同步配方。安装后在新会话里可以说「用 $image-guide 把这张旅行照做成不带字的复古明信片」。

配方可以用于有相应能力的生图工具。样图使用 Sub2API Images 生成，运行需要自己的服务配置。配方里记录了所用模型、输入、提示词和验收点。

## 加入自己的玩法

用 [CONTRIBUTING.md](CONTRIBUTING.md) 记录一次值得复用的生成。以后遇到同类需求，就能从已经跑通的提示词开始。

## 来源

- 仓库组织参考 VaneAi888 的玩法合集。[vane-gpt-image-skills](https://github.com/VaneAi888/vane-gpt-image-skills)
- 手绘配方参考 yang0 的手绘提示词项目，并结合 TrendLight 的静态讲解画面方法重新写作。[yang0/handraw-style](https://github.com/yang0/handraw-style)
- 旅行玩法改编自 GlowPic 的场景玩法。封面配方借鉴官网内容制作中按发布位置预留文字区的做法。这里的提示词与样图为本仓库编写和生成。

本仓库以 [MIT License](LICENSE) 发布。
