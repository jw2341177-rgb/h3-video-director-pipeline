---
name: h3-video-director-pipeline
description: Route an AI video request to at most one matching MiniMax H3 video-type Skill, then coordinate story or rough-storyboard work, video-shot-continuity, and official h3-prompt-writing. Use for end-to-end H3 production storyboards and for deciding which stages to skip when the user already has a story, storyboard, locked shots, a continuity question, or only needs one H3 prompt.
metadata:
  short-description: H3 AI 视频导演流水线
---

# H3 AI 视频导演流水线

## 职责

本 Skill 只负责识别任务、选择路线、调度下游 Skill，并汇总为可逐镜生产的分镜脚本。不要复制或替代视频类型策划、镜头连续性或 H3 官方提示词规则。

## 开始执行

1. 先判断用户要的是完整视频流程、已有内容的后续处理，还是单点任务。不要重复询问用户已经提供的信息；信息不足时只补问会改变路线或生产结果的必要项。
2. 检查下游 Skill 是否在当前运行环境中可调用。完整流水线必须有 `video-shot-continuity` 和官方 `h3-prompt-writing`；缺失时说明依赖，不要假装已调用。
3. 正式执行前只用一行公开本次路线，例如：

```text
本次选择：minimalist-product-ad-generator → video-shot-continuity → h3-prompt-writing
```

无匹配类型时写：

```text
本次选择：无类型 Skill → video-shot-continuity → h3-prompt-writing
```

## 跳步优先级

按下列顺序判断，命中后不要启动更完整的流程：

1. 用户只问两个镜头为何接不上：只调用 `video-shot-continuity`。
2. 用户只要一个 H3 Prompt：只调用 `h3-prompt-writing`。
3. 用户明确说分镜已定稿且不允许修改：直接调用 `h3-prompt-writing`；发现连续性风险时只提示，不改结构。
4. 用户已有完整分镜：跳过类型 Skill，执行 `video-shot-continuity` → `h3-prompt-writing`。
5. 用户已有完整故事：保留原故事，仅在必要时拆成粗分镜，再执行 continuity → H3 Prompt。
6. 用户只有创意：判断是否需要一个类型 Skill，再形成故事和粗分镜，之后执行 continuity → H3 Prompt。

详细阶段、输入输出和失败处理见 [references/pipeline.md](references/pipeline.md)。

## 类型路由

- 只有创意或尚未锁定故事方向时，才读取 [references/router.md](references/router.md) 选择类型 Skill。
- 默认最多选择一个最匹配的官方类型 Skill。只有用户明确要求混合风格时才可组合，并简短说明组合原因与主导 Skill。
- 不精确匹配时宁愿选择“无类型 Skill”，直接完成故事或粗分镜；不要为了调用 Skill 而硬套类型。
- 类型 Skill 是可选层。某类型匹配但依赖或 MiniMax Hub 运行时不可用时，明确说明不可执行并回退到“无可执行类型 Skill”，不得声称已运行官方工作流。

## 下游边界

- 将故事或粗分镜交给现有 `video-shot-continuity`，由它决定开始状态、核心动作、结束状态、下一镜接口、方向、视线、产品位置、运镜与生成方式。不要在此复制连续性规则。
- 连续性锁定后再调用官方 `h3-prompt-writing`，由它选择 T2VA、I2VA、FL2VA、L2VA 或 Ref2VA 并应用当前官方结构。不要自行发明 H3 字段、标签或格式。
- 每个待生成 H3 片段应符合官方 Skill 支持的 4–15 秒范围。超出时在分镜锁定前拆分；若用户禁止修改，则只标明生产风险。
- H3 的画面、动作、镜头和声音必须保留在同一条可复制提示词中。输出中的“声音提示词”是声音设计摘要和核对项，不是第二个 H3 输入框。

## 最终交付

按 [references/output-schema.md](references/output-schema.md) 输出 `# AI 视频生产分镜脚本`。每镜必须能独立复制到 H3 生产，并在整片层面保留连续性锁定项、依赖实际调用记录和未解决风险。

## 禁止事项

- 不删除、重命名、改写或复制 `video-shot-continuity`。
- 不复制 MiniMax H3 官方 Skills 源码；只记录依赖名、兼容性和调用关系。
- 不把多个普通类型 Skill 同时塞进一个任务。
- 不重写用户已提供的完整故事，不修改用户明确锁定的分镜。
- 不把“选中了路线”表述成“已调用成功”，也不把 Hub 专用 Skill 表述成通用运行时可执行。
