# Conversation History Exporter

将 WorkBuddy 对话历史导出为 JSON、Markdown、TXT 三种格式的 Skill。

## 安装

```bash
# 已安装到
~/.workbuddy/skills/conversation-exporter/
```

## 功能

### 支持的导出格式

1. **JSON** - 结构化数据，便于程序处理
2. **Markdown** - 易读的文档格式
3. **TXT** - 纯文本，兼容性最好

### 导出内容

- ✅ 时间线事件（按时间顺序）
- ✅ 元数据（日期范围、项目信息）
- ✅ 工作记忆（长期记录）
- ✅ 统计数据（事件数量、类型分布）
- ✅ 成就里程碑
- ✅ Skills 使用记录
- ✅ 自动化任务列表

### 安全特性

- ✅ UTF-8 编码（带 BOM），避免中文乱码
- ✅ 本地处理，不涉及外部服务
- ✅ 自动过滤敏感信息
- ✅ 格式验证

## 使用方法

### 对话中触发

直接告诉 AI：
- "导出对话历史"
- "保存会话记录为 JSON"
- "生成对话摘要文件"

AI 会自动调用此 Skill。

### 选项

- **格式选择**：可指定导出 JSON/MD/TXT 或全部
- **日期范围**：可指定导出特定时间段的对话
- **事件过滤**：可按类型过滤事件
- **详细程度**：简洁模式 vs 完整模式

## 输出示例

导出后会生成以下文件：

```
对话历史_2026-03-25.json  # 结构化 JSON 数据
对话历史_2026-03-25.md    # Markdown 文档
对话历史_2026-03-25.txt    # 纯文本
```

## 文件编码

所有文件使用 **UTF-8-sig** 编码（带 BOM）：

- 避免 Windows 记事本打开乱码
- 避免 Excel 导入中文乱码
- 增强跨平台兼容性

## 数据结构

### JSON 格式示例

```json
{
  "conversation_history": {
    "metadata": {
      "export_date": "2026-03-25T13:35:00",
      "date_range": {
        "start": "2026-03-23",
        "end": "2026-03-25"
      },
      "workspace": "/path/to/workspace",
      "project": "AI情报日签"
    },
    "timeline": [...],
    "statistics": {...},
    "achievements": [...],
    "skills_summary": {...}
  }
}
```

### Markdown 格式示例

```markdown
# 对话历史摘要

## 元数据
- 导出日期：2026-03-25
- 时间范围：2026-03-23 至 2026-03-25
- 项目：AI情报日签

## 时间线
### 2026-03-23
- [10:25] Skills 安装：安装前沿信息类 Skills
...
```

## 注意事项

1. **隐私保护**
   - 自动过滤 API Keys、密码等敏感信息
   - 不导出完整对话内容，只保留摘要
   - 用户可手动编辑删除敏感信息

2. **性能**
   - 大量历史数据可能影响导出速度
   - 建议定期清理 7 天以上的工作记忆

3. **编码问题**
   - 始终使用 UTF-8 编码
   - 对于 Windows，使用 `utf-8-sig` 避免乱码

## 技术细节

### 依赖的工具

- `read_file` - 读取工作记忆文件
- `write_to_file` - 写入导出文件
- `list_dir` - 列出工作记忆目录

### 数据源

- `.workbuddy/memory/MEMORY.md` - 长期记忆
- `.workbuddy/memory/YYYY-MM-DD.md` - 日期日志
- `.workbuddy/automations/` - 自动化任务配置

### 无外部依赖

- ✅ 不使用外部 API
- ✅ 不依赖网络连接
- ✅ 完全本地处理

## 更新历史

- **v1.0** (2026-03-25) - 初始版本

## English Version

[English Documentation](README_EN.md)
