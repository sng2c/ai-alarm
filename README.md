# ai-alarm — AI에게 시계를 줘보자

> 부를 때만 대답하는 수동적 도구를 넘어, 스스로 계획하고 문제를 해결하는 능동적 도구가 된다.

## 컨셉

AI 활용에서 사람의 시간을 아끼는 방법 — *AI에게 시계를 줘야 한다.*

사람에게도 그러하듯, 시계는 문제해결을 **제때 할 것, 다시할 것, 나중에 할 것**으로 나눠 준다.

이 아이디어의 구현은 단순하다:

> *AI가 스스로 알람의 제목과 시간을 설정하게 하고, 울리는 알람의 제목을 AI가 직접 듣게 한다.*

이 단순한 순환만으로 AI는 시간을 활용해서 문제를 해결할 수 있게 된다.
알람은 AI가 나중의 자신에게 태스크를 전달하는 기억이기도 하다.

시간을 이용하는 방법을 AI에게 주면, **사람은 잊어도 된다.**

## 아키텍처

두 개의 독립 프로세스가 파일 하나를 공유한다. 서로의 존재를 모른다.

```
 [ai-alarm] CLI (Node.js)          [ai-alarm-wrapper] (Python 3)
  add / list / cancel            PTY 기반 에이전트 래퍼
       │                               │
       └────▶ ./alarms.json ◀── 1초 폴 ─┘
              (cwd별 저장소)     발화 시 PTY에 주입
                                       │
                                       ▼
                        pi / claude / 임의의 CLI 에이전트
```

**유일한 인터페이스는 `alarms.json`이다.** 이 탈결합이 핵심이다:

- 에이전트 세션 안에서 `ai-alarm add`로 스스로 알람을 걸 수 있다 — 같은 cwd면 wrapper에 도달한다
- wrapper가 죽어도 알람은 파일에 남고, 다음 wrapper 세션이 지나간 알람부터 회수한다
- `ai-alarm` CLI는 wrapper 없이도, wrapper는 CLI 없이도 동작한다

### 핵심 원칙

1. **Wrapper 방식** — 에이전트 내부를 고치지 않는다. 바깥에서 감싼다. pi, claude, 임의의 CLI가 수정 없이 동일하게 동작.
2. **PTY 주입** — stdin pipe가 아니라 **PTY**를 건넨다. pipe는 TUI 에이전트를 깨뜨리지만, PTY는 pi/claude가 원본 터미널에서 돌 때와 완전히 같게 동작한다. 키 입력은 raw 모드로 그대로 통과하고, 창 크기 변경(SIGWINCH)도 PTY에 반영된다.
3. **큐잉** — 에이전트가 busy여도 별도 감지가 불필요하다. 미발화 알람은 파일에 잔존하고(지나면 ⚠지남), 발화 텍스트는 PTY의 typeahead 버퍼에서 차례를 기다린다.
4. **cwd 기반** — 각 디렉토리가 독립된 `alarms.json`을 가진다. 프로젝트별 알람 분리.
5. **영속** — `fired` 플래그가 파일에 기록된다. 세션 종료와 무관하게 알람은 유지된다. 단, **주입은 wrapper가 살아 있는 동안에만** 일어난다.

## 사용법

### 실행방법

스킬부터 설치한다 — 이게 자율화의 엔진이다. 미래 시점 언급("10분 뒤 확인해줘")을 Claude가 스스로 알람으로 바꾸게 한다. Claude Code는 Agent Skills 표준을 따르므로 리포의 `skills/ai-alarm`을 symlink로 그대로 쓴다:

```bash
mkdir -p ~/.claude/skills && ln -s "$(pwd)/skills/ai-alarm" ~/.claude/skills/ai-alarm
# 또는 팀 공유: .claude/skills/ai-alarm 로 커밋
```

Claude Code가 자기 셸에서 `ai-alarm`을 실행하므로, 최초 1회 권한을 허용한다 — 프롬프트에서 허용하거나 미리 설정한다:

```json
// ~/.claude/settings.json 또는 프로젝트 .claude/settings.local.json
{
  "permissions": {
    "allow": ["Bash(ai-alarm:*)"]
  }
}
```

세션은 wrapper로 감싸 시작한다:

```bash
ai-alarm-wrapper -- claude
```

이제 세션에서 말하면 된다:

```
사용자:  10분 뒤에 빌드 결과 확인해줘

Claude:  $ ai-alarm add "16:50" "빌드 결과 확인"   ← "10분 뒤"를 절대 시각으로 환산해 직접 실행
         ⏰ 알람 추가: #mxfg32tvb5sufq
         알람을 걸어두겠습니다. 16:50에 확인하겠습니다.

...16:50 — wrapper가 PTY에 한 줄을 주입한다:

⏰ ALARM #mxfg32tvb5sufq at 2026. 12. 09. 16:50 — 빌드 결과 확인. Perform the task above.

Claude:  빌드 결과를 확인했습니다. (해당 작업 수행)
```

### 활용 시나리오

- **지연 검증** — "배포하고 30분 뒤에 에러 로그 확인해줘"
  에이전트가 배포를 마치고 30분 뒤 알람을 건다. 그때 발화가 들어오면 로그를 확인해 보고한다. 사람은 잊어도 된다.
