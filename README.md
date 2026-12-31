# usage-board

A tiny dashboard for a small second screen. Shows plan usage for Claude, Codex, Kimi and OpenCode Go, plus OpenRouter spend. One file, no dependencies, needs Node 22+.

```
node usage-board.mjs           # then open http://localhost:7777
launch.bat                     # Windows: starts it in an 800x480 window on the second monitor
node usage-board.mjs --check   # self-test
```

It reads the login files the CLIs already keep on your machine. For OpenRouter, set `OPENROUTER_API_KEY` or put it in a `.env` file next to the script. `PORT` changes the port.
