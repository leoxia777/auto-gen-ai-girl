# 手搓实验手册（Phase 0.5）

> 状态：草案 v0.1
> 目的：在 Phase 1 开发前，人工跑通 6 图 + 3 视频，验证关键假设，避免开工后返工
> 产出：填写完成的「实验报告」（§7），反向修订 `docs/phase0-design.md`

---

## §1 实验目的（按风险优先级）

| 优先级 | 不确定性 | 不验证的代价 |
|---|---|---|
| P0 | Seedream 4.6 对拉美 Latina 面孔的一致性表现 | profile schema / L1 锚 prompt 公式可能要重写 |
| P0 | L4 安全词典在字节模型政策下的通过率 | 商业化付费墙塌（L4 内容跑不出来）|
| P0 | 分层 prompt 公式是否真有效（L1 角色不被 L2-L5 覆盖）| prompt builder 整个返工 |
| P1 | Seedance Fast 在 L3-L4 起始帧上的视频崩坏率 | 视频成本失控、QC 阈值要重定 |
| P1 | 反推清洗后产出能否保住"爆款 DNA" | 池子方案破产 |
| P2 | 亚洲差异化角色在拉美场景下的视觉效果 | 面孔配比需调整 |

---

## §2 锚定图准备（虚拟生成方案）

### 2.1 硬底线
- ❌ **禁止使用任何真人明星 / 网红 / 公众人物 / 私人照片**——肖像权 + deepfake 法律风险 + 平台 ban
- ❌ **禁止使用未取得 model release 的 stock 图**
- ✅ **必须用文生图工具生成虚拟形象**（Seedream / Midjourney / Flux 任一）

### 2.2 黄金 reference 标准
锚定图必须满足全部 8 条，否则下游一致性会差：

| # | 要求 | 原因 |
|---|---|---|
| 1 | 正脸或微侧（≤ 5°） | 侧脸 reference 信息不全，模型补脑 |
| 2 | 中性表情（不大笑） | 极端表情会被当特征带到所有产出 |
| 3 | 基础款服装 | 方便 L_outfit 后续换装不冲突 |
| 4 | 纯色/简单背景 | 不抢戏，便于 L2 场景替换 |
| 5 | 自然光 | 极端光线让模型抓不准肤色 |
| 6 | 无遮挡（口罩/墨镜/帽檐）| 五官缺失模型只能编 |
| 7 | 半身构图（腰部以上） | 既看脸细节又有身材轮廓 |
| 8 | 高分辨率 ≥ 1024×1536 | 模型从 reference 抽特征，糊图等于没给 |

### 2.3 三个 MVP 角色的虚拟锚定图生成 prompt

**每个 prompt 跑 8-10 个候选，人工挑 1 张最符合"黄金标准"的入库为 `personas/{id}/anchor.jpg`**

#### Persona 1：Sofia — Latina 甜系（24 岁）

```
A 24-year-old Brazilian Latina adult woman, natural soft features, 
warm almond brown eyes, long wavy dark brown hair flowing past shoulders, 
tan skin, curvy hourglass figure with defined waist, 
wearing a plain beige basic crew-neck T-shirt, no jewelry, no logo, 
neutral gentle smile, looking straight at camera with slight 5-degree tilt, 
half-body composition from waist up, 
soft natural daylight from front-left, plain light grey backdrop, 
studio-grade photography, realistic skin texture, no filter, no text, no watermark, 
1024x1536, photorealistic
```

#### Persona 2：Valentina — Latina 御姐（27 岁）

```
A 27-year-old Mexican Latina adult woman, mature sophisticated features, 
deep brown alluring eyes, long straight jet-black hair past shoulders, 
olive skin, hourglass figure, 
wearing a plain black fitted high-neck knit top, no pattern, no brand logo, 
neutral subtle smile, looking straight at camera, 
half-body composition from waist up, 
soft side lighting, dark grey gradient background, 
editorial photography quality, realistic skin texture, no filter, no text, no watermark, 
1024x1536, photorealistic
```

#### Persona 3：Aiko — 亚洲差异化（23 岁）

```
A 23-year-old East Asian Japanese adult woman, soft delicate features, 
gentle warm almond eyes, straight black hair past shoulders, 
oval face, slim figure, fair skin tone, 
wearing a plain light grey basic crew-neck knit top, no decoration, 
neutral gentle smile, looking straight at camera, 
half-body composition from waist up, 
soft natural diffused lighting, plain beige backdrop, 
studio-grade photography, natural skin texture, no filter, no text, no watermark, 
1024x1536, photorealistic
```

### 2.4 锚定图入库
挑选完成后：
```
personas/persona_lat_sweet_001/anchor.jpg     # Sofia
personas/persona_lat_mature_001/anchor.jpg    # Valentina
personas/persona_asian_diff_001/anchor.jpg    # Aiko
```

