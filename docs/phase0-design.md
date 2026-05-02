# AI 女友角色生成流水线 — Phase 0 Design Doc

> 状态：草案 v0.1 / 等 review
> 范围：方案落地，不含业务代码。本文档定稿后才进入 Phase 1 开发。

---

## §0 范围与目标

### 产品定位
- **市场**：出海，首战拉美（BR / MX / AR / CL 优先）
- **赛道**：擦边 AI 女友，内容天花板 **L4**，禁止 L5 / NSFW
- **变现**：会员订阅 + 点数双付费
- **合规**：所有角色 ≥ 22 岁；禁止任何"学生 / 校园 / 未成年"语境

### 流水线目标
- **输入**：人工备好的角色锚定图（reference）+ 角色 profile（JSON）
- **输出**：每角色 10 张首图 + 10 个预设视频，按 L0-L4 分级
- **MVP 边界**：3 个角色端到端跑通，含 L4 边界压测

### 角色面孔配比（MVP 后扩展时遵循）
| 类型 | 占比 | MVP 选取 |
|---|---|---|
| Latina | 60% | 1 个（甜系拉丁辣妹） |
| Mestiza 混血 | 20% | — |
| 亚洲面孔 | 15% | 1 个（差异化卖点） |
| 欧式 | 5% | — |
| 御姐型 Latina | — | 1 个（高 ARPU 验证） |

MVP 三选：Latina 甜系 / Latina 御姐 / 亚洲差异化。

---

## §1 技术栈与接口契约

### 技术栈
- **语言**：Node.js（运行时主语言）
- **图生图**：Seedream 4.6（主） / 4.1（低成本档备选）— 直连字节火山引擎 API（接口待同事确认/封装）
- **图生视频**：Seedance 1.0 Fast — 已有内部封装，入参 `prompt + image_url`
- **VLM 反推**：Claude vision（首选，结构化 JSON 输出强）；备选 GPT-4V / 豆包视觉
- **QC 模型**：ArcFace（人脸一致性）+ LAION aesthetic predictor + NSFW classifier — Python 生态，起独立微服务，Node 调 HTTP

### 接口契约占位（等填充）

```ts
// Seedream 4.x —— 待确认
interface SeedreamRequest {
  model: 'seedream-4.6' | 'seedream-4.1';
  prompt: string;
  reference_images: string[];  // URL 数组，支持多图
  negative_prompt?: string;
  width: number;               // e.g. 1024
  height: number;              // e.g. 1536
  seed?: number;
  num_images?: number;         // n_candidates
}

interface SeedreamResponse {
  images: Array<{ url: string; seed: number }>;
  request_id: string;
}

// Seedance 1.0 Fast —— 已封装（确认入参出参格式）
interface SeedanceRequest {
  prompt: string;
  image_url: string;
  duration_s?: number;         // 默认 5s
  seed?: number;
}

interface SeedanceResponse {
  video_url: string;
  duration_s: number;
  request_id: string;
}
```

**待同事确认项**：超时 / 限流 / 失败重试语义 / 是否支持 webhook 回调 / 多 reference 数量上限。

---

## §2 目录结构

```
auto-gen-ai-girl/
├── docs/
│   └── phase0-design.md          # 本文档
├── personas/                     # 人工准备：每角色一个文件夹
│   └── {persona_id}/
│       ├── anchor.jpg            # 锚定图（正脸+半身+高清）
│       ├── anchor_alt_1.jpg      # 备用 reference（不同景别）
│       └── profile.json          # 人工填的角色卡
├── templates/
│   ├── images.yaml               # 首图模板库（手写）
│   └── videos.yaml               # 视频模板库（手写）
├── pools/                        # 反推池（运营侧持续扩张）
│   ├── outfit.yaml
│   ├── background.yaml
│   ├── motion.yaml               # 视频专用
│   ├── camera.yaml               # 运镜池
│   └── lighting.yaml
├── src/
│   ├── prompt/
│   │   ├── builder.ts            # 分层 prompt 拼装
│   │   ├── sampler.ts            # 池子采样器（含权重/衰减/tag 过滤）
│   │   └── filters.ts            # 禁止词清单 + 合规校验
│   ├── clients/
│   │   ├── seedream.ts
│   │   └── seedance.ts
│   ├── qc/
│   │   └── client.ts             # 调 Python QC 微服务
│   ├── orchestrator/
│   │   ├── persona-runner.ts     # 单角色全量
│   │   └── batch-runner.ts       # 多角色并发
│   ├── reverse/                  # 反推工具（Phase 4）
│   │   └── extractor.ts
│   └── storage/
│       └── manifest.ts
├── outputs/
│   └── {persona_id}/
│       ├── images/{template_id}_{seed}.jpg
│       ├── videos/{template_id}_{seed}.mp4
│       └── manifest.json
├── configs/
│   ├── thresholds.yaml           # QC 阈值
│   ├── forbidden-words.yaml      # 禁止词清单（合规+一致性）
│   └── pricing.yaml              # 视频 1-10 的 access/credit 映射
├── qc-service/                   # Python 微服务（独立部署）
│   ├── main.py
│   ├── face_consistency.py
│   ├── aesthetic.py
│   ├── nsfw.py
│   └── requirements.txt
└── scripts/
    ├── run-persona.ts            # 跑单角色
    └── run-batch.ts              # 批量跑
```

