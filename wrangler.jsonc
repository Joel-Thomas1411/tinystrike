{
  "$schema": "./node_modules/wrangler/config-schema.json",
  "name": "tinystrike",
  "main": "worker/index.mjs",
  "compatibility_date": "2026-07-20",
  "workers_dev": true,
  "preview_urls": false,
  "observability": {
    "enabled": true
  },
  "assets": {
    "directory": ".",
    "binding": "ASSETS"
  },
  "vars": {
    "ALLOWED_ORIGINS": "https://workers.dev",
    "SEASON": "season-1",
    "RECONNECT_GRACE_MS": "120000"
  },
  "durable_objects": {
    "bindings": [
      {
        "name": "LEADERBOARD",
        "class_name": "LeaderboardDurableObject"
      },
      {
        "name": "ROOMS",
        "class_name": "RoomDurableObject"
      }
    ]
  },
  "exports": {
    "LeaderboardDurableObject": {
      "type": "durable-object",
      "storage": "sqlite"
    },
    "RoomDurableObject": {
      "type": "durable-object",
      "storage": "sqlite"
    }
  }
}
