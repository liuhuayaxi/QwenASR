---
name: sonalore-backfill-audio
description: 补录课堂录音：把手头的音频文件作为指定课程/日期/时间的课次导入 SonaLore。用户说"补录""这个录音是某课"时使用。
---
1. 向用户确认：音频路径、课程名（须是资料库已有课程）、日期、开始/结束时间。
2. 先 dry-run：`python3 scripts/sonalore.py add-audio PATH --course 课程 --date YYYY-MM-DD --start HH:MM [--end HH:MM]`。
3. 确认后加 `--yes` 上传；服务端会拒绝未知课程和已存在的课次（不覆盖）。
4. `python3 scripts/sonalore.py follow` 等待转写与笔记完成。