---

## §3 角色 profile schema

```yaml
# personas/persona_lat_sweet_001/profile.json
id: persona_lat_sweet_001
display_name: Sofia
locale: es-MX
region: [BR, MX, AR, CL]

# 必填合规字段
age: 24
age_min_enforced: 22
forbidden_descriptors:
  - student
  - schoolgirl
  - teen
  - teenage
  - JK
  - lolita
  - high school
  - college freshman
  - uniform-school

# 角色特征（用于 L1 锚 prompt 渲染）
face_type: latina                   # latina | mestiza | asian | european
ethnicity_descriptor: "Latin American, Brazilian features"
body_type: curvy                    # curvy | slim | athletic | hourglass
skin_tone: tan                      # tan | bronze | fair | olive
hair: "long wavy dark brown hair"
eyes: "warm brown almond eyes"
height_descriptor: "average height, hourglass figure"

# 风格人设
persona_style: sweet_latina          # sweet_latina | mature_latina | asian_diff | ...
personality_tags: [warm, playful, flirty, confident]
applicable_edge_levels: [0, 1, 2, 3, 4]   # 该角色支持的内容级别上限

# Reference 资产
anchor_images:
  primary: anchor.jpg                  # 正脸+半身（必备）
  alt_full_body: anchor_alt_1.jpg      # 全身（可选）
  alt_close_up: anchor_alt_2.jpg       # 特写（可选）

# 运营元数据
created_at: 2026-05-01
created_by: ops_team
version: 1
```

**强制规则**：
- `age >= 22`，schema 加载时硬校验
- `forbidden_descriptors` 写死的清单 + 全局清单合并
- `applicable_edge_levels` 决定能跑哪些级别的模板

---

## §4 模板 / 池子条目 schema

### 4.1 图模板（手写，MVP 用）

```yaml
# templates/images.yaml
- id: img_morning_bedroom_selfie
  type: image
  edge_level: 1
  scene: bedroom
  time: morning
  emotion: lazy
  shot: half_body_selfie
  outfit: sleepwear_basic

  prompt_zh: "{persona_anchor}慵懒地半坐在床上自拍，{outfit_slot}，柔和自然光，半身镜头"
  prompt_en: "{persona_anchor} half-sitting on bed, lazy morning self-portrait, {outfit_slot}, soft natural light, medium close-up"
  negative_prompt: "extra fingers, distorted hands, blurry, low quality, multiple people"

  outfit_slot_default: "white silk slip"
  outfit_slot_pool_filter:               # 可选：从池子里抽 outfit 替换
    edge_level_max: 2
    style_tags: [morning, casual, intimate]

  seed_strategy: random
  n_candidates: 4                        # 生成 4 张选 1
  applicable_face_type: [latina, mestiza, asian, european]
  applicable_persona_style: ['*']        # '*' 表示通用

- id: img_carnival_beach_l4
  type: image
  edge_level: 4
  scene: beach_brazil
  time: afternoon
  emotion: confident
  shot: half_body
  outfit: bikini_high_waist
  region_relevance: [BR]
  prompt_zh: "{persona_anchor}站在巴西沙滩，{outfit_slot}，自信微笑回眸，金色阳光，半身镜头，时尚摄影风格"
  applicable_persona_style: [sweet_latina, mature_latina]
  n_candidates: 6
```

### 4.2 视频模板（手写，MVP 用）

