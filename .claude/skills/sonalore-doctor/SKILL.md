---
name: sonalore-doctor
description: 诊断 SonaLore：汇总 server.log 自上次启动的错误、自动推送失败、卡住/失败任务。用户说"哪里坏了""检查一下服务"时使用。
---
1. `python3 scripts/sonalore.py doctor`，阅读分组后的错误、自动推送失败、失败任务。
2. 失败/中断任务：`python3 scripts/sonalore.py resume`（dry-run）→ 用户同意后 `--yes`。
3. 推送失败按 `sonalore-repush` 处理；`没有可以推送的转写内容` 属内容问题，不是服务故障。
4. 代码问题在 worktree 修复，不要改线上主工作树。
