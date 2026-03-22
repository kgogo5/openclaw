# OpenClaw 개인 AI 어시스턴트 셋업 기록

> "개발하다 막히면 폰 꺼내서 물어보고 싶었다."

Windows 11 + WSL2 환경에서 [OpenClaw](https://openclaw.ai)를 이용해
텔레그램으로 어디서든 AI에게 질문하고 화면을 분석받을 수 있는
개인 어시스턴트를 구축한 과정의 기록입니다.

---

## 왜 만들었나

개발하다 막히면 컨텍스트 스위칭이 너무 많았다.

- 에디터 → 브라우저 → ChatGPT → 다시 에디터
- 책상 앞이 아닐 때도 코드 질문을 하고 싶었다
- 화면에 에러가 떴을 때 폰으로 사진 찍어 보내는 게 아니라,
  자동으로 캡처해서 분석받고 싶었다

목표: **텔레그램에서 AI한테 말 걸면 → 즉시 응답 + 필요하면 화면도 분석**

---

## 전체 구조

```
텔레그램 (폰)
     │
     ▼
OpenClaw Gateway          ← WSL2 Ubuntu, systemd 서비스로 상시 실행
(127.0.0.1:18789)
     │
     ├── Gemini 2.5 Flash  ← AI 모델 (무료)
     │
     ├── skill: screen-assistant
     │        │
     │        └── POST http://localhost:8765/screenshot
     │                   │
     │                   ▼
     │            Screen Assistant       ← Windows 네이티브 Python 앱
     │            (FastAPI + mss)           트레이 상시 실행
     │
     └── skill: google-calendar-cdp
              └── Chrome CDP → calendar.google.com 접근성 트리 파싱
```

**실행 환경**: Windows 11 + WSL2 Ubuntu 22.04 + systemd

WSL2에서 `localhost`로 Windows 앱에 접근할 수 있다는 점을 활용했다.

---

## 환경 선택: WSL2 + systemd

처음엔 Docker와 Windows 네이티브 Node.js도 검토했다.

Docker는 WSL2와 네트워크 레이어가 겹쳐서 설정이 복잡해지고,
불필요한 오버헤드가 생겼다. Windows 네이티브는 경로/권한 문제로
실제로 환경을 날린 전적이 있었다.
WSL2 2.0부터 systemd를 공식 지원하기 시작했고, 부팅 시 자동 시작까지
별도 설정 없이 해결되는 게 가장 단순한 구조였다.

```bash
openclaw gateway install  # systemd 서비스 등록
openclaw daemon start     # 이후 부팅 시 자동 시작
```

한 번 날린 경험이 있었기 때문에, 이후엔 `CLAUDE.md`에 환경 규칙을 명시적으로 고정했다. 상세 내용은 아래 섹션에서.

---

## 구현 1: Screen Assistant (Python, Windows)

### 왜 이 구조로 만들었나

화면 캡처는 Windows 네이티브에서만 가능하고, AI 처리와 텔레그램 전송은
WSL2의 OpenClaw에서 해야 했다. 두 환경을 이어야 하는 상황이었다.

처음엔 OpenClaw 스킬 안에 모든 걸 넣으려 했지만,
Windows 화면 캡처를 WSL2에서 직접 하는 건 제약이 많았다.
그래서 **캡처 서버는 Windows에서 따로 실행하고, OpenClaw 스킬은 HTTP로 연결만 하는** 구조로 분리했다.
각 환경이 잘하는 것만 맡기는 방식이다.

### 구조

```
screen_assistant/
├── main.py         # 진입점: 서버 스레드 + 단축키 + 트레이 아이콘 + tkinter 루프
├── server.py       # FastAPI 서버 (port 8765): 캡처 + Claude CLI 호출
├── overlay.py      # tkinter 투명 오버레이 UI (항상 최상위, 우측 하단 고정)
└── run_silent.vbs  # 터미널 없이 백그라운드 실행 (wscript → pythonw)
```

### 캡처 흐름

1. `mss` 라이브러리로 스크린 캡처 (멀티 모니터 지원)
2. PNG를 Windows TEMP 폴더에 고정 경로로 저장
3. Windows 경로 → WSL 경로 변환 후 반환
4. OpenClaw 스킬(WSL2)이 WSL 경로로 이미지 읽어서 AI 분석 → 텔레그램 전송

```python
# server.py - /screenshot 엔드포인트
@app.post("/screenshot")
async def screenshot(monitor: int = 0):
    png_bytes = capture_screen(monitor)
    win_path = os.path.join(os.environ.get("TEMP"), "screen_assistant_latest.png")
    with open(win_path, "wb") as f:
        f.write(png_bytes)
    # C:\Users\foo\... → /mnt/c/Users/foo/...
    wsl_path = "/mnt/" + win_path[0].lower() + win_path[2:].replace("\\", "/")
    return {"win_path": win_path, "wsl_path": wsl_path}
```

### UI: tkinter 투명 오버레이

로컬에서 직접 쓸 때는 단축키로 오버레이를 띄우는 게 편하다고 판단해
tkinter로 간단한 UI도 함께 만들었다. 항상 최상위 + 투명도 93%로
작업 흐름을 방해하지 않도록 했다.

```python
self.root.overrideredirect(True)       # 제목 표시줄 제거
self.root.attributes("-topmost", True) # 항상 최상위
self.root.attributes("-alpha", 0.93)   # 투명도 93%
```

### 막히고 해결한 것들

**Python 실행 정책 차단**

바탕화면 바로가기로 실행하면 터미널이 뜨거나 Windows 실행 정책에 막혔다.
별도 서버 프로세스로 설치하는 건 과했고, VBS 런처로 우회하는 게 가장 단순했다.

```vbs
' run_silent.vbs - wscript가 터미널 없이 pythonw를 실행
Set WshShell = CreateObject("WScript.Shell")
WshShell.Run "pythonw main.py", 0, False
```

**QHD 환경에서 저해상도 캡처**

2560x1440 모니터에서 캡처하면 실제보다 작게 찍혔다.
`mss`가 시스템 DPI 스케일링을 무시하는 게 원인이었다.
캡처 직전에 DPI awareness를 코드에서 직접 설정하는 방식으로 해결했다.

```python
import ctypes
ctypes.windll.shcore.SetProcessDpiAwareness(2)  # Per-monitor DPI
```

**Windows claude CLI subprocess 호출 실패**

`claude`를 Python subprocess로 직접 호출하면 `FileNotFoundError`가 났다.
npm 전역 설치 패키지는 실제로 `.cmd` 래퍼 파일이라 직접 실행이 안 된다.
Windows에서 npm 패키지를 subprocess로 호출할 때는 `cmd /c`를 거쳐야 한다.

```python
# 안 됨
cmd = ["claude", "-p", prompt]

# 됨
cmd = ["cmd", "/c", "claude", "-p", prompt]
```

---

## 구현 2: Google Calendar 스킬 (Chrome CDP)

### 왜 OAuth 대신 CDP를 선택했나

Google Calendar API를 쓰려면 OAuth 앱 등록, 자격증명 파일 관리,
토큰 갱신 주기까지 설정해야 한다. 개인용 어시스턴트에 그 복잡도는
실익 대비 비용이 너무 컸다.

어차피 내 컴퓨터의 Chrome이 이미 Google에 로그인돼 있다.
OpenClaw의 CDP(Chrome DevTools Protocol) 기능을 쓰면
기존 세션을 그대로 재사용할 수 있어서 API 키도, 토큰 관리도 불필요했다.

### 구현 방식

Chrome CDP로 `calendar.google.com/calendar/r/agenda`를 열고
접근성 트리를 AI가 직접 읽어서 일정을 파싱한다.

```
browser navigate url:https://calendar.google.com/calendar/r/agenda profile:chrome
browser act kind:wait loadState:networkidle
browser snapshot format:ai maxChars:8000
→ AI가 일정 파싱 → 중요 일정 필터링 → 텔레그램 발송
```

CDP 방식의 한계는 Google이 DOM 구조를 업데이트하면 셀렉터가 깨진다는 것이다.
이를 대비해 JS 직접 추출과 접근성 트리 읽기 두 가지 방법을 모두 준비했다.
접근성 트리 방식이 DOM 변경에 더 강하다.

```javascript
// JS 추출 - DOM 셀렉터 기반 (Google 업데이트 시 깨질 수 있음)
const eventNodes = document.querySelectorAll(
  '[data-eventid], [jsname="r4nke"], .KF4T6b, [role="listitem"]'
);
```

### 크론 자동화

```bash
# 매일 아침 9시 일정 요약
openclaw cron create \
  --name "calendar-morning" \
  --schedule "0 9 * * *" \
  --tz "Asia/Seoul" \
  --message "오늘과 내일 일정을 확인해서 텔레그램으로 요약해줘."

# 2시간마다 임박 일정 체크 (08~22시)
openclaw cron create \
  --name "calendar-upcoming" \
  --schedule "0 */2 8-22 * *" \
  --tz "Asia/Seoul" \
  --message "지금부터 2시간 안에 시작하는 일정이 있으면 알려줘. 없으면 조용히 있어."
```

---

## AI 모델 선택: 역할 분리

모든 질의를 Claude로 처리하면 비용이 커지고,
모든 걸 Gemini로 하면 복잡한 작업에서 한계가 생겼다.
용도에 따라 모델을 나누는 게 현실적이라는 판단을 했다.

| 역할 | 모델 | 이유 |
|------|------|------|
| 일상 질의, 요약, 번역 | **Gemini 2.5 Flash** (무료) | 빠르고 비용 없음 |
| 복잡한 코딩, 긴 컨텍스트 | **Claude** (유료) | 정확도가 필요한 작업 |

운영 중 Gemini 2.0 Flash 프리티어가 Google 측에서 `limit: 0`으로 막혔다.
새 프로젝트, 새 API 키로 발급해도 동일했다.
단순히 키를 바꾸는 게 아니라 모델 자체를 2.5 Flash로 바꿔야 했고,
설정이 두 곳에 나뉘어 있다는 걸 이때 파악했다.

```
config/openclaw.json                                  ← 모델/API 키 설정
~/.openclaw/agents/main/agent/auth-profiles.json     ← 런타임 캐시 (이것도 바꿔야 함)
```

---

## AI 도구와 협업하는 법: CLAUDE.md

이 프로젝트에서 가장 메타적인 작업은
**AI 어시스턴트에게 규칙을 명시적으로 박는 것**이었다.

초기에 WSL2 + Windows 혼합 환경에 익숙하지 않은 상태에서 진행하다
설정 실수로 환경이 손상된 적이 있었다. 원인을 파악하고 나서
같은 일이 반복되지 않도록 `CLAUDE.md`에 규칙을 명시해뒀다:

```markdown
## 🚨 절대 어기지 말 것

1. OpenClaw는 WSL2 Ubuntu 내부에서만 실행한다.
2. `openclaw` 명령은 WSL2 Ubuntu 터미널에서만 실행한다.
3. "더 낫다", "더 가볍다" 이유로 환경 변경 제안 금지.
4. 이전에 WSL2 환경을 날린 전적이 있다. 절대 반복 금지.
```

AI 툴과 장기간 협업할 때 배운 것:
- 암묵적 맥락은 세션이 바뀌면 사라진다
- 규칙은 파일로 명시해야 일관성이 유지된다
- "왜 이 규칙인지"를 함께 써두면 AI가 맥락을 이해하고 판단한다

---

## 보안 설계

개인용이라도 인터넷에 연결된 서비스인 만큼 처음부터 의식적으로 설계했다.

**Gateway loopback 제한**

포트를 열어두면 로컬 네트워크의 다른 기기나 외부에서 AI를 무단으로 쓸 수 있다.
기본값인 loopback을 유지해서 127.0.0.1 외부 접근을 차단했다.

```
gateway.bind = "loopback"
```

**Telegram allowlist**

봇 토큰만 있으면 누구나 메시지를 보낼 수 있다.
특정 계정만 허용하는 allowlist 정책으로 모르는 사람의 요청을 차단했다.

```json
"dmPolicy": "allowlist",
"allowFrom": ["<my-chat-id>"]
```

**Screen Assistant CORS 제한**

화면 캡처 API가 열려 있으면 외부 웹사이트가 스크립트로 호출해서
스크린샷을 탈취할 수 있다. `localhost/127.0.0.1`에서만 호출 가능하도록 제한했다.

```python
app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost", "http://127.0.0.1",
                   "http://localhost:8765", "http://127.0.0.1:8765"],
)
```

**프롬프트 인젝션 고려**

AI 모델과 에이전트는 신뢰 주체가 아니라는 전제로 설계했다.
외부 채널 메시지나 webhook 페이로드는 untrusted로 취급하고
`allowUnsafeExternalContent`는 비활성화 상태로 유지한다.

**플러그인 신뢰 모델**

OpenClaw 플러그인은 Gateway와 동일한 OS 권한을 갖는다.
범위를 이해하고 신뢰할 수 있는 플러그인만 설치하는 것을 원칙으로 했다.

**Node.js 버전 고정**

CVE 패치가 포함된 Node.js 22.12.0 이상을 명시적으로 요구했다.
버전 관리를 느슨하게 하면 알려진 취약점이 그대로 남는다.

---

## 결과

```
[아침 9시 자동]  캘린더 확인 → 오늘 일정 텔레그램 요약
[이동 중]        텔레그램: "오늘 뭐 해야 돼?" → Gemini 즉시 응답
[개발 중]        텔레그램: "화면 봐줘" → 스크린샷 캡처 → AI 분석 → 응답
```

책상 앞이 아니어도 현재 화면 기준으로 AI에게 질문할 수 있다.

---

## 대체 가능성 검토: Claude Cowork Dispatch

2026년 3월 Anthropic이 **Claude Cowork Dispatch**를 출시했다.
폰에서 데스크톱 Claude를 원격 제어하는 기능으로, 이 프로젝트와 목적이 겹쳐서 직접 비교했다.

### Cowork Dispatch가 할 수 있는 것

- 폰 → 데스크톱 Claude에 작업 지시
- 파일 접근, Google Calendar/Gmail/Notion 등 38개 커넥터 연동
- 메신저로 AI에게 질문하고 응답 받기

### Cowork Dispatch가 못 하는 것

- **실시간 화면 캡처 후 분석** — 저장된 파일 접근은 되지만 "지금 화면 찍어줘"는 미지원
- **Screen Assistant와 연동** — Cowork는 Claude Desktop 앱 생태계,
  Screen Assistant는 OpenClaw 스킬 시스템 기반. 구조적으로 연결 불가

### 결론

| 기능 | Cowork Dispatch | OpenClaw + Screen Assistant |
|------|----------------|----------------------------|
| 폰에서 AI에게 질문 | ✅ | ✅ |
| 파일/앱 연동 | ✅ (38개 커넥터) | ✅ (스킬 기반) |
| 실시간 화면 캡처 + 분석 | ❌ | ✅ |
| 폰으로 캡처 결과 수신 | ❌ | ✅ (텔레그램) |

공식 도구가 나왔다고 바로 갈아타지 않고 직접 비교한 결과,
"폰에서 실시간 화면 캡처 → AI 분석 → 텔레그램 수신" 흐름은
현재 이 조합 외에 대체 수단이 없다. 현재도 운영 중.

---

## 배운 것

- **AI 툴에 환경 규칙을 명시적으로 박아야 한다.**
  암묵적 이해에 의존하면 세션이 바뀔 때마다 같은 실수가 반복된다.

- **무료 API는 정책이 언제든 바뀐다.**
  모델/키 교체 루틴을 미리 정리해두는 게 낫다. 설정이 여러 곳에 캐싱되는지도 확인해야 한다.

- **각 환경이 잘하는 것만 맡긴다.**
  WSL2와 Windows를 억지로 합치려 하지 않고, 역할을 나눠서 HTTP로 연결했다.

- **새 도구가 나와도 직접 검증하고 판단한다.**
  Cowork Dispatch가 나왔을 때 맹목적으로 전환하지 않고 기능을 비교해서 결정했다.

---

## 기술 스택

| 레이어 | 기술 |
|--------|------|
| AI 게이트웨이 | OpenClaw (Node.js, TypeScript) |
| 런타임 | WSL2 Ubuntu 22.04 + systemd |
| AI 모델 | Gemini 2.5 Flash / Claude |
| 채널 | Telegram |
| 화면 캡처 서버 | Python, FastAPI, mss, tkinter, pystray |
| 캘린더 연동 | Chrome CDP |

---

## 설치 (WSL2 Ubuntu 기준)

```bash
# 1. openclaw 설치
curl -fsSL https://openclaw.ai/install.sh | bash
echo 'export PATH="$HOME/.npm-global/bin:$PATH"' >> ~/.bashrc && source ~/.bashrc

# 2. systemd 서비스 등록 및 실행
openclaw gateway install
openclaw daemon start

# 3. 상태 확인
openclaw daemon status
```

> **주의**: WSL2 Ubuntu 터미널에서만 실행. Windows PowerShell/CMD 사용 금지.

---

## 관련 링크

- [OpenClaw 공식 문서](https://docs.openclaw.ai)
- [채널 설정 가이드](https://docs.openclaw.ai/channels)