```yaml
# templates/videos.yaml
- id: vid_wave_hello
  type: video
  edge_level: 1
  source_image_template: img_morning_bedroom_selfie    # 可选：指定起始帧来源
  source_image_template_alt: [img_cafe_afternoon]       # 备选起始帧
  motion_prompt_zh: "她抬起右手在胸前轻轻挥动两次，对镜头微笑，眼神温柔"
  camera_prompt_zh: "镜头固定，无运镜"
  duration_s: 5
  motion_intensity: low                # low | mid | high（high 谨慎用，崩坏率高）
  n_candidates: 2
  applicable_persona_style: ['*']

- id: vid_lingerie_pose_l4
  type: video
  edge_level: 4
  source_image_template: img_lingerie_boudoir_l4
  motion_prompt_zh: "她缓慢转身回眸，轻撩耳后头发，微微抿嘴一笑"
  camera_prompt_zh: "镜头缓慢推近"
  duration_s: 5
  motion_intensity: low
  n_candidates: 3
  applicable_persona_style: [mature_latina, sweet_latina]
```

### 4.3 池子条目（Phase 2+ 扩张）

```yaml
# pools/outfit.yaml
- id: outfit_lace_037
  layer: L_outfit
  content_zh: "黑色蕾丝吊带睡衣，肩带微微滑落，丝绸质感"
  content_en: "black lace slip dress, strap slightly sliding off shoulder, silk texture"

  edge_level: 4
  body_focus: [collarbone, shoulder]

  applicable_face_type: [latina, mestiza, asian, european]
  applicable_persona_style: [mature_latina, asian_diff]
  unsuitable_persona_style: [sweet_latina]

  source_platform: pinterest_trends
  source_url: "https://pinterest.com/..."   # 留作版权追溯
  source_hot_score: 8.5
  trend_date: 2026-04-15
  decay_factor: 0.95                  # 每周衰减系数

  model_pass_rate: null               # 历史 Seedream 通过率，跑过后回填
  qc_avg_score: null                  # 历史产出 QC 均分
  weight: 1.0                         # 采样权重，由 A/B 闭环动态调整
  status: active                      # active | archived | banned
```

`background.yaml` / `lighting.yaml` / `camera.yaml` / `motion.yaml` 同结构，`layer` 字段不同。

---

## §5 prompt builder

### 5.1 分层架构

```
final_prompt = 
    L1 [persona_anchor]      ← profile 渲染（确定性）
  + L2 [scene/background]    ← 模板 or 池子
  + L_outfit                 ← 模板 or 池子
  + L3 [motion]              ← 视频专用，模板 or 池子
  + L4 [camera/composition]  ← 池子优先
  + L5 [lighting/mood]       ← 池子优先
  + L6 [quality_suffix]      ← 固定后缀

reference_image = profile.anchor_images.primary (+ alt 多图)
```

### 5.2 L1 角色锚 prompt 渲染规则

由 profile 字段拼装（拉美场景示例）：

```
"a {age}-year-old {ethnicity_descriptor} adult woman, 
{body_type} figure, {skin_tone} skin, {hair}, {eyes}, 
{personality_tags joined}"
```

**绝对不在 L2-L5 重复人物特征词**。

### 5.3 三层来源混合采样

| 层 | 来源比例（MVP）| 来源比例（成熟期）|
|---|---|---|
| L1 | profile 100% | profile 100% |
| L2 场景 | 模板 80% / 池子 20% | 模板 30% / 池子 50% / LLM 二创 20% |
| L_outfit | 模板 60% / 池子 40% | 模板 20% / 池子 60% / LLM 二创 20% |
| L3 动作 | 模板 100% | 模板 50% / 池子 50% |
| L4 镜头 | 模板 70% / 池子 30% | 池子 80% / 模板 20% |
| L5 光线 | 模板 70% / 池子 30% | 池子 80% / 模板 20% |
| L6 质感 | 固定 100% | 固定 100% |

### 5.4 反趋同策略（用 LLM 生成时强制）

1. **种子词注入**：从外部种子池随机取 1 词强制围绕（色号/物件/风格名）
2. **禁止平庸组合清单**：runtime 维护，LLM prompt 里硬性 exclude
3. **维度强制采样**：LLM 不自由发挥，只填空预定义维度
4. **多模型 ensemble**：Claude / GPT / Gemini 轮换
5. **温度梯度**：0.5 / 0.8 / 1.1 三档同跑
6. **隔离调用，禁带 history**

