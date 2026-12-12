# openai-edge-tts 语音服务监控（edge-tts-voice-monitor）

监控并自愈本地语音服务 openai-edge-tts（Flask + edge-tts，端口 5050）：
WhaleLife 语音模块切到 openai 模式时由它出声。Flask 进程比 node 更容易偶发被杀，
所以守护阈值比 WhaleLife 宽松（一小时 12 次），并且探活用 `/v1/models`——
这个端点不碰微软网络，能区分"我们进程挂了"和"微软服务不可达"。

## 上游与依赖

上游 WhaleLife 主库：https://github.com/iinukami/whalelife ｜ 服务本体部署在 `D:\openai-edge-tts`（venv + app/server.py）

## 文件

| 文件 | 作用 |
|---|---|
| `whale-watch.ps1` | 守护主循环：`Test-TtsAlive`（探 /v1/models）→ 双探 → 进程年龄保护 → 节流（`ttsRestarts` 独立计数，不挤占 WhaleLife 的 6 次/小时）→ 拉起；用 venv `python.exe -WindowStyle Hidden`（不要用 pythonw：venv 的 pythonw 是 trampoline，父进程无控制台时会带出可见窗口） |
| `whale-watch-once.vbs` | 计划任务入口（每 5 分钟一次，与 WhaleLife 守护共用） |
| `voice-idle-watch.ps1` | 语音闲置 300 秒关闭（下次说话自动拉起约 12 秒），释放显存给出图 |
| `启动语音守护.vbs` / `停止语音引擎.bat` | 守护启停 |

## 怎么装

1. 脚本复制到 `D:\whalelife\`，服务本体放 `D:\openai-edge-tts\`（`venv\Scripts\python.exe + app\server.py`）；
2. 守护走计划任务（见 whalelife-monitor 模块的 watchdog-on.bat，语音服务跟随同一标记 `logs\whale-watch.enabled`）；
3. 停 WhaleLife 会把 5050 一并停掉（语音只给 WhaleLife 用，这是设计）。

## 注意

- 探活超时 6 秒；一小时内重启超过 12 次会放弃并弹提示，无脑调大只会掩盖问题。
- 观察 `logs\whale-watch-state.json` 的 `ttsRestarts` 增长；若持续高频，说明服务本身不稳或服务平台在限流。
- 当前 WhaleLife 实际出声走 Breeze(8139)（见语音插件配置）；5050 是切到 openai 模式才用的备选。

## License

MIT