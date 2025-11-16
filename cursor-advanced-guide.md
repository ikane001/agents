# Cursor 高级使用指南

## 📚 目录
1. [基础功能回顾](#基础功能回顾)
2. [高级特性详解](#高级特性详解)
3. [Subagents 高级用法](#subagents-高级用法)
4. [工作流优化技巧](#工作流优化技巧)
5. [实战场景示例](#实战场景示例)
6. [性能优化建议](#性能优化建议)

---

## 基础功能回顾

你目前已经掌握的功能:
- ✅ **Rules**: 项目级规则设定 (`.cursorrules`)
- ✅ **Commands**: 自定义斜杠命令 (`.cursor/commands/`)
- ✅ **Hooks**: Git hooks 集成
- ✅ **Plan 模式**: 规划型对话
- ✅ **Auto 模式**: 自动执行

---

## 高级特性详解

### 1. 🎯 Subagents (子代理系统)

**你已经有 83 个专业子代理,但可能没有充分利用!**

#### 什么是 Subagents?
子代理是具有专业领域知识的 AI 助手,会在适当的场景下自动激活。

#### 配置位置
```bash
~/.cursor/agents/  # 或 ~/.claude/agents/
```

#### 如何使用?

**方式 1: 自动激活 (推荐)**
```
# Cursor 会根据上下文自动选择合适的 agent
"优化这个 React 组件的性能"  # 自动调用 frontend-developer
"审查这段代码的安全性"      # 自动调用 security-auditor
```

**方式 2: 显式调用**
```
"使用 code-reviewer 分析最近的改动"
"让 security-auditor 扫描漏洞"
"用 tdd-orchestrator 实现这个功能"
```

**方式 3: 多代理协作**
```
"用 backend-architect 设计 API，然后用 security-auditor 审查"
```

#### 模型分配策略
你的项目已经按复杂度分配了模型:
- **Haiku (11个)**: 快速任务 - SEO优化、快速搜索
- **Sonnet (46个)**: 标准开发 - 编程语言、测试、文档
- **Opus (22个)**: 复杂推理 - 架构设计、安全审计、AI/ML

💡 **技巧**: 在 frontmatter 中设置 `model: opus` 可以让该 agent 使用更强大的模型

---

### 2. 🔧 Context Management (上下文管理)

#### 2.1 @符号引用系统

**基础引用**
```
@filename.ts  # 引用单个文件
@folder/      # 引用整个文件夹
```

**高级引用**
```
@git           # 引用 git 状态和最近提交
@docs          # 引用项目文档
@web           # 搜索网络内容 (需要联网)
@codebase      # 搜索整个代码库
```

**符号级引用** (非常强大!)
```
@MyComponent   # 引用特定的组件/类/函数
@#TODO         # 引用所有 TODO 注释
@/api/         # 引用所有 API 路由
```

#### 2.2 智能上下文窗口

Cursor 会自动管理上下文,但你可以优化:

**最佳实践:**
- 🎯 使用 `.cursorignore` 排除不必要的文件
- 📝 将重要信息写在 `.cursorrules` 中
- 🗂️ 使用 context-manager agent 管理复杂上下文

```bash
# .cursorignore 示例
node_modules/
dist/
build/
*.log
.env*
coverage/
```

---

### 3. 🎨 Composer 模式 (高级对话)

**Composer 是 Cursor 的多文件编辑模式**

#### 启动方式
- 快捷键: `Cmd+I` (Mac) / `Ctrl+I` (Windows/Linux)
- 或者点击侧边栏的 Composer 图标

#### 强大功能

**1. 多文件同时编辑**
```
"重构用户认证系统:
1. 更新 auth.ts 的逻辑
2. 修改 user.model.ts 的字段
3. 调整 login.component.tsx 的 UI
4. 更新相关测试文件"
```

**2. 跨文件依赖追踪**
Composer 会自动识别文件间的依赖关系,智能地进行多文件修改

**3. 预览和应用**
- 可以预览所有改动
- 选择性地应用某些修改
- 支持 diff 查看

---

### 4. 💬 Chat Modes (对话模式)

#### Normal Mode (普通模式)
- 快速问答
- 代码解释
- 简单修改

#### Agent Mode (代理模式)
- 访问文件系统
- 执行命令
- 多步骤任务

#### Plan Mode (你已经在用)
- 先规划后执行
- 适合复杂任务
- 可以审查计划

**新发现: Agentic Mode (最强模式)**
```
设置 → Features → Enable Agentic Mode
```

**Agentic Mode 特性:**
- 🔄 自主决策和迭代
- 🔍 自动搜索和研究
- 🛠️ 智能工具选择
- 🎯 目标导向执行

---

### 5. 🎭 Custom Commands (自定义命令进阶)

你已经知道 commands 文件夹,但可以做更多!

#### 命令类型

**1. Simple Command (简单命令)**
```markdown
---
name: /review
description: 代码审查当前文件
---

请仔细审查当前文件,关注:
1. 代码质量和最佳实践
2. 潜在的 bug
3. 性能问题
4. 安全隐患
```

**2. Agent-Powered Command (子代理驱动命令)**
```markdown
---
name: /security-scan
description: 安全扫描
agent: security-auditor
---

对选中的代码进行全面安全审计,检查 OWASP Top 10 漏洞
```

**3. Multi-Agent Command (多代理协作命令)**
```markdown
---
name: /full-feature
description: 完整功能开发
---

请按以下流程开发功能:
1. @backend-architect 设计 API
2. @frontend-developer 实现 UI
3. @test-automator 编写测试
4. @security-auditor 安全审查
5. @code-reviewer 代码审查
```

**4. Template Command (模板命令)**
```markdown
---
name: /api-endpoint
description: 创建 REST API 端点
---

创建一个新的 API 端点:
- 路径: {{path}}
- 方法: {{method}}
- 认证: {{auth}}
- 功能: {{description}}

包含:
- Controller
- Service
- DTO/Schema
- 单元测试
- API 文档
```

#### 命令参数和交互
```markdown
---
name: /db-migrate
description: 数据库迁移
---

创建数据库迁移:
表名: {{table_name}}
操作类型: {{operation:select:create,alter,drop}}
字段: {{fields}}
```

---

### 6. 🔨 Cursor Rules 高级用法

`.cursorrules` 不仅仅是设置规则,还能:

#### 6.1 定义项目上下文
```markdown
# Project Context
这是一个基于 Next.js 14 的电商平台
- 使用 TypeScript + Tailwind CSS
- 状态管理: Zustand
- 数据库: PostgreSQL + Prisma
- 部署: Vercel

# Architecture Decisions
- 采用服务器组件优先策略
- API 路由使用 Route Handlers
- 认证使用 NextAuth.js
```

#### 6.2 设置代码风格
```markdown
# Code Style
- 函数组件使用箭头函数
- 优先使用 const
- 异步函数使用 async/await
- 错误处理必须包含具体错误信息
- 所有公共函数必须有 JSDoc 注释
```

#### 6.3 定义工作流
```markdown
# Workflow
开发新功能时:
1. 先用 tdd-orchestrator 设计测试
2. 实现功能代码
3. 运行测试确保通过
4. 用 code-reviewer 审查
5. 更新文档
```

#### 6.4 集成子代理
```markdown
# Agent Usage
- 后端开发使用 @backend-architect
- 前端开发使用 @frontend-developer
- 测试使用 @tdd-orchestrator
- 部署使用 @deployment-engineer
- 性能优化使用 @performance-engineer
```

#### 6.5 设置约束条件
```markdown
# Constraints
- 不要使用 any 类型
- 不要使用 console.log (使用 logger)
- 敏感信息必须使用环境变量
- 所有外部 API 调用必须有超时设置
- 数据库查询必须使用参数化
```

---

### 7. 🔍 Advanced Search & Navigation

#### 7.1 Codebase Search
```
Cmd+Shift+F (Mac) / Ctrl+Shift+F (Windows)
```

**搜索技巧:**
- 正则表达式搜索
- 按文件类型过滤
- 排除特定文件夹
- 大小写敏感/不敏感

#### 7.2 Symbol Search (符号搜索)
```
Cmd+T (Mac) / Ctrl+T (Windows)
```
快速跳转到类、函数、组件

#### 7.3 AI-Powered Search
在 Chat 中使用:
```
"找出所有处理用户认证的代码"
"定位性能瓶颈相关的代码"
"查找所有数据库查询逻辑"
```

---

### 8. 🚀 Terminal Integration (终端集成)

#### 内置终端增强
- Cursor 可以理解终端输出
- 可以自动修复错误
- 支持命令建议

**使用方式:**
1. 运行命令出错
2. 选中错误信息
3. 按 `Cmd+K` (Mac) / `Ctrl+K` (Windows)
4. 输入 "修复这个错误"

#### AI Terminal Commands
```bash
# 在 Chat 中
"生成一个复杂的 find 命令来查找所有未使用的组件"
"创建一个 shell 脚本来自动化部署流程"
```

---

### 9. 🎓 Cursor Tab (智能补全进阶)

#### 多行补全
Cursor Tab 不仅补全单行,还能:
- 补全整个函数
- 生成测试用例
- 补全 import 语句
- 生成类型定义

#### 自定义补全行为
```json
// settings.json
{
  "cursor.cpp.enable": true,
  "cursor.cpp.disabledLanguages": [],
  "cursor.cpp.contextLength": 2000
}
```

#### 补全优先级
Tab 会根据以下因素排序建议:
- 当前文件内容
- 项目代码风格
- `.cursorrules` 规则
- 相关文件内容

---

### 10. 🔗 Git Integration (Git 集成进阶)

#### AI-Powered Git
```
"生成这次改动的 commit message"
"审查 git diff"
"解释这个 merge conflict"
"创建 PR 描述"
```

#### Git Hooks with AI
你可以在 hooks 中使用 Cursor:
```bash
#!/bin/bash
# .git/hooks/pre-commit

# 使用 Cursor CLI 进行代码审查
cursor ai review --staged
```

---

## Subagents 高级用法

### 场景 1: TDD 工作流

**基础流程:**
```
1. "用 tdd-orchestrator 实现用户注册功能"
   → 自动规划测试策略
   
2. "用 test-automator 生成测试用例"
   → 生成失败的测试
   
3. "实现代码使测试通过"
   → 最小化实现
   
4. "用 code-reviewer 审查和重构"
   → 保持测试绿色的重构
```

**高级流程 (多代理协作):**
```
"完整 TDD 流程开发支付集成功能:
1. tdd-orchestrator 设计测试策略
2. payment-integration 提供最佳实践
3. test-automator 生成测试套件
4. backend-architect 实现服务逻辑
5. security-auditor 审查支付安全
6. code-reviewer 最终审查"
```

### 场景 2: 全栈功能开发

```markdown
"开发完整的博客文章管理功能"

自动协作流程:
- backend-architect: 设计 RESTful API
- database-admin: 设计数据库模式
- frontend-developer: 实现 React 组件
- ui-ux-designer: 优化用户体验
- test-automator: 生成测试套件
- security-auditor: 安全审查
- api-documenter: 生成 API 文档
```

### 场景 3: 性能优化

```
"优化电商网站性能"

自动协作:
- performance-engineer: 识别瓶颈
- database-optimizer: 优化查询
- frontend-developer: 代码分割和懒加载
- cloud-architect: CDN 和缓存策略
- observability-engineer: 设置监控
```

### 场景 4: 安全审计

```
"全面安全审计"

协作流程:
- security-auditor: 整体安全评估
- backend-security-coder: 后端安全
- frontend-security-coder: 前端安全
- mobile-security-coder: 移动端安全
- code-reviewer: 代码审查
- incident-responder: 应急预案
```

---

## 工作流优化技巧

### 1. 🎯 项目初始化工作流

**新项目启动:**
```markdown
1. 创建 .cursorrules 定义项目上下文
2. 设置 .cursorignore 排除无关文件
3. 创建自定义 commands (常用操作)
4. 配置 Git hooks
5. 引入相关 subagents
```

**模板示例:**
```bash
mkdir -p .cursor/commands
touch .cursorrules
touch .cursorignore

# 在 Chat 中
"帮我生成适合 Next.js + TypeScript 项目的 .cursorrules 配置"
"创建常用的 commands: /review, /test, /deploy"
```

### 2. 🔄 日常开发工作流

**推荐流程:**
```
8:00  开始工作
      ↓
      "用 @git 审查昨天的改动,总结进度"
      ↓
9:00  需求分析
      ↓
      "用 business-analyst 分析需求,拆解任务"
      ↓
10:00 架构设计
      ↓
      "用 backend-architect / frontend-developer 设计方案"
      ↓
11:00 TDD 实现
      ↓
      "用 tdd-orchestrator 实施 TDD 流程"
      ↓
15:00 代码审查
      ↓
      "用 code-reviewer 审查改动"
      ↓
16:00 测试和优化
      ↓
      "用 test-automator 补充测试"
      "用 performance-engineer 优化性能"
      ↓
17:00 提交和文档
      ↓
      "生成 commit message 和 PR 描述"
      "用 docs-architect 更新文档"
```

### 3. 🐛 Bug 修复工作流

```
1. 问题诊断
   "用 debugger 分析这个 bug: [错误信息]"
   "用 error-detective 查找根本原因"
   
2. 编写失败测试
   "用 test-automator 编写重现 bug 的测试"
   
3. 最小化修复
   "实现最小改动使测试通过"
   
4. 审查影响
   "用 code-reviewer 检查是否影响其他功能"
   
5. 预防措施
   "添加边界测试防止类似问题"
```

### 4. 🚀 上线部署工作流

```
1. 部署前检查
   "用 security-auditor 进行安全扫描"
   "用 performance-engineer 评估性能影响"
   "用 test-automator 确保测试覆盖率"
   
2. 部署准备
   "用 deployment-engineer 生成部署脚本"
   "用 devops-troubleshooter 检查配置"
   
3. 监控准备
   "用 observability-engineer 设置监控告警"
   "用 incident-responder 准备应急预案"
   
4. 文档更新
   "用 docs-architect 更新部署文档"
   "用 api-documenter 更新 API 文档"
```

---

## 实战场景示例

### 场景 A: 从零开发一个功能

**需求:** 用户注册和邮箱验证

**完整流程:**

```markdown
## Step 1: 需求分析和规划
"作为 business-analyst,帮我分析用户注册功能的需求,包括:
- 功能点列表
- 用户流程
- 数据模型
- API 端点设计"

## Step 2: 架构设计
"使用 backend-architect 设计:
- RESTful API 结构
- 数据库 schema
- 安全策略 (密码哈希,令牌管理)
- 错误处理"

"使用 frontend-developer 设计:
- 注册表单组件结构
- 状态管理方案
- 表单验证逻辑"

## Step 3: TDD 实现
"用 tdd-orchestrator 协调 TDD 流程:
1. 先编写后端 API 测试
2. 实现后端逻辑
3. 编写前端组件测试
4. 实现前端组件
5. 集成测试"

## Step 4: 安全审查
"用 security-auditor 审查:
- SQL 注入风险
- XSS 攻击防护
- CSRF 令牌
- 密码强度策略
- 邮件验证安全"

## Step 5: 性能优化
"用 performance-engineer 优化:
- 数据库查询性能
- 前端加载速度
- API 响应时间"

## Step 6: 文档生成
"用 api-documenter 生成 API 文档"
"用 docs-architect 生成用户文档"
```

### 场景 B: 重构遗留代码

**挑战:** 重构一个 2000 行的巨型文件

**策略:**

```markdown
## Step 1: 理解现有代码
"分析这个文件的功能和依赖关系"
"绘制架构图 (使用 mermaid-expert)"

## Step 2: 建立安全网
"用 test-automator 为现有代码生成特性测试"
"用 tdd-orchestrator 建立测试覆盖"

## Step 3: 渐进式重构
"用 legacy-modernizer 制定重构计划:
1. 提取小函数
2. 分离关注点
3. 引入类型系统
4. 模块化拆分"

## Step 4: 持续验证
每次重构后:
"运行测试套件确保功能不变"
"用 code-reviewer 审查改进质量"

## Step 5: 性能对比
"用 performance-engineer 对比重构前后性能"
```

### 场景 C: 紧急 Bug 修复

**情况:** 生产环境崩溃

**应急流程:**

```markdown
## Step 1: 快速诊断 (5分钟)
"用 incident-responder 分析错误日志:
[粘贴错误日志]"

"用 devops-troubleshooter 检查:
- 系统资源使用情况
- 最近的部署变更
- 依赖服务状态"

## Step 2: 临时缓解 (10分钟)
"建议临时缓解方案:
- 回滚?
- 限流?
- 降级?"

## Step 3: 根本原因分析 (30分钟)
"用 error-detective 深入分析:
[粘贴相关代码]"

"用 debugger 定位问题代码"

## Step 4: 编写修复 (1小时)
"用 tdd-orchestrator:
1. 编写重现 bug 的测试
2. 实现修复
3. 验证修复"

## Step 5: 审查和部署 (30分钟)
"用 security-auditor 快速安全审查"
"用 code-reviewer 审查代码质量"
"用 deployment-engineer 生成热修复部署脚本"

## Step 6: 事后分析
"用 incident-responder 编写事后报告"
"总结教训和改进措施"
```

---

## 性能优化建议

### 1. 减少上下文大小

**问题:** 上下文太大导致响应慢

**解决方案:**
```markdown
# .cursorignore
node_modules/
dist/
build/
.next/
coverage/
*.log
*.map
public/assets/
```

### 2. 精确引用文件

**❌ 不好的做法:**
```
"优化整个项目的性能"  # 太宽泛
```

**✅ 好的做法:**
```
"优化 @components/UserList.tsx 的渲染性能"  # 精确
```

### 3. 使用合适的模型

**任务复杂度匹配:**
- 简单任务 (改变量名) → Haiku
- 标准开发 (实现功能) → Sonnet  
- 复杂架构设计 → Opus

在 subagent 中设置:
```markdown
---
model: haiku  # 快速简单任务
---
```

### 4. 缓存和复用

**技巧:**
- 在同一个 Chat 中继续对话(保持上下文)
- 常用代码片段保存为 commands
- 建立项目知识库 (docs/)

### 5. 批量操作

**❌ 低效:**
```
"修改 file1.ts"
"修改 file2.ts"  
"修改 file3.ts"
```

**✅ 高效:**
```
"同时修改 @file1.ts @file2.ts @file3.ts,
统一更新 API 调用方式"
```

---

## 高级技巧总结

### 🎯 效率提升技巧

1. **智能文件引用**
   - 使用 `@文件名` 精确引用
   - 使用 `@codebase` 搜索整个项目
   - 使用 `@git` 查看改动历史

2. **多代理协作**
   - 一次请求调用多个专家
   - 让代理之间相互审查
   - 建立标准化工作流

3. **上下文优化**
   - 精心设计 .cursorrules
   - 使用 .cursorignore 排除噪音
   - 将重要信息保存在项目文档中

4. **自定义命令库**
   - 常用操作封装为命令
   - 结合 subagents 的命令
   - 模板化的命令

5. **Composer 模式**
   - 复杂重构用 Composer
   - 多文件修改用 Composer
   - 预览后再应用

### 🚀 工作流模式

**快速原型:**
```
Normal Mode + Composer → 快速迭代
```

**生产开发:**
```
Plan Mode + Subagents + TDD → 质量保证
```

**代码审查:**
```
Agent Mode + code-reviewer + security-auditor → 全面审查
```

**性能优化:**
```
Agentic Mode + performance-engineer → 自主优化
```

---

## 推荐学习路径

### 第一周: 强化基础
- [ ] 熟练掌握 `@` 引用系统
- [ ] 尝试所有对话模式
- [ ] 配置好 .cursorrules

### 第二周: 探索代理
- [ ] 每天尝试 3-5 个不同的 subagents
- [ ] 记录最有用的代理
- [ ] 建立个人常用代理列表

### 第三周: 自定义工作流
- [ ] 创建 5-10 个自定义 commands
- [ ] 设计项目特定的工作流
- [ ] 优化 .cursorignore

### 第四周: 高级特性
- [ ] 深入使用 Composer
- [ ] 尝试多代理协作
- [ ] 建立自动化流程

---

## 常见问题解答

### Q1: Subagent 没有自动激活?
**A:** 
- 更明确地描述任务类型
- 使用显式调用: "用 XXX agent ..."
- 检查 agent 文件是否在正确位置

### Q2: 响应速度慢?
**A:**
- 检查 .cursorignore 是否配置
- 减少一次引用的文件数量
- 使用更轻量的模型 (haiku)

### Q3: 代码质量不稳定?
**A:**
- 在 .cursorrules 中明确代码规范
- 使用 code-reviewer 审查
- 建立 TDD 工作流

### Q4: 如何保持代码风格一致?
**A:**
- 在 .cursorrules 中定义风格指南
- 使用 ESLint/Prettier 配置
- 每次改动后用 code-reviewer 检查

### Q5: 多人协作如何保持一致?
**A:**
- 团队共享 .cursorrules
- 统一的 commands 库
- 定期审查和更新规则

---

## 实用资源

### 官方文档
- [Cursor Documentation](https://docs.cursor.com)
- [Claude Code Documentation](https://docs.anthropic.com/claude/docs/claude-code)

### 社区资源
- Cursor Forum
- Discord Community
- GitHub Discussions

### 你的项目资源
- 83 个专业 subagents
- TDD 工作流示例
- 多代理协作模式

---

## 结语

Cursor 的强大之处在于:
1. **智能上下文** - 理解整个项目
2. **专业代理** - 83 个领域专家
3. **灵活工作流** - 适应不同场景
4. **持续进化** - 不断学习改进

**记住:** 
- 🎯 从简单开始,逐步深入
- 🔄 建立属于自己的工作流
- 📚 充分利用 subagents 的专业知识
- 🚀 不断实验和优化

**现在开始行动:**
1. 更新你的 .cursorrules
2. 创建第一个自定义 command
3. 尝试多代理协作
4. 建立 TDD 工作流

祝你开发效率 10x 提升! 🚀