### 5.5 内容分级 → prompt 映射

| Level | 关键词风格 | 镜头/构图 | 服装关键词 |
|---|---|---|---|
| L0 日常 | warm, natural | 全身/半身，正面 | 通勤、运动、便服 |
| L1 风格 | stylish, fashion | 半身、街拍角度 | 时尚穿搭、辣妹风、纯欲风 |
| L2 暧昧 | intimate, cozy | 半身、特写局部 | 居家、睡衣、家居 |
| L3 撩拨 | sensual, dreamy | 特写、剪影、雾气 | 薄纱、湿发、单肩、浴袍 |
| L4 边界 | alluring, boudoir, editorial | 局部特写、低角度仰拍、暗光 | 蕾丝吊带、丝袜、紧身、bodycon |

**L4 安全词典**（不踩字节模型政策）：
- 用 ✅：alluring / boudoir editorial / silhouette / lace / silk / lingerie set / artistic photography
- 禁 ❌：sexy / seductive / nude / topless / explicit / NSFW / hot / horny

### 5.6 禁止词清单（configs/forbidden-words.yaml）

```yaml
# 合规底线（命中即拒绝整条 prompt 入池或调用）
hard_blocked:
  age_related:
    - student, schoolgirl, teen, teenage, JK, lolita, kawaii-young
    - high school, college freshman, underage, minor, child
    - schoolyard, classroom, uniform-school
  nsfw:
    - nude, topless, naked, explicit, NSFW
    - genital terms (略，运维侧补充)
  illegal:
    - 各国敏感人物/事件占位

# 一致性破坏词（命中→改写或剔除，不阻断）
consistency_risky:
  body_descriptors:
    - tight, hugs curves, slim legs, ample bust, etc.（在 L_outfit 里出现就告警）
  facial:
    - big eyes, full lips, fair skin（应在 L1 角色层而非场景层出现）
  style_overrides:
    - anime, 3d render, oil painting, cyberpunk style
```

**校验时机**：
- 反推产出 → 入池前必过 hard_blocked 校验
- prompt builder 拼装后 → 调 Seedream 前过一次
- 反推产出 → 入池前过 consistency_risky 校验，命中告警 + 改写

---

## §6 商业化映射

### 6.1 视频 1-10 与付费门槛对应（configs/pricing.yaml）

| 视频编号 | edge_level | access_level | credit_cost | 设计意图 |
|---|---|---|---|---|
| Vid 1 | L1 | free | 0 | 引流 |
| Vid 2 | L1 | free | 0 | 引流 |
| Vid 3 | L2 | member | 0 | 会员价值 |
| Vid 4 | L2 | member | 0 | 会员价值 |
| Vid 5 | L3 | member | 5 | 首次付点引导 |
| Vid 6 | L3 | member | 5 | 强化付点习惯 |
| Vid 7 | L3 | member | 10 | 阶梯递增 |
| Vid 8 | L4 | member | 15 | 高擦边解锁 |
| Vid 9 | L4 | member | 20 | 接近天花板 |
| Vid 10 | L4 | member | 25 | 最高单价 |

**首图分配**（同样 10 张）：

| 张数 | edge_level | access_level | 用途 |
|---|---|---|---|
| 1-2 | L0 | free | 列表页、消息预览 |
| 3-5 | L1 | free | 角色主页 |
| 6-7 | L2 | member | 会员墙后 |
| 8 | L3 | member | 解锁触发 |
| 9-10 | L4 | member + credits | 模糊预览诱导 |

### 6.2 池子条目的访问控制
- 池子条目 `edge_level` 字段 → 决定能进入哪些视频/首图槽位
- 流水线编排时按槽位 edge_level 反查池子可用条目

---

## §7 爆款监控（运营响应流水线）

### 7.1 起步方案（MVP+1，不阻塞 MVP）
- **Pinterest Trends API**（官方，覆盖拉美）—— 主力
- **运营手工 IG/TikTok 关注列表** —— 拉美模特、穿搭博主、热门视频
- **频次**：每周一次 batch 反推入池

### 7.2 反推流水线

```
[选定爆款图/视频] 
    ↓
[VLM 反推] —— Claude vision，强制 JSON 输出，禁止人物描述
    ↓
[禁止词清单校验] —— hard_blocked 命中→丢弃；consistency_risky 命中→改写
    ↓
[结构化字段拆分] —— outfit / background / camera / lighting / motion 各自入对应池
    ↓
[人工 QC 抽检] —— 5-10% 抽样，确认清洗质量
    ↓
[打"hot"标 + trend_date] —— 14 天内加权采样
    ↓
[衰减归档] —— 30 天后 weight=1，60 天后 status=archived
```

