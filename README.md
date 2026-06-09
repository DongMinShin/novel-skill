# Novel Creator Plugin

完整的小说创作工作流插件，提供从灵感到完稿的全流程管理。

## 功能特性

### Skills（技能）
- **novel-writing** - 核心创作工作流（灵感→设定→大纲→正文→追踪）
- **techniques** - 技法库（角色塑造、情节构造、正文写作、反面教材）
- **rules** - 规则库（去AI味、检查规则、质量规则、输出规则）
- **decoupled** - 去耦合组件（角色特点分类、情节元素分类）

### Agents（代理）
- **outline-generator** - 自动生成章节大纲
- **consistency-checker** - 检查情节、角色、时间线一致性
- **quality-reviewer** - 审查写作质量，提供优化建议

### Hooks（钩子）
- **auto-save** - 保存正文时自动更新追踪文件
- **context-tracker** - 检测上下文变化，提醒更新摘要

### MCP（外部服务）
- **ai-service** - 集成AI API（支持Claude、OpenAI、本地模型等）

## 安装

```bash
# 从本地目录安装
claude plugin install /path/to/novel-creator

# 或从GitHub安装
claude plugin install github:fnb12/claude-novel-skills
```

### 依赖安装

MCP服务器需要Node.js依赖。安装插件后，需要在scripts目录下运行：

```bash
cd scripts
npm install
```

**系统要求：**
- Node.js >= 18.0.0
- Bash（用于钩子脚本，Windows用户需要Git Bash或WSL）

## 使用方法

### 触发方式

1. **命令触发**：
   - `/novel` - 进入创作系统
   - `/写作` - 开始写作
   - `/灵感` - 灵感收集
   - `/大纲` - 大纲生成
   - `/正文` - 正文写作

2. **自动检测**：
   - 检测到小说创作场景时自动激活
   - 保存正文文件时自动更新追踪文件
   - 上下文变化时提醒更新摘要

### 工作流程

1. **灵感阶段**：收集和整理想法
2. **设定阶段**：建立世界观和角色设定
3. **大纲阶段**：生成章节大纲和情节结构
4. **正文阶段**：按章节撰写正文
5. **追踪阶段**：维护上下文摘要和写作反馈

## 配置

### AI服务配置

在 `.mcp.json` 中配置AI服务：

```json
{
  "mcpServers": {
    "ai-service": {
      "command": "node",
      "args": ["${CLAUDE_PLUGIN_ROOT}/scripts/ai-service.js"],
      "env": {
        "AI_PROVIDER": "claude",
        "API_KEY": "${API_KEY}"
      }
    }
  }
}
```

支持的AI服务：
- Claude（Anthropic）
- OpenAI（GPT）
- 本地模型（Ollama等）

### 钩子配置

在 `hooks/hooks.json` 中配置钩子：

```json
{
  "PostToolUse": [
    {
      "matcher": "Write",
      "hooks": [
        {
          "type": "command",
          "command": "bash ${CLAUDE_PLUGIN_ROOT}/hooks/scripts/auto-save.sh",
          "timeout": 30
        }
      ]
    }
  ]
}
```

## 目录结构

```
novel-creator/
├── .claude-plugin/
│   └── plugin.json          # 插件清单
├── skills/
│   ├── novel-writing/       # 核心创作技能
│   │   └── SKILL.md
│   ├── techniques/          # 技法库
│   │   └── SKILL.md
│   ├── rules/               # 规则库
│   │   └── SKILL.md
│   └── decoupled/           # 去耦合组件
│       └── SKILL.md
├── agents/
│   ├── outline-generator.md
│   ├── consistency-checker.md
│   └── quality-reviewer.md
├── hooks/
│   ├── hooks.json
│   └── scripts/
├── scripts/                 # 辅助脚本
└── README.md
```

## 依赖

- Claude Code CLI
- Node.js（用于MCP服务器）
- Bash（用于钩子脚本）

## 许可证

MIT License

## 贡献

欢迎提交Issue和Pull Request！

## 更新日志

### v1.0.0
- 初始版本
- 完整的创作工作流
- 全套组件支持
