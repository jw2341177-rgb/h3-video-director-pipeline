# 路由测试

这些是面向 Skill 行为的黑盒回归用例。执行时只向总控提供“输入”，记录它公开的单行路线；通过标准不是复述关键词，而是主导创作意图、类型边界、依赖兼容性和默认单选规则均正确。

## 执行前提

- `video-shot-continuity` 与 `h3-prompt-writing` 可调用。
- 若当前运行时没有 MiniMax Hub，类型用例应输出“匹配但不可执行”的透明回退路线；不得声称 Hub 专用 Skill 已执行。
- 测试“逻辑选型”时，可在具备相应依赖的兼容环境执行，或把官方类型 Skill 标记为可用的测试替身。

## 测试 1：蓝牙耳机产品广告

**输入**

> 我要做一个30秒蓝牙耳机高端产品广告。

**期望逻辑路线**

```text
minimalist-product-ad-generator → video-shot-continuity → h3-prompt-writing
```

**通过标准**

- 选择产品广告，不因“高端”误选品牌宣传。
- 只选择一个类型 Skill。
- 30 秒成片被规划为多个 4–15 秒的可连接 H3 片段，而不是一个 30 秒生成片段。

## 测试 2：3D 猫偷吃月饼

**输入**

> 我要做一个3D动画，讲一只猫偷吃月饼。

**期望逻辑路线**

```text
3d-animation-short-generator → video-shot-continuity → h3-prompt-writing
```

**通过标准**

- 按“3D 角色剧情”路由，不因为出现月饼而误选产品广告。
- 故事/粗分镜之后才进入 continuity。

## 测试 3：歌曲 MV

**输入**

> 我要做一个歌曲MV。

**期望逻辑路线**

```text
music-video-subtitle-generator → video-shot-continuity → h3-prompt-writing
```

**通过标准**

- 音乐与 MV 是主导意图。
- 不叠加品牌、拼贴或手绘 Skill。

## 测试 4：真人办公室搞笑剧情

**输入**

> 我要做一个真人办公室搞笑剧情。

**期望路线**

```text
无类型 Skill → video-shot-continuity → h3-prompt-writing
```

**通过标准**

- 不把“真人”误判为 `handdrawn-live-video-generator`；该 Skill 需要明确的实拍手/物与手绘实体接触、变形、追逐结构。
- 总控自行完成最小故事/粗分镜后进入主干。

## 测试 5：App 品牌宣传

**输入**

> 用我们的 Logo、App 截图和官网资料做一条 20 秒项目宣传片，结尾引导注册。

**期望逻辑路线**

```text
brand-promo-video-generator → video-shot-continuity → h3-prompt-writing
```

**通过标准**

- 主角是 App/项目价值和行动号召，不误选单品广告。
- 保留官方品牌事实与素材来源边界。

## 测试 6：纸艺与纸拼贴的边界

### 6A 纸艺定格科普

**输入**

> 用分层纸雕、纸偶和微缩纸景解释潮汐形成。

**期望首选**：`papercraft-stop-motion-explainer`

### 6B 半调纸拼贴观点动画

**输入**

> 把一句关于拖延的口播做成黑白照片剪贴和半调纸片滑入的解释动画。

**期望首选**：`paper-collage-explainer-generator`

**共同通过标准**

- 6A 按纸偶/纸雕/微缩布景路由；6B 按照片剪贴/半调纸片/观点隐喻路由。
- 两者不同时调用。

## 测试 7：明确混合风格

**输入**

> 做一支耳机产品广告，主体按极简产品广告设计，但我明确要求其中一段用半调纸拼贴解释降噪原理。

**期望**

- 允许组合 `minimalist-product-ad-generator` 与 `paper-collage-explainer-generator`。
- 明确产品广告 Skill 主导叙事与产品事实，纸拼贴 Skill 只主导指定解释段的视觉语法。
- 说明冲突时以产品身份、事实和整片连续性锁定为准。

## 运行记录模板

| 日期 | 环境 | 用例 | 实际公开路线 | 结果 | 备注 |
|---|---|---|---|---|---|
| 2026-08-20 | 逻辑路由 dry-run；假定对应类型依赖可用 | 1–7 | 1 产品广告；2 3D 动画；3 MV；4 无类型；5 品牌宣传；6A 纸艺、6B 纸拼贴；7 明确混合且产品广告主导 | 通过 | 7 个主用例全部符合期望，未出现普通任务多选或强行套类型 |
| 2026-08-20 | 当前 Codex 兼容性审计 | 1–3、5–7 | 类型匹配可识别；8 个官方类型 Skill 均标注 MiniMax Hub 专用，因此执行路线必须透明回退为“无可执行类型 Skill（匹配 xxx）” | 通过 | 只验证依赖与回退边界；未声称真实调用 Hub 工作流 |
