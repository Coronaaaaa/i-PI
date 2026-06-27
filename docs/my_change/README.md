# my_change — 本 fork 对上游的所有改动记录

> 目录规则：每次改动以 `YYYY-MM-DD_简要描述/` 命名，内含：
> - `CHANGE.md` — 改动清单（位置/原作用/改了什么/预期效果/实际效果/测试日期）
> - `RATIONALE.md` — 想法来源、灵感、参考资料（URL + 关键代码/文件）
> - 可选：`DIFF.patch` — 实际 diff

---

## 改动索引

| 日期 | 描述 | 状态 |
|------|------|------|
| 2026-06-27 | 白名单 PI.md — context file 发现从 AGENTS.md/CLAUDE.md 改为 PI.md | ✅ 已验证 |

---

## 上游合并规则

### 何时触发合并
- 上游发布新版本时，`git fetch upstream && git merge upstream/main`
- 每次 Pi 更新（`pi update --self`）前检查是否需要同步

### 冲突文件（高概率）
| 文件 | 冲突原因 | 处理策略 |
|------|----------|----------|
| `packages/coding-agent/src/core/resource-loader.ts` | candidates 数组在多处重构 | 保留 `["PI.md","PI.MD"]`，合并其他上游改动 |
| `packages/coding-agent/src/core/tools/read.ts` | COMPACT_RESOURCE_FILE_NAMES | 同上 |
| `packages/coding-agent/src/cli/args.ts` | 仅 help 文字差异 | 优先保留 PI.md 文案 |

### 合并流程
1. `git fetch upstream` 获取上游最新
2. `git merge upstream/main`（大概率有冲突）
3. 冲突文件按"保留 PI.md 白名单 + 接受上游其他改动"原则手动合并
4. 验证：检查 `loadContextFileFromDir` 中 candidates 为 `["PI.md","PI.MD"]`
5. `npm run build` 构建，测试 `pi` 启动是否正常
6. 更新 `my_change/` 下对应改动记录
7. 同步 dist JS 到 npm 安装路径

### 不 merge 的场景
- 如果只是 patch 版本（0.80.x），改动文件不涉及上面三个文件 → 直接 merge
- 如果上游把 AGENTS.md 发现逻辑移到了别的文件 → 追踪新位置并同步修改
