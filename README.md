# /statusline — Claude Code StatusLine Setup Skill

根据自然语言描述，自动生成/更新 Claude Code 的 statusLine 脚本。

## 效果

告诉 Claude Code 你想在状态栏看到什么——模型名、context 用量、5h/7d 限额倒计时、API 费用估算等——它会生成一个 shell 脚本挂到 `settings.json`，每次对话更新后实时刷新。不用翻文档找字段名，不用自己写 jq，说人话就行。

## 安装

1. 复制 `skill.md` 到 `~/.claude/skills/statusline-setup/skill.md`
2. 在 `~/.claude/CLAUDE.md` 的 Skills 部分添加：
   ```
   - `/statusline [描述]` — StatusLine 定制：根据需求生成/更新 Claude Code 状态栏脚本
   ```

## 使用

```bash
# 显示模型和 context
/statusline 显示模型和 context 用量

# 加上限额和 reset 倒计时
/statusline 显示 5h 和 7d 限额，带 reset 倒计时

# 加上 API 费用估算
/statusline 加个按 Opus 定价的 API 费用估算
```

## 流程

1. 理解用户想显示的信息，匹配可用 JSON 字段
2. 读取现有 `~/.claude/statusline-command.sh` 和 `settings.json`
3. 生成/更新脚本（`/bin/sh` + `jq`，零额外依赖）
4. 用 mock JSON 测试输出
5. 确保 `settings.json` 中有 statusLine 配置

## 可用数据字段

| 类别 | 字段示例 | 说明 |
|------|----------|------|
| 模型 | `model.display_name` | Opus/Sonnet/Haiku |
| Context | `context_window.used_percentage` | 已用百分比 |
| 5h 限额 | `rate_limits.five_hour.used_percentage` / `resets_at` | Pro/Max 用户 |
| 7d 限额 | `rate_limits.seven_day.used_percentage` / `resets_at` | Pro/Max 用户 |
| 费用 | `cost.total_cost_usd` | API 用户累计费用 |
| Git | 脚本内直接调用 `git` 命令 | 分支名等 |

## License

MIT