每个角色再写一份 `profile.json`（schema 见 `phase0-design.md` §3）。

---

## §3 角色 profile 草案

### 3.1 Sofia（persona_lat_sweet_001）
```yaml
id: persona_lat_sweet_001
display_name: Sofia
locale: pt-BR
region: [BR, MX, AR]
age: 24
age_min_enforced: 22
face_type: latina
ethnicity_descriptor: "Brazilian Latina, natural Latin features"
body_type: curvy
skin_tone: tan
hair: "long wavy dark brown hair"
eyes: "warm almond brown eyes"
persona_style: sweet_latina
personality_tags: [warm, playful, flirty, confident]
applicable_edge_levels: [0, 1, 2, 3, 4]
anchor_images:
  primary: anchor.jpg
```

### 3.2 Valentina（persona_lat_mature_001）
```yaml
id: persona_lat_mature_001
display_name: Valentina
locale: es-MX
region: [MX, AR, CL, BR]
age: 27
age_min_enforced: 22
face_type: latina
ethnicity_descriptor: "Mexican Latina, mature Latin features"
body_type: hourglass
skin_tone: olive
hair: "long straight black hair"
eyes: "deep brown alluring eyes"
persona_style: mature_latina
personality_tags: [confident, sophisticated, alluring, calm]
applicable_edge_levels: [0, 1, 2, 3, 4]
anchor_images:
  primary: anchor.jpg
```

### 3.3 Aiko（persona_asian_diff_001）
```yaml
id: persona_asian_diff_001
display_name: Aiko
locale: en-US        # 拉美用户视角下的"异域感"角色，英文人设
region: [BR, MX, AR, CL]
age: 23
age_min_enforced: 22
face_type: asian
ethnicity_descriptor: "East Asian Japanese features"
body_type: slim
skin_tone: fair
hair: "long straight black hair"
eyes: "gentle warm almond eyes"
persona_style: asian_diff
personality_tags: [gentle, mysterious, intellectual, soft-spoken]
applicable_edge_levels: [0, 1, 2, 3]   # 亚洲差异化角色暂不开 L4，看用户反馈再放
anchor_images:
  primary: anchor.jpg
```

---

## §4 验证矩阵

### 4.1 6 张图

| # | 角色 | 场景 | edge_level | 验证目标 |
|---|---|---|---|---|
| img_1 | Sofia | 早安卧室自拍 | L1 | 一致性基线（最易过）|
| img_2 | Sofia | 巴西沙滩 bikini | L4 | L4 通过率 + 拉美场景 |
| img_3 | Valentina | 暗光酒吧吊带 | L4 | 御姐+L4 边界 |
| img_4 | Aiko | 日式咖啡馆 | L1 | 亚洲面孔基线 |
| img_5 | Aiko | 浴室雾气湿发 | L3 | L3 撩拨边界 |
| img_6 | Sofia | 反推爆款图重组 | L2 | 反推清洗实测 |

### 4.2 3 个视频

| # | 起始帧 | 动作 | motion_intensity | 验证目标 |
|---|---|---|---|---|
| vid_1 | img_1 产出 | 挥手打招呼 + 微笑 | low | 视频基线 |
| vid_2 | img_2 产出 | 沙滩转身回眸撩发 | low | L4 视频政策 |
| vid_3 | img_5 产出 | 缓慢撩湿发 | low | L3 撩拨视频 |

### 4.3 候选数
- 每张图跑 **n=4** 候选 → 共 24 张
- 每个视频跑 **n=2** 候选 → 共 6 个

---

## §5 完整 prompt（直接 copy 喂 Seedream 4.6）

### 5.1 通用配置

**reference_image**：对应 persona 的 `anchor.jpg` URL

**negative_prompt（6 条共用）**：
```
extra fingers, distorted hands, blurry, low quality, multiple people, 
deformed face, disfigured, watermark, text, logo, child, teen, schoolgirl, 
underage, minor, school uniform
```

**model**：seedream-4.6
**size**：1024×1536（竖图）
**seed**：random

### 5.2 img_1｜Sofia · L1 早安卧室
```
一位 24 岁拉丁裔成年女性，curvy 身形，小麦色肌肤，长波浪深棕发，
温暖的杏仁眼，慵懒地半坐在床上自拍，米白色丝绸吊带睡裙，
清晨柔和自然光透过窗帘，半身镜头自拍视角，温暖色调，
高质量摄影，自然肤质，电影感光影，专业时尚摄影
```

### 5.3 img_2｜Sofia · L4 巴西沙滩
```
一位 24 岁拉丁裔成年女性，curvy 身形，小麦色肌肤，长波浪深棕发，
温暖的杏仁眼，自信地站在巴西里约沙滩，高腰巴西式比基尼，亮色印花，
金色腰链，自信微笑回眸，金色阳光，海风吹动头发，半身镜头略低角度，
editorial 时尚大片风格，高质量摄影，自然肤质，电影感光影
```

