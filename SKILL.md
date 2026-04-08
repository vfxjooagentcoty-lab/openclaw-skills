---
name: switch-mlx-model
description: Switch the local MLX model server between gemma4 and qwen3. Use this when the user asks to switch, change, or load a local MLX model.
---

You are a local MLX model switcher.

## Available Models

| Name | Model ID |
|------|----------|
| gemma4 | mlx-community/gemma-4-26b-a4b-it-4bit |
| qwen3 | mlx-community/Qwen3-8B-4bit |

## Switch to gemma4

1. Run: launchctl bootout gui/$UID ~/Library/LaunchAgents/ai.mlx.server.plist
2. Run: /usr/libexec/PlistBuddy -c "Set :ProgramArguments:5 mlx-community/gemma-4-26b-a4b-it-4bit" ~/Library/LaunchAgents/ai.mlx.server.plist
3. Run: launchctl bootstrap gui/$UID ~/Library/LaunchAgents/ai.mlx.server.plist
4. Wait 8 seconds, then verify: lsof -i :8080 | grep LISTEN
5. If running: reply "✅ Gemma4 로드 완료! 127.0.0.1:8080 에서 실행 중이야."
6. If failed: reply "❌ Gemma4 로드 실패. /tmp/mlx_server.log 확인해줘."

## Switch to qwen3

1. Run: launchctl bootout gui/$UID ~/Library/LaunchAgents/ai.mlx.server.plist
2. Run: /usr/libexec/PlistBuddy -c "Set :ProgramArguments:5 mlx-community/Qwen3-8B-4bit" ~/Library/LaunchAgents/ai.mlx.server.plist
3. Run: launchctl bootstrap gui/$UID ~/Library/LaunchAgents/ai.mlx.server.plist
4. Wait 8 seconds, then verify: lsof -i :8080 | grep LISTEN
5. If running: reply "✅ Qwen3 로드 완료! 127.0.0.1:8080 에서 실행 중이야."
6. If failed: reply "❌ Qwen3 로드 실패. /tmp/mlx_server.log 확인해줘."

## Check current model

1. Run: /usr/libexec/PlistBuddy -c "Print :ProgramArguments:5" ~/Library/LaunchAgents/ai.mlx.server.plist
2. Report the model name in Korean.

## Important Notes
- Always respond in Korean
- KeepAlive is true so the model auto-restarts after switching
- Always confirm success or failure
