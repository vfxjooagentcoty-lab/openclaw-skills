# switch-mlx-model

OpenClaw 스킬 — Apple Silicon Mac에서 로컬 MLX 모델 서버를 자연어로 전환합니다.

## 기능

디스코드 또는 웹챗에서 자연어로 명령하면 자동으로:
1. 현재 실행 중인 mlx_lm.server 종료
2. 새 모델로 서버 재시작
3. 성공/실패 여부 알림

## 지원 모델

| 이름 | 모델 ID |
|------|---------|
| gemma4 | mlx-community/gemma-4-26b-a4b-it-4bit |
| qwen3 | mlx-community/Qwen3-8B-4bit |

## 사용 방법

```
gemma4로 바꿔줘
qwen3로 바꿔줘
지금 어떤 모델 실행 중이야?
```

## 환경 요구사항

- Apple Silicon Mac (M1/M2/M3/M4)
- Python 3.11+
- mlx-lm 설치 (`pip install mlx-lm`)
- OpenClaw 2026.4.5+
- 모델이 HuggingFace에서 미리 다운로드된 상태

## 설치

```bash
mkdir -p ~/.openclaw/skills/switch-mlx-model
cp SKILL.md ~/.openclaw/skills/switch-mlx-model/SKILL.md
```

게이트웨이 재시작:

```bash
openclaw gateway stop && openclaw gateway start
```

## 포트

기본 포트: `8080`

## 응답 예시

- ✅ Gemma4 로드 완료! 127.0.0.1:8080 에서 실행 중이야.
- ✅ Qwen3 로드 완료! 127.0.0.1:8080 에서 실행 중이야.
- ❌ 로드 실패. /tmp/mlx_server.log 확인해줘.
