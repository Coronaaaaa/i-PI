# CHANGE — 白名单 PI.md

**日期**：2026-06-27  
**测试日期**：2026-06-27  
**版本**：基于 pi v0.80.2

---

## 改动清单

### 1. Pi 源码 — context file 发现逻辑

**位置**：`packages/coding-agent/src/core/resource-loader.ts` → `loadContextFileFromDir()`  
**原作用**：从目录中扫描 AGENTS.md/CLAUDE.md 作为项目上下文文件  
**改动**：

```diff
- const candidates = ["AGENTS.md", "AGENTS.MD", "CLAUDE.md", "CLAUDE.MD"];
+ const candidates = ["PI.md", "PI.MD"];
```

**预期**：Pi 启动时只发现 PI.md，CLAUDE.md 和 AGENTS.md 从未被读取  
**实际**：✅ 生效。`[Context]` 显示 PI.md 而非 AGENTS.md/CLAUDE.md

---

### 2. Pi 源码 — read 工具资源文件名单

**位置**：`packages/coding-agent/src/core/tools/read.ts` → `COMPACT_RESOURCE_FILE_NAMES`  
**原作用**：read 工具在压缩（compaction）时识别哪些是"资源文件"  
**改动**：

```diff
- const COMPACT_RESOURCE_FILE_NAMES = new Set(["AGENTS.md", "AGENTS.MD", "CLAUDE.md", "CLAUDE.MD"]);
+ const COMPACT_RESOURCE_FILE_NAMES = new Set(["PI.md", "PI.MD"]);
```

**预期**：压缩时正确识别 PI.md 为资源文件  
**实际**：✅ 同步更新，与 resource-loader 保持一致

---

### 3. Pi 源码 — CLI help 文案

**位置**：`packages/coding-agent/src/cli/args.ts` → `--no-context-files` 帮助文字  
**原作用**：CLI 帮助文本描述  
**改动**：

```diff
- --no-context-files, -nc        Disable AGENTS.md and CLAUDE.md discovery and loading
+ --no-context-files, -nc        Disable PI.md discovery and loading
```

**预期**：help 文字反映实际行为  
**实际**：✅ 文案同步

---

### 4. 全局配置文件重命名

**位置**：`~/.pi/agent/AGENTS.md` → `~/.pi/agent/PI.md`  
**原作用**：全局 Pi 指令文件（AGENTS.md 格式）  
**改动**：重命名为 PI.md，统一约定  
**预期**：Pi 自动发现为全局 PI.md  
**实际**：✅ Pi 原生发现逻辑自动识别 `~/.pi/agent/PI.md`

---

### 5. pi-md 扩展简化

**位置**：`E:\PI\Extension\pi-md\pi-md.ts`  
**原作用**：剥离 CLAUDE.md/AGENTS.md 注入 + PI.md 注入  
**改动**：去掉全部剥离逻辑，仅保留：
- `.pi/PI.md` 注入（Pi 不扫描 `.pi/` 子目录）
- `-nc` 场景下全局 PI.md 补入  
**预期**：代码量减半，职责清晰  
**实际**：✅

---

### 6. 运行环境（dist JS）

**位置**：`C:\Users\28268\AppData\Roaming\npm\node_modules\@earendil-works\pi-coding-agent\dist\core\`
| 文件 | 改动 |
|------|------|
| `resource-loader.js` | candidates → PI.md |
| `tools/read.js` | COMPACT_RESOURCE_FILE_NAMES → PI.md |
| `cli/args.js` | help 文字 → PI.md |

**预期**：npm 安装的 Pi 运行时立即生效  
**实际**：✅

---

### 7. 配置文件清理

**位置**：`~/.pi/agent/settings.json`  
**改动**：移除已删除的 `superpowers.ts` 扩展引用  
**预期**：干净启动  
**实际**：✅

---

### 8. PowerShell Profile

**位置**：`~\Documents\WindowsPowerShell\Microsoft.PowerShell_profile.ps1`  
**原作用**：`pi` 别名附加 `-nc` 标志  
**改动**：去掉 `-nc`（Pi 自身已不加载 CLAUDE.md/AGENTS.md）  
**预期**：`pi` 启动与裸命令一致，不再需要 `-nc`  
**实际**：✅
