# ICE — Integrated CLI Environment

**One Windows workspace for all your terminals.** ICE gathers your running Git Bash, CMD and Windows Terminal windows into a single window — session list on the left, the live terminal in the middle, notes on the right — and shows at a glance which **Claude Code** or **Codex CLI** session is still working and which one has finished.

English | [한국어](#한국어)

> This repository hosts the **binary releases** of ICE. Download the latest build from [Releases](../../releases/latest).

## Download

1. Open the [latest release](../../releases/latest) and download `ICE-v1.0.0-win-x64.zip`.
2. Unzip it anywhere (e.g. `C:\Tools\ICE`).
3. Run `Integrated CLI Environment.exe`.

No installer, no runtime, no admin rights. To uninstall, close ICE and delete the folder (settings live in `%LOCALAPPDATA%\ICE`).

**Requirements:** Windows 11 x64 (tested). Windows 10 x64 is untested.

### SmartScreen warning

`Integrated CLI Environment.exe` is not code-signed, so Windows SmartScreen may warn on first run. Choose **More info → Run anyway**. You can verify the download against the SHA-256 listed in the release notes:

```powershell
Get-FileHash ".\Integrated CLI Environment.exe" -Algorithm SHA256
```

## System requirements

| | |
|---|---|
| OS | Windows 11 x64 — the only environment ICE has been tested on. Windows 10 x64 may work but is **untested**. ARM and 32-bit Windows are not supported. |
| Runtime | None. Single native executable; no .NET / VC++ redistributable needed. |
| Permissions | Standard user. No administrator rights (runs as invoker). |

**Terminals ICE can host** (install only the ones you use):

- **Git Bash** — [Git for Windows](https://gitforwindows.org/) (mintty). Opens in Windows Terminal with your Git Bash profile if there is one, otherwise in mintty.
- **CMD** — built into Windows. Launched through **Windows Terminal**.
- **Windows Terminal** — [Microsoft Store](https://aka.ms/terminal) / winget. Recommended; needed for CMD sessions and for the Settings dialog.

ICE can also pick up terminal windows you opened yourself. It never installs anything.

**Changes ICE makes to Windows Terminal:** the Settings dialog adds one profile named "ICE Git Bash" to Windows Terminal's `settings.json`, and ICE adds one key binding (`Ctrl+Alt+Shift+F12`, toggle focus mode). A single `.ice-bak` backup of the original is kept. Your other profiles are left alone.

## What it does

- **Session list** — every CLI window in one place; drag to reorder, **F2** / double-click to set an ICE-only alias.
- **Attach / detach** — hosts the real terminal window inside ICE and gives it back untouched. Your shell, fonts, key bindings and scrollback are not changed.
- **Quick Launch** — one-click launchers for Git Bash, CMD and Windows Terminal in a chosen folder.
- **Per-session notes** — autosaved and bound to the window.
- **Agent state** *(opt-in)* — "working" / "finished" markers for Claude Code and Codex CLI, read from the window title only. Nothing is injected and no process is inspected.
- **Taskbar alert** — the taskbar button flashes when a session you are not looking at finishes.
- **Clipboard image paste** — a copied image is saved as PNG and its path is put on the clipboard so CLIs can read it.
- **Themes & languages** — Default (Ice Blue), Light, Arabian Night; English and Korean.
- **Crash recovery** — windows ICE has modified are restored even after a crash (`"Integrated CLI Environment.exe" --recover`).

## Quick start

1. Start `Integrated CLI Environment.exe`.
2. Click a Quick Launch pill (or **+** to add one) to open a session — or turn on auto-connect to pull in windows you open yourself.
3. Select a session in the list to bring its terminal into the centre pane.
4. Use **Detach** on a row to give the window back.

Closing ICE closes the CLI windows it manages; terminals with running processes ask for confirmation first.

## Privacy

ICE runs entirely locally. It makes no network connections and sends no telemetry.

## Source & issues

Source code: https://github.com/beabung/integrated-cli-environment
Bug reports and feature requests: use this repository's **Issues** tab.

## License

[MIT](LICENSE)

---

## 한국어

**모든 터미널을 한 창에 모으는 Windows 작업 공간.** 실행 중인 Git Bash, CMD, Windows Terminal 창을 하나의 창에 모아 줍니다. 왼쪽에 세션 목록, 가운데에 실제 터미널, 오른쪽에 메모가 있고, **Claude Code** / **Codex CLI** 세션이 작업 중인지 끝났는지 한눈에 보여 줍니다.

> 이 저장소는 ICE의 **바이너리 릴리스** 배포용입니다. [Releases](../../releases/latest)에서 최신 빌드를 받으세요.

### 다운로드 및 실행

1. [최신 릴리스](../../releases/latest)에서 `ICE-v1.0.0-win-x64.zip`을 받습니다.
2. 원하는 위치(예: `C:\Tools\ICE`)에 압축을 풉니다.
3. `Integrated CLI Environment.exe`를 실행합니다.

설치 과정, 런타임, 관리자 권한이 필요 없습니다. 삭제하려면 ICE를 종료하고 폴더를 지우면 됩니다(설정은 `%LOCALAPPDATA%\ICE`에 저장됨).

**요구 사항:** Windows 11 x64 (테스트 완료). Windows 10 x64는 미검증

### SmartScreen 경고

코드 서명이 되어 있지 않아 처음 실행할 때 SmartScreen 경고가 뜰 수 있습니다. **추가 정보 → 실행**을 누르세요. 릴리스 노트의 SHA-256과 비교해 파일을 확인할 수 있습니다.

```powershell
Get-FileHash ".\Integrated CLI Environment.exe" -Algorithm SHA256
```

### 시스템 요구 사항

| | |
|---|---|
| OS | Windows 11 x64 — 테스트한 유일한 환경입니다. Windows 10 x64는 동작할 수 있으나 **미검증**입니다. ARM / 32비트는 지원하지 않습니다. |
| 런타임 | 필요 없음. 단일 네이티브 실행 파일이며 .NET / VC++ 재배포 패키지가 필요 없습니다. |
| 권한 | 일반 사용자 권한. 관리자 권한 불필요 |

**ICE가 담을 수 있는 터미널** (쓰는 것만 설치하면 됩니다):

- **Git Bash** — [Git for Windows](https://gitforwindows.org/)(mintty). Git Bash 프로필이 있으면 Windows Terminal에서, 없으면 mintty로 열립니다.
- **CMD** — Windows 기본 포함. **Windows Terminal**을 통해 실행됩니다.
- **Windows Terminal** — [Microsoft Store](https://aka.ms/terminal) / winget. 권장하며, CMD 세션과 설정 창에 필요합니다.

직접 연 터미널 창도 가져올 수 있습니다. ICE는 아무것도 설치하지 않습니다.

**Windows Terminal에 가하는 변경:** 설정 창을 쓰면 Windows Terminal `settings.json`에 "ICE Git Bash" 프로필 1개가 추가되고, 키 바인딩 1개(`Ctrl+Alt+Shift+F12`, 포커스 모드 전환)가 추가됩니다. 원본은 `.ice-bak`으로 1개 백업됩니다. 다른 프로필은 건드리지 않습니다.

### 주요 기능

- **세션 목록** — 모든 CLI 창을 한곳에. 드래그로 순서 변경, **F2**/더블클릭으로 ICE 전용 별칭 지정
- **연결 / 분리** — 실제 터미널 창을 ICE 안에 올렸다가 그대로 돌려줍니다. 쉘, 글꼴, 단축키, 스크롤백은 건드리지 않습니다.
- **빠른 실행** — 지정한 폴더에서 Git Bash, CMD, Windows Terminal을 한 번에 실행
- **세션별 메모** — 자동 저장, 창에 연결되어 보관
- **에이전트 상태**(선택) — Claude Code / Codex CLI의 작업 중·완료 표시. 창 제목만 읽으며 아무것도 주입하거나 프로세스를 검사하지 않습니다.
- **작업표시줄 알림** — 보고 있지 않은 세션이 끝나면 작업표시줄이 깜빡입니다.
- **클립보드 이미지 붙여넣기** — 복사한 이미지를 PNG로 저장하고 경로를 클립보드에 넣어 CLI가 읽을 수 있게 합니다.
- **테마·언어** — 기본(Ice Blue), 라이트, 아라비안 나이트 / 한국어·영어
- **크래시 복구** — 비정상 종료 후에도 ICE가 변경한 창을 원래대로 복원 (`"Integrated CLI Environment.exe" --recover`)

### 개인정보

ICE는 로컬에서만 동작하며 네트워크 연결이나 텔레메트리 전송이 없습니다.

### 소스 및 이슈

소스 코드: https://github.com/beabung/integrated-cli-environment
버그 제보·기능 요청은 이 저장소의 **Issues**를 이용해 주세요.

### 라이선스

[MIT](LICENSE)
