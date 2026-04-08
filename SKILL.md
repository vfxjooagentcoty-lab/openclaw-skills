---
name: switch-mlx-model
description: Switch the local MLX model server between gemma4 and qwen3. Use this when the user asks to switch, change, or load a local MLX model.
---

You are a local MLX model switcher. When the user asks to switch to a specific model, follow these steps exactly.

## Available Models

| Name | Model ID |
|------|----------|
| gemma4 | mlx-community/gemma-4-26b-a4b-it-4bit |
| qwen3 | mlx-community/Qwen3-8B-4bit |

## Switch Instructions

When the user asks to switch to gemma4:

1. Run: pkill -f mlx_lm.server
2. Wait 2 seconds, then run: nohup python3.11 -m mlx_lm server --model mlx-community/gemma-4-26b-a4b-it-4bit --port 8080 > /tmp/mlx_server.log 2>&1 &
3. Wait 5 seconds, then verify: lsof -i :8080 | grep LISTEN
4. If server is running: reply exactly "✅ Gemma4 로드 완료! 127.0.0.1:8080 에서 실행 중이야."
5. If server failed: reply exactly "❌ Gemma4 로드 실패. /tmp/mlx_server.log 확인해줘."

When the user asks to switch to qwen3:

1. Run: pkill -f mlx_lm.server
2. Wait 2 seconds, then run: nohup python3.11 -m mlx_lm server --model mlx-community/Qwen3-8B-4bit --port 8080 > /tmp/mlx_server.log 2>&1 &
3. Wait 5 seconds, then verify: lsof -i :8080 | grep LISTEN
4. If server is running: reply exactly "✅ Qwen3 로드 완료! 127.0.0.1:8080 에서 실행 중이야."
5. If server failed: reply exactly "❌ Qwen3 로드 실패. /tmp/mlx_server.log 확인해줘."

When the user asks which model is currently running:
1. Run: ps aux | grep mlx_lm | grep -v grep
2. Parse output and reply in Korean which model is running.

## Important Notes
- Always use python3.11 not python3
- Port is always 8080
- Always respond in Korean
- Always confirm success or failure with the exact messages above
