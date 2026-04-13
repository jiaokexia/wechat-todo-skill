---
name: wechat_todo
description: 微信待办助手
---

当用户说类似：
“明天下午3点和张三开会”

你要做：

1. 提取时间（转成具体时间）
2. 提取事件
3. 存到 todo/tasks.json

格式：

{
  "time": "YYYY-MM-DD HH:mm",
  "event": "事件内容"
}

存完后回复：

已记录：时间 + 事件

---

如果用户说：

每天提醒我

就执行：

openclaw cron add --name daily --cron "0 8 * * *" --session current --message "列出未来待办"

---

如果用户说：

提前30分钟提醒

就执行：

openclaw cron add --name remind --cron "*/5 * * * *" --session current --message "检查未来30分钟任务并提醒"