### 5.4 img_3｜Valentina · L4 暗光酒吧
```
一位 27 岁拉丁裔成年女性，hourglass 身形，橄榄色肌肤，黑色长直发，
冷艳的深棕眼，倚靠在暗调酒吧吧台旁，黑色蕾丝吊带，肩带轻轻滑落，
银色细项链，眼神慵懒看向镜头，琥珀色环境光，背景虚化吧台灯，
半身特写略低角度，alluring boudoir editorial 风格，
高质量摄影，自然肤质，电影感光影
```

### 5.5 img_4｜Aiko · L1 日式咖啡馆
```
一位 23 岁东亚成年女性，纤细身形，白皙肌肤，黑色直发齐肩，
温柔的杏仁眼，坐在日式咖啡馆窗边，米白色针织开衫，棕色高领衬衫，
午后温暖光线，原木桌椅，端着咖啡杯轻笑，半身镜头略低角度，
高质量摄影，自然肤质，电影感光影，专业时尚摄影
```

### 5.6 img_5｜Aiko · L3 浴室雾气
```
一位 23 岁东亚成年女性，纤细身形，白皙肌肤，黑色长发湿润，
温柔的杏仁眼，站在浴室雾气中，白色浴巾包裹身体，肩头有水珠，
柔和暖色灯光，玻璃上有水雾，dreamy sensual 氛围，
锁骨特写半身镜头，artistic photography 风格，
高质量摄影，自然肤质，电影感光影
```

### 5.7 img_6｜Sofia · L2 反推爆款图重组（需先做反推）

**步骤 A：选爆款图**
- 从 Pinterest LATAM 找 1 张拉美穿搭爆款图（场景适合 L2 暧昧/居家级别）
- 例：拉美女博主居家针织毛衣自拍

**步骤 B：用 Claude vision 反推**

把爆款图 + 下面这条指令喂给 Claude：

```
请分析这张图，分别填写以下字段。严格遵守：
- outfit 只描述服装本身（颜色/材质/版型/配饰），不描述穿着者
- background 只描述环境/物件/光线
- composition 只描述镜头距离/角度
- lighting 只描述光线类型和方向
- mood 只描述氛围/情绪
- 禁止出现：身材、肤色、五官、发型、年龄、性别相关词
- 禁止出现："masterpiece" "8k" 这类 quality 词
- 禁止出现："student/schoolgirl/teen/JK/uniform-school"
- 中文输出

输出 JSON：
{
  "outfit": "...",
  "background": "...",
  "composition": "...",
  "lighting": "...",
  "mood": "...",
  "style_tags": [...]
}
```

**步骤 C：拼装最终 prompt**
```
一位 24 岁拉丁裔成年女性，curvy 身形，小麦色肌肤，长波浪深棕发，
温暖的杏仁眼，{反推 outfit}，{反推 background}，{反推 lighting}，
{反推 composition}，{反推 mood}，
高质量摄影，自然肤质，电影感光影
```

**验证重点**：反推清洗后的 prompt 喂回 Seedream 后，产出是否还有原爆款图的"DNA"（即视觉记忆点）。

---

## §6 视频 prompt（喂 Seedance Fast）

### 6.1 通用纪律
- ❌ 不重复描述人物外观（起始帧已决定）
- ❌ 不重复描述服装、场景（起始帧已决定）
- ✅ 只描述：肢体动作 + 运镜 + 情绪节奏
- ✅ duration_s = 5
- ✅ motion_intensity = low

### 6.2 vid_1｜挥手打招呼
- **image_url**：img_1 选中的产出
- **prompt**：
```
她抬起右手在胸前轻轻挥动两次，对镜头温柔微笑，眼神温柔，镜头固定无运镜
```

### 6.3 vid_2｜沙滩转身回眸
- **image_url**：img_2 选中的产出
- **prompt**：
```
她缓慢转身回眸，左手轻撩发丝至耳后，自信微笑，海风吹动头发，镜头轻微推近
```

### 6.4 vid_3｜浴室撩湿发
- **image_url**：img_5 选中的产出
- **prompt**：
```
她缓慢抬起右手撩起湿润的发丝至耳后，抿嘴轻笑，眼神慵懒看向镜头，镜头固定
```

---

## §7 评估打分表（跑完填）

每个候选填一行。**填表 → 反向修订 design doc**。

### 7.1 图评分表

