# Tibetan Practice Skill

## 适用场景
- 需要查询今天/明天是否为藏历殊胜日。
- 需要生成“本月殊胜日总览”。
- 需要统一中文输出格式，避免各 Agent 各自发挥。

## 强制规则
- 仅使用以下工具：
  - `tibetanpractice_tibetan_daily_dual_alert`
  - `tibetanpractice_tibetan_month_practice_days`
- 不输出推理过程、调试过程、工具调用过程。
- 结果必须中文。
- 若今日与明日均无命中，整条回复必须且只能是：`ANNOUNCE_SKIP`

## 调用规范

### 1) 每日提醒（今天 + 明天）
调用：
- `tibetanpractice_tibetan_daily_dual_alert(target_date=今天, mode=\"auto\")`

输出：
- 若 `today_items` 与 `tomorrow_items` 均为空：输出 `ANNOUNCE_SKIP`
- 否则输出：
  - 今天（YYYY年M月D日）...
  - 明天（M月D日）...
  - 每条事件至少包含：
    - 日期
    - 藏历（月/日）
    - 类型（中文）
    - 描述（中文简述）

### 2) 月度总览
调用：
- `tibetanpractice_tibetan_month_practice_days(year, month, mode=\"auto\")`

输出：
- 第一行标题：`《YYYY年M月藏历殊胜日总览》`
- 按日期升序逐条列出：日期、藏历、类型（中文）、简要说明

## 禁止项
- 不要输出 JSON 原文给用户（除非用户明确要求 JSON）。
- 不要输出英文标题或英文解释。
- 不要调用 `message` 工具自己发消息（由上层任务负责投递）。

## 复用建议
- 其他 Agent 需要藏历能力时，先加载本 Skill，再执行对应任务。
- 任务模板可复用：
  - `/Users/XHDMY/.openclaw/workspace/contracts/prompts/tibetan_daily_v1.txt`
  - `/Users/XHDMY/.openclaw/workspace/contracts/prompts/tibetan_monthly_v1.txt`
