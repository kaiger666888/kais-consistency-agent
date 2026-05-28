# kais-consistency-agent

角色跨场景一致性检查与修复建议 Skill，服务于 kais-movie-agent 管线 Step 16。

## 职责

对同一角色在多个场景中的视觉素材进行一致性检查，输出量化评分与修复建议，确保角色外观在整部影片中保持统一。

## 输入格式

```json
{
  "characters": [
    {
      "id": "char_001",
      "name": "小明",
      "card": { "appearance": "...", "clothing": "...", "features": "..." },
      "images": [
        { "scene": "S01", "path": "/path/to/scene1_char.png" },
        { "scene": "S02", "path": "/path/to/scene2_char.png" }
      ]
    }
  ],
  "threshold": 0.85
}
```

- `characters[].card`：角色卡 JSON（来自 kais-character-designer）
- `characters[].images`：该角色在各场景中的图片路径
- `threshold`：一致性阈值，默认 0.85

## 输出格式（一致性报告）

```json
{
  "timestamp": "2026-05-28T21:30:00+08:00",
  "results": [
    {
      "characterId": "char_001",
      "characterName": "小明",
      "score": 0.72,
      "passed": false,
      "inconsistencies": [
        {
          "attribute": "发色",
          "detail": "场景 S01 为黑色短发，场景 S02 呈棕色中长发",
          "scenes": ["S01", "S02"],
          "severity": "high"
        }
      ],
      "fixSuggestions": [
        "统一发色为黑色短发（参考角色卡）",
        "调整 S02 图：发色 brown → black，发长 medium → short"
      ],
      "needsRegeneration": true,
      "regenerateScenes": ["S02"]
    }
  ],
  "summary": {
    "total": 3,
    "passed": 2,
    "failed": 1,
    "averageScore": 0.88
  }
}
```

## Prompt 模板

### 1. hermes_llm_vision — 图片对比

```
你是一位专业的角色一致性审查员。请仔细对比以下同一角色在不同场景中的图片。

角色名：{characterName}
角色卡描述：{characterCard}

请逐一分析以下特征在所有图片中是否一致：
1. 面部特征（脸型、五官比例、肤色）
2. 发型与发色
3. 体型与身高比例
4. 服装与配饰
5. 整体气质与风格

对每个特征给出：一致/轻微偏差/严重不一致，并描述具体差异。

图片列表：
{imageList}
```

### 2. hermes_llm — 一致性量化评分

```
基于以下角色一致性分析结果，请给出量化评分和修复建议。

角色名：{characterName}
角色卡：{characterCard}
视觉对比分析：{visionAnalysis}

请输出 JSON：
{
  "score": 0.0-1.0,
  "inconsistencies": [
    { "attribute": "特征名", "detail": "差异描述", "scenes": ["场景列表"], "severity": "high/medium/low" }
  ],
  "fixSuggestions": ["修复建议列表"],
  "needsRegeneration": true/false,
  "regenerateScenes": ["需要重新生成的场景"]
}

评分标准：
- 0.95-1.0：完全一致
- 0.85-0.94：基本一致，轻微可接受偏差
- 0.70-0.84：存在明显不一致，需修复
- 0.70以下：严重不一致，必须重新生成
```

## 执行步骤

### Step 1：逐角色视觉对比

对每个角色，将所有场景图片通过 `hermes_llm_vision` 进行对比分析。

- 若角色只有 1 张图，跳过对比，直接给满分 1.0
- 若有多张图，分组对比（每次最多 4 张，超过则两两对比后汇总）

### Step 2：量化评分

将 Step 1 的视觉分析结果 + 角色卡传入 `hermes_llm`，获取量化评分和不一致项。

### Step 3：汇总报告

收集所有角色的结果，汇总为最终一致性报告 JSON。

### Step 4：标记与修复建议

对 score < threshold 的角色：
- 标记 `needsRegeneration: true`
- 列出需要重新生成参考图的场景
- 提供具体修复指令（基于角色卡的哪些特征需要调整）

## 阈值配置

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `threshold` | 0.85 | 低于此分数标记为不一致 |
| `severity_breakpoint` | 0.70 | 低于此分数必须重新生成 |
| `max_images_per_call` | 4 | 单次 vision 调用最多对比图片数 |

可在调用时通过输入 JSON 的 `threshold` 字段覆盖默认值。

## 修复流程

不一致角色反馈给 kais-character-designer 的流程：

1. 一致性报告输出后，`needsRegeneration: true` 的角色进入修复队列
2. 为每个需要修复的角色生成修复指令：

```json
{
  "action": "regenerate",
  "characterId": "char_001",
  "characterName": "小明",
  "targetScenes": ["S02"],
  "fixInstructions": [
    "发色统一为黑色短发",
    "服装保持蓝色校服"
  ],
  "referenceImage": "/path/to/S01_char.png",
  "characterCard": { ... }
}
```

3. 修复指令传给 kais-character-designer 重新生成
4. 重新生成后再次运行一致性检查，直到所有角色 score >= threshold

## 错误处理

| 错误 | 处理方式 |
|------|----------|
| 图片路径不存在 | 记录到报告 `errors` 字段，跳过该图片 |
| 角色无图片 | 该角色 score 标记 null，记录警告 |
| hermes_llm_vision 调用失败 | 重试 1 次，仍失败则该角色标记为检查失败 |
| hermes_llm 返回非 JSON | 重新请求，附带格式要求；3 次失败后标记为检查失败 |
| 角色卡缺失 | 仅做图片间对比，不与角色卡交叉验证 |
| 所有图片检查失败 | 报告 `status: "error"`，附错误详情 |
