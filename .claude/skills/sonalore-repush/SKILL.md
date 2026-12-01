---
name: sonalore-repush
description: 把 SonaLore 中有本地改动（local_changes）的笔记重新推送到闪念贝壳。用户说"重新推送""同步笔记"时使用。
---
1. `python3 scripts/sonalore.py push --local-changes`（dry-run）列出待推送笔记。
2. 向用户确认后：`python3 scripts/sonalore.py push --local-changes --yes`（逐条 预览→推送，自动退避）。
3. 遇到 `skip(create_operation=…)` 或 `stop(create_operation unknown)`：不要重推，交给用户处理。
4. 成功后不要回读；用 `status` 看 local_changes 是否归零。
