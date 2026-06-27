# RATIONALE — 为什么做白名单 PI.md

## 问题

Pi 默认从 cwd 向上扫描 `AGENTS.md` 和 `CLAUDE.md` 作为上下文文件。  
CLAUDE.md 是 Claude Code 的项目指令格式，AGENTS.md 是多 agent 共享格式。

**痛点**：

1. CLAUDE.md 和 AGENTS.md 的目的重叠——不同 agent 往同一个文件写指令，互相污染
2. 每个 agent 都有自己的约定格式，但 Pi 会加载所有格式，导致不该出现的指令被注入
3. 即使通过 `-nc` 禁用后由 pi-md 扩展重新注入，也是"先加载再剥离"的浪费

## 方案对比

| 方案 | 优点 | 缺点 |
|------|------|------|
| A. 不改源码，只用 `-nc` + pi-md | 不碰上游 | `-nc` 需要每次都加；pi-md 剥离逻辑复杂且 bug 多 |
| B. 改源码，只加载 PI.md | 从根源解决；无需 `-nc`；pi-md 大幅简化 | 上游更新时需要手动合并 |
| C. 通过扩展 API 拦截 | 不改源码 | Pi 的 context 发现阶段在扩展加载之前，没有对应事件 |

**选择 B**——一次成本，永久收益。

## 灵感来源

### 1. Pi 自身的设计哲学

Pi 的口号是 "minimal agent harness"，文档强调 `AGENTS.md` 用于"project-specific instructions"。  
但 Pi 同时加载 CLAUDE.md 是出于兼容性考虑，不是为了功能需要。

**参考**：`pi-mono/packages/coding-agent/src/core/resource-loader.ts` 的原始实现：
```typescript
// 原始代码（Pi v0.78-v0.80.2）
const candidates = ["AGENTS.md", "AGENTS.MD", "CLAUDE.md", "CLAUDE.MD"];
```

### 2. Claude Code 的 CLAUDE.md 机制

- 仓库：`https://github.com/anthropics/claude-code`
- Claude Code 只加载 `CLAUDE.md`，不加载 `AGENTS.md`
- 结论：格式隔离是正确的——每个 agent 有自己的文件

### 3. pi-md 扩展的原始作者思路

- 仓库：`https://github.com/w-winter/dot314` → `packages/pi-md-export`（/md 导出命令）
- 以及自己写的 pi-md.ts（PI.md 约定文件加载器）
- pi-md 的 README 明确提出"彻底隔离 CLAUDE.md 和 AGENTS.md（全局除外）"
- 但实现方式是通过 `before_agent_start` 事件剥离，属于事后补救
- 思路正确，实现路径错误（应该从源头阻止，而不是事后剥离）

### 4. 第一性原理推导

- Pi 发现 context file → 加载 → 构建 prompt → agent 使用
- 在第一步就控制文件名单，是最简方案
- 事后剥离（pi-md 原方案）涉及：扩展加载时机、事件传递、正则匹配、反斜杠转换、prompt 修改是否被接受……每一环都可能出错
- 实际排查证实了这个判断：pi-md 的 promp 剥离在 Windows 上因反斜杠转换问题完全失效

## 架构示意

```
改前（事后剥离方案）：
  Pi 启动 → scan AGENTS.md + CLAUDE.md → 读到内容 → 构建 prompt
    → 加载扩展 → pi.md 的 before_agent_start → 正则剥离 CLAUDE.md → ❌反斜杠bug

改后（源头阻止方案）：
  Pi 启动 → scan PI.md → 读到内容 → 构建 prompt ✅
  Pi 启动 → skip AGENTS.md ❌（从未读取）
  Pi 启动 → skip CLAUDE.md ❌（从未读取）
  → .pi/PI.md 由 pi-md 补充注入（Pi 不扫描子目录）
```