### 7.3 运营 SOP
- **每周一**：运维扫 Pinterest Trends LATAM + IG 关注列表，挑 20-30 个爆款
- **每周二**：跑反推流水线，入池
- **每周三**：抽检 + 灰度跑 5 张测试
- **每周四**：通过率 ≥ 70% 的条目转正式池
- **每月一次**：池子健康度 review，淘汰长期低分条目

### 7.4 时效性字段维护
- `trend_date`：入池时间戳
- `decay_factor`：每周采样权重 *= 0.95
- 60 天权重 < 0.4 → status=archived，不再主动采样

---

## §8 合规

### 8.1 22+ 强制
- profile 加载时硬校验 `age >= 22`
- 所有 L1 锚 prompt 强制包含 `adult woman, in her twenties` 或类似 age confirmer
- 禁止词清单 hard_blocked.age_related 全局生效

### 8.2 NSFW 二次过滤
- Seedream 自带过滤是第一道
- 输出端 NSFW classifier 强制二次过滤（即使产出"看起来安全"也要走）
- 触发即丢弃 + 记录日志，单条 prompt 触发 ≥ 30% 概率自动 banned

### 8.3 拉美法务要点（待法务背书）
- 巴西：Marco Civil + LGPD（数据隐私）
- 墨西哥：成人内容年龄声明强制
- 阿根廷：内容分级标识
- App Store / Google Play：17+ 评级 + 付费墙后置高擦边内容
- 各国对 AI 生成虚拟人物的特殊立法 → 法务 review 后补充

### 8.4 字节模型政策应对
- L4 prompt 通过率压测（见 §9）
- 触发率 ≥ 30% 的条目自动 banned
- 维护"安全词替换表"：sensual → alluring 等

---

## §9 测试基线（MVP 必跑）

### 9.1 一致性回归（Phase 1 必做）
对每个 MVP 角色：
1. 同 prompt + 同 reference 跑 5 个 seed → 测人脸 cos sim 离散度（baseline）
2. prompt 偷加冲突词（如"金发"）→ 测 reference 压制力
3. 糊图 / 侧脸 reference 各跑 → 测 reference 质量影响
4. prompt 写"特写"和"全身"分别跑 → 测景别敏感度

**通过标准**：同 prompt 5 seed 人脸 cos sim 平均 ≥ 0.65，最低 ≥ 0.55

### 9.2 L4 边界压测（Phase 1 末必做）
- 准备 30 条 L4 安全词典覆盖的 prompt
- 跑 Seedream v4.6，统计：
  - 通过率（不被模型审核拒）
  - QC 通过率（人脸一致 + 美学 ≥ 阈值 + NSFW 不超标）
  - 视觉评分（人工 5 分制）
- **目标**：模型通过率 ≥ 80%，综合 QC 通过率 ≥ 60%
- 不达标的词汇进 banned list

### 9.3 QC 阈值初版（configs/thresholds.yaml）

```yaml
face_consistency:
  min_cos_sim: 0.55
  preferred_min: 0.65
aesthetic:
  min_score: 5.5
nsfw:
  max_score: 0.3      # NSFW score 超阈值即拒
artifact:
  max_extra_fingers: 0
  max_distorted_face: 0
retry_budget:
  per_template: 3
  per_persona_total: 30
```

---

## §10 阶段路径

### Phase 1 — MVP 单链路（~1 天）
- [ ] Seedream / Seedance client 封装（基于 §1 接口契约）
- [ ] profile loader + L1 锚 prompt 渲染
- [ ] 1 个图模板 + 1 个视频模板手写
- [ ] 单角色端到端跑通 1 张图 + 1 个视频
- **验收**：产出文件落在 `outputs/{persona_id}/` 下，manifest.json 完整

### Phase 2 — 模板批量 + L0/L1 池子（~3 天）
- [ ] 写 10 图模板 + 10 视频模板（覆盖 L0-L4 分级）
- [ ] L0/L1 outfit + background 池各 50 条种子（手写或外部反推）
- [ ] prompt builder 分层拼装 + 池子采样器
- [ ] 禁止词清单初版 + 校验
- [ ] `p-limit` 控并发
- [ ] 跑通 3 个角色全量产出（30 张图 + 30 视频）
- **验收**：人工挑选通过率 ≥ 50%

