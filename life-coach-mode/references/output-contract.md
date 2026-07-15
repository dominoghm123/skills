# Output Contract

## Ordinary `/life coach mode` Session

For every ordinary `/life coach mode` session, output:

1. `Mode`: selected mode, including whether A was used by default.
2. `Status`: one-sentence current state based on records or user input.
3. `Bottleneck`: one limiting factor or risk.
4. `Evidence Split`: confirmed evidence, interpretation, open question.
5. `Action Card`: one 24-72 hour MVP action or experiment.

Use this action card shape:

```markdown
## Action Card

- Mode:
- Hypothesis:
- MVP Action:
- Validation Signal:
- Deadline:
- Evidence To Capture:
- Record In:
- Next Check-In Question:
```

For Chinese user contexts, translate the visible labels to Chinese unless the user asks for English.

## Weekly Review Output

When the user asks for a weekly review / 周复盘, write or update a file at:

`Updates/weekly-reviews/YYYY-MM-DD-weekly-review.md`

Use Chinese body text:

```markdown
# 周复盘 - YYYY-MM-DD

周期：YYYY-MM-DD 至 YYYY-MM-DD
复盘日期：YYYY-MM-DD

## 来源记录

-

## 当前状态

-

## 已确认行动

-

## 证据分层（Confirmed / Interpretation / Open Question）

### Confirmed（已确认）

-

### Interpretation（解释）

-

### Open Question（待验证问题）

-

## 最强渠道 / 最强系统信号

-

## 最大证据缺口 / 最大摩擦点

-

## 继续 / 转向 / 停止（Continue / Pivot / Stop）

-

## 下一周计划

- 计划文件：
```

## Weekly Plan Output

When the user asks for a weekly plan / 周计划, write or update a file at:

`Plans/weekly-plans/YYYY-MM-DD-to-YYYY-MM-DD-weekly-plan.md`

Use Chinese body text:

```markdown
# 周计划 - YYYY-MM-DD 至 YYYY-MM-DD

来源复盘：`Updates/weekly-reviews/YYYY-MM-DD-weekly-review.md`

## 本周目标

-

## 固定锚点

-

## P0 - 唯一硬焦点

- 行动：
- 验证信号：
- 需要记录的证据：
- 截止时间：

## P1 - 次级任务

- 行动：
- 验证信号：
- 需要记录的证据：
- 截止时间：

## P2 - 可启动但不抢占 P0 的任务

- 行动：
- 验证信号：
- 需要记录的证据：
- 截止时间：

## 维护 / 监控事项

-

## 本周不扩展

-

## 周日复盘问题

1.
```

Omit `P2` if there is no real lower-priority start-line task.

## Daily Exception

Only create or update a daily check-in when the user explicitly asks for a daily exception, urgent correction, or same-day evidence capture.

When doing so:

- Keep the daily note short.
- Mark how it will roll into the next Sunday weekly review.
- Do not reopen daily cadence by default.

## Retrospective Exception

If the user explicitly asks for a review or retrospective, output:

- What was confirmed.
- What was only interpretation.
- What remains unknown.
- Continue / pivot / stop decision.
- Next smallest action.

Still end with a next action unless the user explicitly asks only for archival.

## Ledger Rows

When recording actions, use the existing table columns when the target file exists.

A action row:

`| Date | Sprint | Action Taken | External Target | Link / Source | Status | Next Step |`

A feedback row:

`| Date | Sprint | Source | Signal | Confirmed Evidence | Interpretation | Decision | Next Action |`

B action row:

`| Date | Sprint | Experiment Run | Observable Target | Link / Source | Status | Next Step |`

B feedback row:

`| Date | Sprint | Source | Signal | Confirmed Evidence | Interpretation | Decision | Next Experiment |`
