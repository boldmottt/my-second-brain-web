# Telegram Codex Bridge

이 폴더는 Telegram Bot API 토큰만 넣으면 기동할 수 있는 원격 브리지야.

## 동작 방식

- Telegram에서 메시지를 받음
- `/exec <alias>` 또는 `/exec <command>`를 받아서 로컬 명령 실행
- 기본값은 alias allowlist 방식이고, raw command는 옵션으로만 켠다

## 필요한 값

- `TELEGRAM_BOT_TOKEN` 필수
- `TELEGRAM_ALLOWED_CHAT_IDS` 선택
- `TELEGRAM_COMMANDS_JSON` 선택
- `TELEGRAM_ALLOW_RAW_COMMANDS` 선택
- `TELEGRAM_COMMAND_WORKDIR` 선택

## 빠른 시작

1. `.env.example`을 참고해서 `.env`를 만든다.
2. 토큰을 넣는다.
3. 아래 중 하나로 실행한다.

```bash
docker compose --profile bridge up -d telegram-codex
```

또는

```bash
python bridge.py
```

## 사용 예시

```env
TELEGRAM_COMMANDS_JSON={"status":"git status --short","test":"pytest -q"}
```

텔레그램에서 이렇게 보낸다.

```text
/exec status
```

## 안전장치

- `TELEGRAM_ALLOWED_CHAT_IDS`를 설정하면 지정한 chat id만 허용한다.
- 상태는 `TELEGRAM_STATE_FILE`에 저장된다.
- 명령 실행은 실패 시 최대 3회 재시도한다.
- raw command는 `TELEGRAM_ALLOW_RAW_COMMANDS=true`일 때만 된다.
