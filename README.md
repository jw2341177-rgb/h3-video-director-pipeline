# h3-video-director-pipeline

中文名：**H3 AI 视频导演流水线**

一个面向 MiniMax H3 视频生产的交互式总控导演 Skill。它根据用户已有内容和任务类型提出专业方案，但把故事、声音、视觉资产、正式分镜和分镜图的决定权留给用户，再调度镜头连续性设计与官方 H3 Prompt 编写。

中文会话默认输出完整的简体中文生产脚本，不会再把下游 Skill 的英文结果原样扩散到故事、分镜和制作备注中。

## 它负责什么

```text
用户创意
→ 可选：一个最匹配的官方视频类型 Skill
→ 故事方向与完整故事确认
→ 说话声音策略确认（实际配音在后期）
→ 视觉方向与风格参考确认
→ 人物 / 产品 / 场景 / 道具锚定图生成与确认
→ 文字粗分镜
→ video-shot-continuity
→ 正式分镜确认
→ 逐镜分镜图提示词
→ 真实分镜图生成与确认
→ h3-prompt-writing
→ AI 视频生产分镜脚本
```

这套顺序刻意把两类内容分开：文字粗分镜前是视觉开发和资产锚定图；逐镜分镜图提示词必须等正式文字分镜锁定后再写。用户已经有明确批准的故事、资产或分镜时才跳过对应阶段；只问镜头衔接或只要 H3 Prompt 时，不启动完整流水线。

## 人工确认门

- 故事：先给方向和专业推荐，再由用户选择；完整故事确认前不生成资产图。
- 说话声音：模型可分析是否适合旁白/对白，但不能替用户决定。配音实际制作放在后期，策略与文案需在分镜定时前确认。
- 视觉开发：先确认风格参考，再生成关键人物/产品/场景锚定图；先做一张测试图，批准后再扩展。
- 正式分镜：文字粗分镜经 continuity 优化后必须确认，随后才能写分镜图提示词。
- 分镜图：提示词不等于图片；必须返回真实图像文件、预览、路径、链接或资产 ID，才可标记“已生成”。
- H3 Prompt：只有分镜图批准后才生成；后期配音不得被自动塞入 H3 原生声音。

详细定义见 [references/approval-gates.md](references/approval-gates.md)。

## 输出语言

- 用户明确指定语言时按用户要求输出；否则跟随当前对话主语言。
- 中文请求中，路线、故事、粗分镜、画面、动作、运镜、声音、台词/字幕、制作备注与风险提示都使用简体中文。
- H3 官方字段名、T2VA / I2VA / FL2VA / L2VA / Ref2VA、`<Picture 1>` 等参考标签和 Skill 名保持原样。
- `h3-prompt-writing` 若返回英文描述，总控在不改变字段、顺序、标签、时间与含义的前提下，将自然语言内容转换为简体中文。

## 它不负责什么

- 不内置产品广告、品牌宣传、3D、MV、纸艺、拼贴、手绘实拍或游戏开场的全部创作规则。
- 不复制镜头连续性规则。
- 不复制或改写 MiniMax H3 官方 Prompt 规范。
- 只适配最终自然语言，不改变官方字段结构和参考标签规则。
- 不直接生成视频，也不把路由选择冒充成媒体生成成功。

## 外部依赖

本仓库只记录依赖关系，不 vendoring 外部源码。

| 依赖 | 作用 | 必需性 | 当前环境核对 |
|---|---|---|---|
| `video-shot-continuity` | 连续性诊断、动作与镜头接口、生成方式建议 | 完整流水线必需 | 独立仓库 `G:\codex工作区\video-shot-continuity-skill`，核对提交 `6eb22d5f2ccf9bf00df3aad91cf18edeae61b917`；创建本项目时未修改 |
| `h3-prompt-writing` | T2VA / I2VA / FL2VA / L2VA / Ref2VA 官方提示词结构 | 完整流水线必需 | MiniMax 官方快照 `d21241f0a4b3acbb34c97dae47fa417b7065e438`，可移植，无外部 API 依赖 |
| 8 个官方视频类型 Skills | 可选的创意、故事与粗分镜策划层 | 可选 | 同一官方快照中均存在；当前版本标注为 MiniMax Hub 专用，通用 Codex 运行时不能声称已执行其 Hub 工具步骤 |

官方源快照保存在 `G:\codex工作区\H3官方SKILL梳理\official-source\skills`，只是开发时核对来源；运行时应通过 Skill 名称发现依赖，不应把这些本机绝对路径写进业务输出。

## 官方类型路由

默认只选择一个：

| 视频类型 | 首选官方 Skill |
|---|---|
| 产品广告 / 电商商品 / 产品发布 | `minimalist-product-ad-generator` |
| 品牌 / 企业 / App / 网站 / 店铺 / 项目宣传 | `brand-promo-video-generator` |
| 3D 动画剧情 | `3d-animation-short-generator` |
| 音乐 / MV / 歌词视频 | `music-video-subtitle-generator` |
| 纸艺定格科普 | `papercraft-stop-motion-explainer` |
| 纸拼贴解释视频 | `paper-collage-explainer-generator` |
| 真人实拍 + 手绘变形追逐 | `handdrawn-live-video-generator` |
| 双人合作游戏菜单 / 开场 | `co-op-game-intro-generator` |

没有精确匹配时不调用类型 Skill。详细边界见 [references/router.md](references/router.md)。

## 目录

```text
h3-video-director-pipeline/
├─ SKILL.md
├─ README.md
├─ references/
│  ├─ router.md
│  ├─ approval-gates.md
│  ├─ pipeline.md
│  └─ output-schema.md
└─ tests/
   ├─ routing-tests.md
   ├─ skip-stage-tests.md
   ├─ language-tests.md
   └─ approval-gate-tests.md
```

## 使用方式

```text
使用 $h3-video-director-pipeline，把“30 秒高端蓝牙耳机广告”整理为可以逐镜提交 H3 的生产分镜脚本。
```

路由器会先用用户语言公开路线和当前确认门，每轮只推进一个需要用户判断的阶段。最终每个镜头都关联已批准的资产图与真实分镜图，并包含 H3 生成方式、官方结构的单条 H3 视频提示词、原生声音方案、后期说话声音决策和制作备注。

## 维护

- MiniMax 新增或调整视频类型 Skill 时，只更新 `references/router.md` 及相应路由回归用例。
- H3 Prompt 格式变化时更新外部官方 `h3-prompt-writing` 依赖，不在本仓库复制新规则。
- continuity 接口变化时优先在本总控的交接字段中适配，不修改外部 Skill；确实无法适配时先说明问题。
