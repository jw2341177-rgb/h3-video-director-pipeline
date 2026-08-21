# 官方视频类型 Skill 路由

仅当用户处于“只有创意”或“尚未锁定故事/表现方向”的阶段时读取本文件。完整故事、完整分镜、锁定分镜、单独衔接诊断和单独 H3 Prompt 请求均由 `pipeline.md` 的跳步规则优先处理。选中类型后读取 [official-method-contract.md](official-method-contract.md) 和唯一一张匹配卡；类型方法不能绕过外层确认门。

## 路由表

| 用户的主要任务 | 官方来源 Skill / 适配卡 | 正向识别信号 | 不要误用到 |
|---|---|---|---|
| 有形商品的高质感产品广告、电商商品视频、新品或单品发布 | [`minimalist-product-ad-generator`](official-methods/minimalist-product-ad-generator.md) | 商品图、包装、颜色或型号、卖点、产品质感、价格页、电商转化 | 企业形象、App/网站功能宣传、KOC 口播、复杂屏幕演示 |
| 品牌、企业、网站、App、店铺、项目或个人品牌宣传 | [`brand-promo-video-generator`](official-methods/brand-promo-video-generator.md) | 品牌事实、Logo、官网、界面截图、能力、案例、行动号召 | 只突出一个有形商品的极简产品广告；长篇剧情片 |
| 风格化 3D 角色剧情短片 | [`3d-animation-short-generator`](official-methods/3d-animation-short-generator.md) | 3D 角色、3D 动画故事、角色表演、连续剧情 | 真人写实、单独 3D 产品转台、一个孤立片段 |
| MV、音乐短片、歌词贴字或音乐情绪片 | [`music-video-subtitle-generator`](official-methods/music-video-subtitle-generator.md) | 歌曲、歌词、人声、节拍、空间字幕、音乐窗口 | 普通字幕烧录、无音乐主线的广告或剧情 |
| 纸艺、剪纸、纸雕、纸偶、立体书或微缩纸景科普 | [`papercraft-stop-motion-explainer`](official-methods/papercraft-stop-motion-explainer.md) | 科学/教育/知识主题、分层纸艺、纸偶、纸雕布景 | 普通 2D 卡通、仅用纸质纹理的拼贴 B-roll |
| 半调纸拼贴、照片剪贴、纸片组装式观点或知识解释 | [`paper-collage-explainer-generator`](official-methods/paper-collage-explainer-generator.md) | 口播句、观点、抽象概念、半调照片剪贴、纸片滑入弹入 | 纸偶微缩布景、复杂文字排版、真人口播广告 |
| 真人实拍空间中的粗糙发光手绘动画接触、变形与追逐 | [`handdrawn-live-video-generator`](official-methods/handdrawn-live-video-generator.md) | 真人手或真实物体、手绘发光实体、连续变形、慢半拍手持追拍 | 普通“真人 + 插画”混剪、多场景剧情、精致 3D CG |
| 双人合作游戏菜单、主界面或开场动画 | [`co-op-game-intro-generator`](official-methods/co-op-game-intro-generator.md) | PLAYER 1/2、双人角色卡、游戏标题、菜单 UI | 可玩游戏开发、普通无角色标题片、多人赛事宣传 |

## 决策顺序

1. **先看交付意图，再看表面风格。** “月饼广告”通常是产品广告；“猫偷吃月饼的 3D 故事”是 3D 动画，不因为出现产品而路由到广告。
2. **专用意图优先。** 明确的双人游戏菜单、MV、纸艺、拼贴或手绘实拍融合，优先于泛化的“品牌感”“高级感”。
3. **产品广告与品牌宣传按主角区分。** 主角是单个商品及其外观/卖点时选产品广告；主角是组织、品牌、App、网站、店铺或项目价值时选品牌宣传。
4. **默认只选一个。** 选择最能主导故事、视觉语法和粗分镜的 Skill，不要为了“全面”叠加多个。
5. **不确定就不选。** 真人办公室搞笑剧情、普通家庭故事、写实人物短剧等没有精确类型时，输出“未使用官方类型方法”。

## 混合风格例外

只有用户明确说要混合两个或更多官方类型时才允许组合。执行前说明：

- 哪个 Skill 主导叙事与分镜；
- 哪个 Skill 只提供次要视觉约束；
- 冲突时以哪个 Skill 为准。

不要因为一句“带一点某种质感”就调用第二个 Skill；可把它作为普通视觉要求交给主导 Skill。

## 使用模式与兼容性

- `h3-prompt-writing` 是可移植的官方 Markdown Skill，但必须在当前环境单独安装并真实可发现。
- 8 个官方类型 Skills 均声明依赖 MiniMax Hub。总控默认不假装直接调用，而是加载一张可移植方法适配卡。
- 匹配类型时，路线写作：

```text
本次选择：xxx 官方方法适配（未执行 MiniMax Hub 专用步骤）→ 故事确认 → 说话声音策略确认 → 类型专属资产图确认 → 文字粗分镜 → video-shot-continuity → 正式分镜确认 → 分镜图生成与确认 → h3-prompt-writing
```

适配卡必须实际改变故事提案、专属资产和粗分镜约束，并在最终交付列出所采用的方法。只有用户明确要求且运行时兼容时，才可转入官方原生 Skill；转入后不得同时声称总控仍在主持同一完整流程。

## 扩展新类型

MiniMax 增加新 Skill 时：

1. 核对官方名称、适用意图、负向边界、独有方法和运行时兼容性。
2. 新增一张精简方法适配卡，只保留会改变导演决策的规则。
3. 在路由表增加一行，并明确与现有相近类型的优先级。
4. 在 `tests/routing-tests.md` 增加正例、容易误路由的反例和至少一个“方法确实进入产物”的断言。
5. 不复制官方完整手册，不让新卡绕过外层确认门。
