# 语音与 WhaleLife 守护

whale-watch.ps1 与 whalelife-monitor 同步，检查宿主和本地 Edge TTS。不要重复注册守护任务。voice-idle-watch.ps1 处理 Breeze 闲置释放，核对监听进程并保护活动连接，与 studio-image 同步。Edge TTS 默认目录 D:\openai-edge-tts，端口 5050。安装器不启动任何服务。

定时检查与登录检查共用互斥锁。脚本会将重启失败或达到重启上限的结果返回给计划任务。

## 安装与恢复

2026.12.20 社区修改版，源自 [WhaleLife](https://github.com/iinukami/whalelife)。请保留许可与来源说明。对照版本为 core 0.1.16、gallery 0.1.4、vision 0.5.0、QQ 0.26.0、群聊 0.6.10、Studio 0.2.26。其他版本先手工合并。旧版本可在 before-20261220 标签查看。

下载本仓库 main 或 zip 分支内的模块压缩包，完整解压。在目录中打开 Windows PowerShell。先预检，再停止受影响的程序并应用。默认目录为 D:\whalelife 和 D:\ComfyUI。可用 -Root 和 -ComfyRoot 指定目标，启动器内置路径需另行核对。

```powershell
.\apply.ps1 -DryRun
.\apply.ps1
.\verify.ps1
```

manifest.json 列出源文件、安装位置和已知版本哈希。发现未知版本会停止，不要绕过检查。脚本会备份改动文件到鲸鱼根目录下的 backups 并输出路径。需要回滚时先停止相关程序，再运行 .\apply.ps1 -Restore '对应备份目录'。多模块按安装逆序恢复。校验只能检查一致性，不能证明文件来源。安装后重新启动对应进程。

## 对应文件

| 仓库文件 | 安装位置 |
|---|---|
| voice-idle-watch.ps1 | voice-idle-watch.ps1 |
| whale-watch-once.vbs | whale-watch-once.vbs |
| whale-watch.ps1 | whale-watch.ps1 |
| 停止语音引擎.bat | 停止语音引擎.bat |
| 启动语音守护.vbs | 启动语音守护.vbs |