- **미루기** — "이건 내일 아침으로 미뤄"
  맥락을 작업 문구에 담아 내일 09:00 알람으로 넘긴다. 알람은 미래의 자신에게 태스크를 전달하는 기억이다.
- **재시도 예약** — "계속 실패하면 10분 뒤에 다시 시도해"
  실패한 시점에 재시도 알람을 걸어두면, 10분 뒤 발화가 스스로 깨워 다시 시도한다.
- **긴 작업 회수** — "빌드 돌려놓고 1시간 뒤 결과 정리해줘"
  기다림을 사람이 아니라 에이전트가 한다. 발화 시점에 결과를 회수해 정리한다.

## 설치

### 에이전트 지시

터미널을 하나 더 열 필요 없다. 세션 안에서 말로 지시하면 된다:

```
사용자:  10분 뒤에 빌드 결과 확인해줘
에이전트: ai-alarm add "16:50" "빌드 결과 확인"   ← 자기 셸에서 직접 실행
```

유일한 인터페이스가 cwd의 `alarms.json`이므로, 에이전트가 자기 셸에서 `ai-alarm add`를 실행하면 wrapper에 그대로 도달한다. "10분 뒤" 같은 상대 시각을 절대 시각으로 환산하는 것도 에이전트의 몫이다 — CLI는 HH:MM 또는 ISO 8601만 받는다.

에이전트가 이 흐름을 스스로 알게 하려면 스킬을 설치한다 (Agent Skills 호환 하네스 전부; Claude Code는 위 실행방법 참조):

```bash
ln -s "$(pwd)/skills/ai-alarm" ~/.pi/agent/skills/ai-alarm                        # pi
mkdir -p ~/.agents/skills && ln -s "$(pwd)/skills/ai-alarm" ~/.agents/skills/ai-alarm   # Agent Skills 표준 위치
```

pi에서는 설치 후 `/reload`. 이제 "10분 뒤에 확인해줘"라고 말하면 에이전트가 알람을 걸고, 발화를 자기 할 일로 처리한다.

### 직접 설치

외부 의존 0 — Python 3(표준 라이브러리)과 Node.js만 있으면 된다. 클론 후 symlink로 PATH에 연결한다:

```bash
git clone https://github.com/sng2c/ai-alarm.git && cd ai-alarm
mkdir -p ~/.local/bin
ln -s "$(pwd)/ai-alarm" "$(pwd)/ai-alarm-wrapper" ~/.local/bin/
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc   # PATH에 없다면
```

설치 위치는 `alarms.json`과 무관하다 — 저장소는 언제나 **현재 디렉토리(cwd)** 기준으로 결정된다.

## 스크립트 설명

### `ai-alarm` — 알람 관리

```bash
ai-alarm add "16:30" "배포 결과 확인"             # HH:MM — 이미 지난 시각이면 내일
ai-alarm add "2026-12-25T09:00:00" "회의록 정리"   # ISO 8601 — 무타임존 문자열은 로컬 시간
ai-alarm now "빌드 결과 확인"                     # 즉시 발화 — wrapper 폴(~1초) 후 주입
ai-alarm list                                    # 상태: ⏳대기 / ⚠지남 / ✓발화
ai-alarm cancel <id>                             # 삭제: ai-alarm rm <id>와 동일
```

`<id>`는 자동 부여된다 — 생성 시각(base36) + 난수 6자, 예: `mxfl40u5n4bwec`. 같은 밀리초 등록에도 충돌이 없고, 시각이 접두사라 정렬 순서 = 생성 순서다. 등록 출력으로 알려주고, `list`에 표시되며, `cancel|rm`의 삭제 키이자 발화 메시지의 식별자다.

### `ai-alarm-wrapper` — 에이전트 실행

```bash
ai-alarm-wrapper -- pi          # 어떤 CLI 에이전트든 감싸서 실행
ai-alarm-wrapper -- claude
```

시간이 되면 wrapper가 에이전트의 입력(PTY)에 한 줄로 주입한다:

```
⏰ ALARM #mxfg32tvb5sufq at 2026. 12. 10. 00:01 — 배포 결과 확인. Perform the task above.
```

### 알람 라이프사이클

| 상태 | 의미 |
|---|---|
| ⏳대기 | `time`이 미래 — wrapper가 1초 간격으로 폴 |
| ⚠지남 | `time`이 지났으나 아직 발화 안 됨 — wrapper 부재 중에도 파일에 잔존 |
| ✓발화 | PTY에 주입 완료, `fired: true`로 파일에 기록 |

발화되지 않은 알람은 파일에서 사라지지 않는다. wrapper를 새로 띄우면 지나간 알람부터 즉시 회수한다.

## 제약

- 주입은 wrapper 세션 안에서만 일어난다. wrapper 없이 흐른 시간은 ⚠지남으로 쌓인다.
- 같은 cwd에서 wrapper를 여러 개 띄우면 같은 알람이 중복 주입될 수 있다.
- 발화 메시지는 키스트로크로 들어가므로, TUI 화면이 잠깐 흔들릴 수 있다.
