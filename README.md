# image-guide

把生图玩法存成下次能直接用的配方。先看样图选方向，再打开对应配方，换成自己的主题或照片。

## 精选案例

上传自己的旅行照或头像，试试这两组图生图配方。

### 把旅行照变成立体旅行书

[![把旅行照变成立体旅行书的原图和成品对照，左原图右成品](previews/travel-pop-up-book-comparison.webp)](references/travel-pop-up-book.md)

[查看配方](references/travel-pop-up-book.md) · [复制提示词](references/travel-pop-up-book.txt)

### 把头像变成博物馆里的陶瓷展品

[![把头像变成博物馆里的陶瓷展品的原图和成品对照，左原图右成品](previews/ceramic-museum-portrait-comparison.webp)](references/ceramic-museum-portrait.md)

[查看配方](references/ceramic-museum-portrait.md) · [复制提示词](references/ceramic-museum-portrait.txt)

## 手绘与内容配图

| [手绘知识插图](references/handdrawn-explainer.md) | [文章封面底图](references/editorial-cover.md) |
| --- | --- |
| [![手绘知识插图](previews/handdrawn-explainer.webp)](references/handdrawn-explainer.md) | [![文章封面底图](previews/editorial-cover.webp)](references/editorial-cover.md) |

| [三步流程信息图底图](references/visual-process.md) | [纸雕分层插画](references/paper-cut-scene.md) |
| --- | --- |
| [![三步流程信息图底图](previews/visual-process.webp)](references/visual-process.md) | [![纸雕分层插画](previews/paper-cut-scene.webp)](references/paper-cut-scene.md) |

## 人像与贴纸

| [人像换光](references/portrait-light.md) | [照片变陶土头像](references/clay-avatar.md) |
| --- | --- |
| [![人像换光](previews/portrait-light.webp)](references/portrait-light.md) | [![照片变陶土头像](previews/clay-avatar.webp)](references/clay-avatar.md) |

[![宠物静态贴纸](previews/pet-stickers.webp)](references/pet-stickers.md)

[宠物静态贴纸](references/pet-stickers.md)

## 商品与创意场景

| [商品主图](references/product-hero.md) | [饮品飞溅广告图](references/food-splash.md) |
| --- | --- |
| [![商品主图](previews/product-hero.webp)](references/product-hero.md) | [![饮品飞溅广告图](previews/food-splash.webp)](references/food-splash.md) |

[![微缩书店](previews/miniature-room.webp)](references/miniature-room.md)

[微缩书店](references/miniature-room.md)

## 旅行照片

| [旅行明信片](references/travel-postcard.md) | [移除背景路人](references/background-cleanup.md) |
| --- | --- |
| [![旅行明信片](previews/travel-postcard.webp)](references/travel-postcard.md) | [![移除背景路人](previews/background-cleanup.webp)](references/background-cleanup.md) |

旅行编辑共用一张[生成的旅行原图](previews/coastal-town-input.webp)，可以对照地标、构图和编辑范围。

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
