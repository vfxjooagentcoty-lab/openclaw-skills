# yt-dlp-auto-subs

OpenClaw 스킬 — yt-dlp를 사용해 유튜브 영상의 자동 생성 자막(auto-subs)만 다운로드합니다. 영상/음성은 받지 않습니다.

## 기능

디스코드 또는 웹챗에서 유튜브 링크와 함께 자막을 요청하면 자동으로:
1. 요청한 언어(미지정 시 영어)로 자동 생성 자막 다운로드
2. 다운로드된 자막 파일 경로 안내
3. 실패 시(해당 언어 자막 없음, 잘못된 링크 등) 사유 안내

## 사용 방법

```
이 영상 영어 자막 받아줘 https://youtu.be/CQceR6HtxH0
이 영상 한국어 자막 다운로드해줘
자막 사용 가능한 언어 다 보여줘
```

## 내부 동작

기본 명령어:

```bash
yt-dlp --write-auto-subs --sub-langs en --skip-download "<url>"
```

- 언어를 지정하면 `--sub-langs`에 해당 언어 코드(예: `ko`)를 사용합니다.
- 여러 언어는 쉼표로 구분합니다 (`en,ko`).
- 모든 언어를 보려면 `--sub-langs all`을 사용합니다.
- SRT 등 다른 포맷이 필요하면 `--convert-subs srt` (ffmpeg 필요)를 추가합니다.

## 환경 요구사항

- yt-dlp 설치 (`pip install -U yt-dlp` 또는 `brew install yt-dlp`)
- SRT 변환 시 ffmpeg 설치
- OpenClaw 2026.4.5+

## 설치

```bash
mkdir -p ~/.openclaw/skills/yt-dlp-auto-subs
cp SKILL.md ~/.openclaw/skills/yt-dlp-auto-subs/SKILL.md
```

게이트웨이 재시작:

```bash
openclaw gateway stop && openclaw gateway start
```

## 응답 예시

- ✅ 자막 다운로드 완료! `CQceR6HtxH0.en.vtt`
- ❌ 해당 언어의 자동 자막을 찾을 수 없어. `--sub-langs all`로 사용 가능한 언어를 확인해줘.
- ❌ 링크가 올바르지 않거나 접근할 수 없는 영상이야.
