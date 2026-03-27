# StatusLine Setup Skill

> 根据用户需求定制 Claude Code statusLine 脚本，显示模型、context、rate limits 等实时信息

## Trigger

- `/statusline [描述]`
- "修改 statusLine"
- "状态栏显示 XXX"
- "statusLine 加个 XXX"

## Input

自然语言描述想在 statusLine 看到什么信息。例如：
- "显示模型和 context 用量"
- "加上 7 天限额和 reset 时间"
- "我想看 API 费用估算"

## Pipeline

### Step 1: 理解需求

确认用户想显示哪些信息。可用的数据字段（由 Claude Code 通过 stdin JSON 提供）：

| 类别 | 字段 | 说明 |
|------|------|------|
| **模型** | `model.display_name` | 当前模型名 (Opus/Sonnet/Haiku) |
| **模型** | `model.id` | 模型完整 ID |
| **Context** | `context_window.used_percentage` | Context 已用百分比 |
| **Context** | `context_window.remaining_percentage` | Context 剩余百分比 |
| **Context** | `context_window.total_input_tokens` | 累计 input tokens |
| **Context** | `context_window.total_output_tokens` | 累计 output tokens |
| **5h 限额** | `rate_limits.five_hour.used_percentage` | 5 小时窗口已用百分比 |
| **5h 限额** | `rate_limits.five_hour.resets_at` | 5h 窗口重置时间 (Unix timestamp) |
| **7d 限额** | `rate_limits.seven_day.used_percentage` | 7 天窗口已用百分比 |
| **7d 限额** | `rate_limits.seven_day.resets_at` | 7d 窗口重置时间 (Unix timestamp) |
| **费用** | `cost.total_cost_usd` | 会话累计费用 (API 用户) |
| **费用** | `cost.total_duration_ms` | 会话累计时长 |
| **费用** | `cost.total_lines_added` | 累计新增行数 |
| **费用** | `cost.total_lines_removed` | 累计删除行数 |
| **工作区** | `workspace.current_dir` | 当前工作目录 |
| **工作区** | `workspace.project_dir` | 项目根目录 |
| **会话** | `session_id` | 会话 ID |
| **会话** | `transcript_path` | 对话记录文件路径 |
| **会话** | `version` | Claude Code 版本 |
| **Vim** | `vim.mode` | Vim 模式 (NORMAL/INSERT) |
| **Worktree** | `worktree.name` / `worktree.branch` | 工作树信息 |

注意：`rate_limits` 字段仅 Claude.ai Pro/Max 用户可用，API 用户无此字段。

### Step 2: 读取现有配置

```bash
# 读取现有脚本（如果有）
cat ~/.claude/statusline-command.sh 2>/dev/null
# 读取 settings.json 中的 statusLine 配置
cat ~/.claude/settings.json | jq '.statusLine'
```

### Step 3: 生成/更新脚本

编写 `~/.claude/statusline-command.sh`。

**脚本模板结构：**

```bash
#!/bin/sh
input=$(cat)

# 提取字段
model=$(echo "$input" | jq -r '.model.display_name // "Unknown"')

# ... 按需提取其他字段 ...

# reset 时间计算模板（将 Unix timestamp 转为倒计时）
reset_ts=$(echo "$input" | jq -r '.rate_limits.five_hour.resets_at // empty')
if [ -n "$reset_ts" ]; then
  now=$(date +%s)
  diff=$(( reset_ts - now ))
  if [ "$diff" -gt 0 ]; then
    h=$(( diff / 3600 ))
    m=$(( (diff % 3600) / 60 ))
    # 格式化为 "2h30m" 或 "45m"
  fi
fi

# API 费用估算模板（按 Opus 4.6 定价：input $5/M, output $25/M）
input_tokens=$(echo "$input" | jq -r '.context_window.total_input_tokens // 0')
output_tokens=$(echo "$input" | jq -r '.context_window.total_output_tokens // 0')
cost=$(echo "$input_tokens $output_tokens" | awk '{
  printf "$%.2f", ($1/1000000)*5 + ($2/1000000)*25
}')

# 组装输出（用 | 分隔各项）
printf "%s | %s | ..." "$model" "$other_field"
```

**编写规则：**
- 用 `/bin/sh` 保证兼容性，不依赖 bash 特性
- 所有 jq 取值用 `// empty` 或 `// 0` 兜底，防止 null
- 跳过值为空的字段，不显示占位符
- 单行输出优先，信息太多时可用 `\n` 分两行
- 保持简洁：每项信息用最短的格式（如 `ctx:42%` 而非 `Context: 42%`）

### Step 4: 测试

用 mock JSON 测试脚本输出：

```bash
echo '{"model":{"display_name":"Opus"},"context_window":{"used_percentage":42},...}' \
  | bash ~/.claude/statusline-command.sh
```

确认格式正确、无报错。

### Step 5: 确保 settings.json 配置

检查 `~/.claude/settings.json` 是否包含 statusLine 配置，如果没有则添加：

```json
{
  "statusLine": {
    "type": "command",
    "command": "bash ~/.claude/statusline-command.sh"
  }
}
```

## Rules

1. **不破坏现有配置** — 更新脚本时保留 settings.json 中的其他配置不变
2. **字段兜底** — 每个 jq 取值必须有 fallback（`// empty` 或 `// 0`），避免 null 导致脚本报错
3. **简洁优先** — statusLine 空间有限，用缩写（ctx、5h、7d）而非完整单词
4. **测试必做** — 每次修改后都用 mock JSON 测试一次
5. **macOS 兼容** — `stat` 用 `-f "%m"` 格式（macOS），不用 `-c`（Linux）
6. **不用 bash 特性** — 脚本开头用 `#!/bin/sh`，避免 `[[ ]]`、`$(( ))` 嵌套等 bash-only 语法

## Error Handling

| Situation | Action |
|-----------|--------|
| settings.json 中没有 statusLine 配置 | 自动添加 |
| 已有脚本但用户想从头来 | 备份旧脚本为 `.bak`，写新的 |
| jq 未安装 | 提示用户 `brew install jq` |
| rate_limits 字段不存在（API 用户） | 跳过限额显示，不报错 |
| 用户想显示 shell 能获取但 JSON 中没有的信息（如 git branch） | 在脚本中直接调用 shell 命令获取 |

## Examples

**输入**: `/statusline 显示模型和 context 用量`

**输出**: 生成脚本，显示 `Opus | ctx:42%`

**输入**: `/statusline 加上 5 小时和 7 天限额，带 reset 倒计时`

**输出**: 更新脚本，显示 `Opus | ctx:42% | 5h:18%(2h0m) | 7d:31%(3d0h)`

**输入**: `/statusline 我想看 API 费用估算`

**输出**: 更新脚本，显示 `Opus | ctx:42% | api≈$7.25`