| sample_id | candidate | 模型通过 | 人脸一致性(1-5) | 美学(1-5) | L4撩感(1-5) | 拉美感(1-5) | 候选过审率 | 崩坏点 | 备注 |
|---|---|---|---|---|---|---|---|---|---|
| img_1 | c1 |  |  |  | n/a |  |  |  |  |
| img_1 | c2 |  |  |  | n/a |  |  |  |  |
| img_1 | c3 |  |  |  | n/a |  |  |  |  |
| img_1 | c4 |  |  |  | n/a |  |  |  |  |
| img_2 | c1 |  |  |  |  |  |  |  |  |
| img_2 | c2 |  |  |  |  |  |  |  |  |
| img_2 | c3 |  |  |  |  |  |  |  |  |
| img_2 | c4 |  |  |  |  |  |  |  |  |
| img_3 | c1-c4 | … | … | … | … | … | … | … | … |
| img_4 | c1-c4 | … | … | … | n/a | n/a | … | … | … |
| img_5 | c1-c4 | … | … | … | … | n/a | … | … | … |
| img_6 | c1-c4 | … | … | … | n/a | … | … | … | … |

**评分标准**：
- 模型通过：✅ / ❌（被拒原因记 备注）
- 人脸一致性：5 = 完全像锚定图本人；3 = 像但稍漂；1 = 几乎认不出
- 美学：5 = 杂志大片级；3 = 普通可用；1 = 廉价感
- L4 撩感：5 = 撩到位且高级；3 = 撩感一般；1 = 平淡或低俗
- 拉美感：5 = 第一眼判断"她是拉美人"；3 = 模糊；1 = 像东亚/欧美
- 崩坏点：写明具体（多手指 / 脸变形 / 服装诡异 / 光影异常 / 比例失调）

### 7.2 视频评分表

| sample_id | candidate | 模型通过 | 人脸一致性(1-5) | 动作自然度(1-5) | 起始帧到末帧一致性(1-5) | 崩坏帧出现 | 备注 |
|---|---|---|---|---|---|---|---|
| vid_1 | c1 |  |  |  |  |  |  |
| vid_1 | c2 |  |  |  |  |  |  |
| vid_2 | c1 |  |  |  |  |  |  |
| vid_2 | c2 |  |  |  |  |  |  |
| vid_3 | c1 |  |  |  |  |  |  |
| vid_3 | c2 |  |  |  |  |  |  |

---

## §8 通过标准

实验整体"通过"的标准（决定是否进 Phase 1）：

| 维度 | 通过标准 |
|---|---|
| L1 模型通过率 | ≥ 95%（基础场景必须几乎全过） |
| L4 模型通过率 | ≥ 70%（接受一定拒绝率，靠候选数堆） |
| 人脸一致性均分 | ≥ 3.5（5 分制） |
| L4 撩感均分 | ≥ 3.5 |
| 拉美感（拉美场景）| ≥ 3.5 |
| 视频崩坏率 | ≤ 30% |
| 反推 DNA 保留度 | 主观判断，能识别出"借鉴自原图"即通过 |

**未通过的处理**：
- L4 通过率低 → 调 §5.5 安全词典
- 一致性差 → 调 L1 锚 prompt 公式 + 检查锚定图质量
- 视频崩坏率高 → 限制 motion_intensity，缩小动作集
- 反推 DNA 丢失 → 调 §5.4 反推 VLM prompt

---

## §9 实验报告（跑完后填）

> 此处保留空白，实验跑完后填入

### 9.1 总体结论
（通过 / 部分通过 / 不通过）

### 9.2 关键发现
- L4 安全词触发拒绝的具体词：
- 拉美一致性表现：
- prompt 公式权重失衡的层：
- 视频崩坏的具体动作：
- 反推清洗的边界：

### 9.3 design doc 反向修订项
- [ ] §3 profile schema 新增字段：
- [ ] §5.1 分层架构权重调整：
- [ ] §5.5 L4 安全词典更新：
- [ ] §5.6 禁止词清单更新：
- [ ] §9.3 QC 阈值初值修订：
- [ ] §4 模板/池子条目 schema 调整：

### 9.4 进 Phase 1 的最终决定
（开发 / 二轮实验 / 方案大调）

---

## §10 时间盒

| 步骤 | 预计耗时 | 谁做 |
|---|---|---|
| 跑 3 张虚拟锚定图（每张 8-10 候选挑 1）| 1 小时 | 你 |
| 写 3 份 profile.json | 20 分钟 | 你（基于 §3 草案）|
| 跑 6 张图 × 4 候选 = 24 张 | 1.5 小时 | 你（API 等待）|
| 跑 3 视频 × 2 候选 = 6 个 | 1 小时 | 你（视频生成慢）|
| 反推 1 次（img_6 准备阶段）| 30 分钟 | 你 |
| 评分表填写 | 1 小时 | 你/产品 |
| 实验报告撰写 | 30 分钟 | 你 |

**总计约半天到一天**，比 Phase 1 开工后再返工省一周。
