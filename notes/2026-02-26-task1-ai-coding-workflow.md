# 任务1：顶尖程序员如何利用 AI（可直接套用）

## 结论
高产工程师已经不再把 AI 当“补全工具”，而是当“分层协作系统”：
- 编辑器内：高速补全与局部改写（Cursor/Copilot）
- 终端/仓库级：跨文件改动、重构、脚本化执行（Claude Code/Aider/Devin）
- 规则文件：把项目规范写死，降低跑偏概率（AGENTS.md/项目规则文件）

## 可执行工作流（你今天就能照做）
1. **先写规则文件**（你现在已经有 MEMORY.md + AGENTS.md，可继续强化项目规则）
2. **任务拆分为三层**：
   - L1：单文件改动（交给 IDE Agent）
   - L2：多文件重构（交给终端 Agent）
   - L3：验收与回归（人类 + 测试）
3. **每次改动固定模板**：
   - 输入：目标 + 约束 + 不可改动项
   - 输出：计划（3-6条）→ 改动 → 测试 → 风险
4. **把“可验证”放前面**：优先让 AI 做可快速验收的任务（脚本、重构、测试补齐）

## 你的定制建议（前端 3D/GIS）
- 建立 `GIS_PLAYBOOK.md`：沉淀坐标系、瓦片源、性能预算、渲染约束。
- AI 先产出“最小可视化 + 性能基线（FPS/内存）”，再叠功能。
- 每个新地图功能都要求 AI 同步生成“降级方案”（低端机/弱网）。

## 参考来源
- Addy Osmani: https://addyosmani.com/blog/ai-coding-workflow/
- 工具对比与实践综述（检索项）：
  - https://www.faros.ai/blog/best-ai-coding-agents-2026
  - https://www.qodo.ai/blog/best-ai-coding-assistant-tools/