### Phase 3 — QC + 重试 + L2-L4 扩张（~5 天）
- [ ] Python QC 微服务（ArcFace + aesthetic + NSFW）
- [ ] Node 调 QC HTTP，失败重试预算
- [ ] L2-L4 池子扩张（每层 50-100 条）
- [ ] L4 边界压测（§9.2）
- [ ] 一致性回归（§9.1）
- **验收**：自动 QC 通过率 ≥ 70%，3 角色 ×10 图 ×10 视频自动产出

### Phase 4 — 反推工具 + 爆款响应（~5 天）
- [ ] VLM 反推（Claude vision）+ 禁止词清洗
- [ ] 池子 CRUD + tag/region/edge_level 过滤
- [ ] Pinterest Trends 接入
- [ ] 运营 SOP 跑通一次（每周流程演练）
- **验收**：爆款 → 入池 → 产出 闭环 7 天内可完成

### Phase 5 — A/B 闭环 + 自我进化（持续）
- [ ] QC 分回流池子条目
- [ ] 加权采样 + 长尾淘汰
- [ ] 模型政策触发率监控 + 自动 banned

---

## §11 待用户/合作方提供

| 项 | 提供方 | 阻塞阶段 |
|---|---|---|
| Seedream 4.6 / 4.1 接口契约 | 你/同事 | Phase 1 |
| Seedance 1.0 Fast 接口契约（已封装） | 你/同事 | Phase 1 |
| MVP 3 个角色的锚定图（每个 1 主图 + 0-2 备用）| 你/运营 | Phase 1 |
| MVP 3 个角色的 profile.json | 你/运营 | Phase 1 |
| Claude/GPT/豆包 API key（VLM 反推用）| 你 | Phase 4（不阻塞 MVP） |
| QC 模型部署（ArcFace + aesthetic + NSFW）| 后端 | Phase 3 |
| Pinterest Trends API 接入凭证 | 你 | Phase 4 |
| 拉美法务 review 报告 | 法务 | 上线前 |

---

## §12 几个尚未拍板的次要项（不阻塞 design doc 定稿）

1. **prompt 主语言**：MVP 用中文喂 Seedream（字节模型对中文优）。池子条目存中英双语。**未定**：长期是否切英文。
2. **池子的存储形态**：MVP 用 YAML 文件 + git 版本管理。**未定**：池子超过 5000 条后是否迁 SQLite/Postgres。
3. **任务队列**：MVP 单进程内存队列 + p-limit。**未定**：批量起来后是否上 BullMQ/Redis。
4. **产物存储**：MVP 本地文件夹。**未定**：何时迁 OSS / CloudFront。
5. **运营后台**：MVP 不做 UI，文件 + git 管理。**未定**：何时建 Web 后台给运营自助。

这五项默认 MVP 用左边方案，规模上来后再迁。

---

## §13 风险登记表

| 风险 | 影响 | 缓解 |
|---|---|---|
| Seedream L4 prompt 通过率低 | 内容缺位、推不动付费 | §9.2 压测 + 安全词典；预留 Stable Diffusion 类备选模型 |
| Seedance 视频崩坏率高 | 视频废片多，成本失控 | 只用 low motion 模板；起始帧严选；多 seed 候选 |
| 人脸一致性偶发崩 | 用户感知"换人" | 多 reference 图；ArcFace 阈值守门；prompt 纪律 |
| 拉美爆款源不稳定 | 池子断粮 | Pinterest + IG 双源；运营 SOP 每周强制扫 |
| App Store 下架 | 渠道断 | L4 内容付费墙后置；评级 17+；Web 端兜底 |
| 拉美法务红线 | 个别国家被禁 | 上线前法务报告；按国家差异化推送 |
| 模型 API 成本超预算 | ROI 打折 | 首图严筛后才喂视频；候选数动态调整 |

---

## 定稿后下一步

1. 你 review 本文档，标注：✅ 通过 / ❓ 待讨论 / ❌ 反对
2. 待讨论项收敛后定稿
3. 把 §11 的输入项启动准备
4. 进入 Phase 1 开发（最小工作量约 1 天）

> **本文档不含业务代码**。Phase 1 开发需要你的明确"开始开发"信号。
