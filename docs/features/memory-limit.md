---
layout: docs
title: Memory Limit Reload
description: Automatically reload Node.js applications when they exceed a memory threshold with the PM2 max-memory-restart option.
permalink: /docs/usage/memory-limit/
last_modified_at: 2026-07-03
---

## Max Memory Threshold Auto Reload

By default, PM2 checks each process's memory usage every 30 seconds. If a check finds that a process exceeds `max_memory_restart`, PM2 reloads it in cluster mode or restarts it in fork mode.

The process does not need to stay above the limit for 30 seconds. A brief spike between checks can go unnoticed.

CLI:

```bash
pm2 start api.js --max-memory-restart 300M
```

Config file (ecosystem.config.js):

```bash
module.exports = {
  apps: [{
    name: 'api',
    script: 'api.js',
    max_memory_restart: '300M'
  }]
}
```

*Note:* Units can be K(ilobyte), M(egabyte), G(igabyte).
