---
name: sonalore-today
description: 今日课程：检查 SonaLore 状态，列出待导入课次，导入并跟踪到完成，汇报结果。用户说"今天的课""导入课程""处理今日课程"时使用。
---
1. `python3 scripts/sonalore.py status`：确认服务正常、无卡住任务。
2. `python3 scripts/sonalore.py pending`：展示待导入列表与被隐藏项（及原因）给用户。
3. 列表非空且用户已授权 → `python3 scripts/sonalore.py import --yes`。
4. `python3 scripts/sonalore.py follow`：等待摘要/精修/导入结束。
5. `python3 scripts/sonalore.py status` 汇报：新增笔记、失败项。失败可用 `resume --yes`。
笔记推送由自动队列完成，不要手动重推；不要打印任何密钥。
