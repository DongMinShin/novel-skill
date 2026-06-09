# Novel Creator Plugin - 测试指南

## 测试准备

### 1. 安装依赖
```bash
cd C:/Users/fnb12/claude-novel-skills-plugin/scripts
npm install
```

### 2. 本地测试安装
```bash
# 使用 --plugin-dir 参数测试
claude --plugin-dir C:/Users/fnb12/claude-novel-skills-plugin
```

## 测试清单

### Skills（技能）测试

#### 1. novel-writing 技能
- [ ] 输入 `/novel` 命令，验证技能加载
- [ ] 输入 "我想写一本新小说"，检查是否触发灵感阶段
- [ ] 输入 "继续写小说"，检查会话恢复流程

#### 2. techniques 技能
- [ ] 输入 "角色塑造"，验证技法库加载
- [ ] 输入 "plot construction"，检查英文触发
- [ ] 请求 "给我一些写作技巧"，检查响应

#### 3. rules 技能
- [ ] 输入 "去AI味"，验证规则加载
- [ ] 输入 "检查规则"，检查质量规则
- [ ] 请求 "如何避免AI写作模式"，检查响应

#### 4. decoupled 技能
- [ ] 输入 "角色特点"，验证组件加载
- [ ] 输入 "情节元素"，检查去耦合组件
- [ ] 请求 "帮我构建角色"，检查组件应用

### Agents（代理）测试

#### 1. outline-generator 代理
- [ ] 输入 "生成大纲"，验证代理触发
- [ ] 输入 "帮我规划章节结构"，检查大纲生成
- [ ] 请求 "create chapter outline"，检查英文触发

#### 2. consistency-checker 代理
- [ ] 输入 "检查一致性"，验证代理触发
- [ ] 输入 "验证情节逻辑"，检查一致性检查
- [ ] 请求 "我的故事线有问题吗"，检查代理响应

#### 3. quality-reviewer 代理
- [ ] 输入 "审查写作质量"，验证代理触发
- [ ] 输入 "帮我看看写得怎么样"，检查质量审查
- [ ] 请求 "improve my writing"，检查英文触发

### Hooks（钩子）测试

#### 1. PostToolUse 钩子
- [ ] 保存一个章节文件（正文/[小说名]/第XX章.txt）
- [ ] 检查是否提示更新追踪文件
- [ ] 验证追踪文件建议的准确性

#### 2. PreToolUse 钩子
- [ ] 读取或编辑小说文件
- [ ] 检查是否加载项目上下文
- [ ] 验证上下文信息的准确性

#### 3. Stop 钩子
- [ ] 完成一个写作任务
- [ ] 检查是否提示更新追踪文件
- [ ] 验证追踪文件状态检查

### MCP（外部服务）测试

#### 1. AI服务连接
- [ ] 配置环境变量（AI_PROVIDER, API_KEY）
- [ ] 验证MCP服务器启动
- [ ] 测试AI生成功能

#### 2. 工具测试
- [ ] 使用 `generate_chapter` 工具
- [ ] 使用 `expand_scene` 工具
- [ ] 使用 `improve_dialogue` 工具
- [ ] 使用 `suggest_title` 工具
- [ ] 使用 `check_consistency` 工具

## 调试技巧

### 启用调试模式
```bash
claude --debug --plugin-dir C:/Users/fnb12/claude-novel-skills-plugin
```

### 查看已加载的钩子
在Claude Code中输入：
```
/hooks
```

### 检查MCP服务器状态
在Claude Code中输入：
```
/mcp
```

### 查看代理列表
在Claude Code中输入：
```
/agents
```

## 常见问题

### 1. 钩子不触发
- 检查hooks.json格式是否正确
- 验证事件名称是否有效（PreToolUse, PostToolUse, Stop等）
- 确认matcher模式匹配工具名称

### 2. MCP服务器启动失败
- 确认已运行 `npm install`
- 检查Node.js版本 >= 18.0.0
- 验证环境变量配置

### 3. 技能不加载
- 确认SKILL.md文件存在且格式正确
- 检查YAML前置元数据（name, description, version）
- 验证触发短语是否匹配用户输入

### 4. 代理不触发
- 检查description字段是否包含触发条件
- 验证"When to invoke"场景是否清晰
- 确认触发短语匹配用户查询

## 测试报告模板

### 测试日期：____
### 测试环境：____

#### 功能测试结果
- [ ] Skills: 4/4 通过
- [ ] Agents: 3/3 通过
- [ ] Hooks: 3/3 通过
- [ ] MCP: 1/1 通过

#### 发现的问题
1. ____
2. ____

#### 建议改进
1. ____
2. ____

#### 总体评价
____

## 下一步

测试完成后，可以：
1. 根据测试反馈改进插件
2. 添加更多功能组件
3. 发布到插件市场
4. 分享给其他创作者使用
