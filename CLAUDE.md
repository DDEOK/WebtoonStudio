# AI 세션용 설치 안내

> 아직 Release가 올라오지 않았습니다. Release가 올라온 뒤에 쓸 수 있습니다.

이 문서는 사용자가 이 저장소 주소만 주고 「설치해 줘」라고 했을 때 AI 세션(Claude Code, Codex)이 읽고 따르는 안내입니다.
WebtoonStudio는 AI가 생성한 컷 이미지를 세로 스크롤 웹툰 원고로 엮는 로컬 편집 도구이고, 설치할 것은 실행 파일 하나입니다.

## 지킬 것

- 이 실행 파일은 코드 서명과 공증이 없습니다. 단계마다 무엇을 하는지 사용자에게 먼저 알리고, 사용자가 승인하기 전에는 받지도 실행하지도 않습니다.
- 운영체제의 보안 설정을 바꾸지 않습니다. 서명이 없어 뜨는 경고를 넘기는 일(격리 표시 제거, 「그래도 열기」, SmartScreen의 「실행」)은 사용자가 직접 하게 하고, 방법만 알려 줍니다.
- 작품의 원고(`manuscript.json`)와 `work.json`을 손으로 고치지 않습니다. 원고는 이 도구의 명령으로만 고칩니다.
- 이 저장소에는 아무것도 올리지 않습니다.

## 1. 운영체제와 CPU 확인

| 확인 | 맥 | 윈도우 |
| --- | --- | --- |
| 운영체제 | `uname -s`가 `Darwin` | `$env:OS`가 `Windows_NT` |
| CPU | `uname -m`이 `arm64` | `$env:PROCESSOR_ARCHITECTURE`가 `AMD64` |

지원하는 조합은 Apple Silicon 맥(macOS 11 이상)과 x64 윈도우뿐입니다.
그 밖의 조합(인텔 맥, 윈도우 ARM, 리눅스)이면 멈추고 사용자에게 지원하지 않는다고 알립니다.

## 2. 받을 파일 정하기와 승인

[Releases](https://github.com/DDEOK/WebtoonStudio/releases)의 최신 Release에서 고릅니다.

- 맥: `webtoon-studio-darwin.tar.gz`
- 윈도우: `webtoon-studio.exe`
- 체크섬 목록: `SHA256SUMS.txt`

사용자에게 파일 이름, 받는 곳(위 주소), 크기를 알리고 내려받기 승인을 받습니다.
승인 전에는 받지 않습니다.
Release가 없거나 위 파일이 없으면 멈추고 사용자에게 알립니다.

## 3. 받기와 체크섬 확인

승인받은 뒤 새 빈 폴더에 두 파일(실행 파일과 `SHA256SUMS.txt`)을 받습니다.

체크섬을 확인합니다.
`SHA256SUMS.txt`에서 받은 파일 이름의 줄을 찾고, 계산한 값과 같은지 봅니다.

```bash
# 맥
shasum -a 256 webtoon-studio-darwin.tar.gz
grep webtoon-studio-darwin.tar.gz SHA256SUMS.txt
```

```powershell
# 윈도우
(Get-FileHash .\webtoon-studio.exe -Algorithm SHA256).Hash
Select-String webtoon-studio.exe .\SHA256SUMS.txt
```

값이 다르면 그 자리에서 멈춥니다.
파일을 실행하지 말고, 지우지도 말고 사용자에게 두 값을 보여 주며 알립니다.

## 4. 둘 자리 정하기

사용자에게 실행 파일을 둘 자리를 묻습니다.
추천은 다음과 같고, 사용자가 다른 자리를 고르면 따릅니다.

- 맥: `~/Applications/webtoon-studio/`
- 윈도우: `%LOCALAPPDATA%\Programs\webtoon-studio\`

자리는 이미 있거나, 사용자가 만들어도 된다고 한 폴더여야 합니다.

## 5. 두기와 실행 준비

맥은 압축을 풀고 실행 권한이 있는지 봅니다.

```bash
tar -xzf webtoon-studio-darwin.tar.gz -C <둘 자리>
chmod +x <둘 자리>/webtoon-studio
```

윈도우는 `webtoon-studio.exe`를 둘 자리로 옮깁니다.

## 6. 서명이 없어 뜨는 경고 안내

처음 실행하면 운영체제가 경고를 띄웁니다.
이 경고를 넘기는 일은 사용자가 직접 합니다. 방법만 알려 줍니다.

- 윈도우: SmartScreen 창에서 「추가 정보」를 누른 뒤 「실행」을 누릅니다.
- 맥: 터미널에서 `xattr -d com.apple.quarantine <둘 자리>/webtoon-studio`를 실행하거나, 시스템 설정의 「개인정보 보호 및 보안」에서 「그래도 열기」를 누릅니다. 이 명령은 사용자가 직접 실행하게 하고, 사용자가 이 단계를 직접 시켰을 때만 대신 실행합니다.

처음 실행하는 새 버전은 안의 파일을 풀어 놓느라 10~20초쯤 아무 표시가 없을 수 있다고 알립니다.

## 7. 버전으로 확인

```bash
<둘 자리>/webtoon-studio --version
```

버전 번호가 나오면 설치된 것입니다.
오류가 나면 출력을 그대로 사용자에게 알리고 멈춥니다.

## 8. 사용법 문서를 이 AI의 스킬 폴더에 꺼내기

이 AI 세션이 이 도구의 명령을 알도록 사용법 문서(`SKILL.md`)를 그 AI의 스킬 폴더에 꺼냅니다.
스킬 폴더는 이미 있어야 하며, 도구가 `<폴더>/webtoon-studio/SKILL.md`를 만듭니다.

| 이 세션 | 스킬 폴더 |
| --- | --- |
| Claude Code | `~/.claude/skills` (윈도우 `%USERPROFILE%\.claude\skills`) |
| Codex | `~/.codex/skills` (윈도우 `%USERPROFILE%\.codex\skills`) |

```bash
<둘 자리>/webtoon-studio export skill --to <그 AI의 스킬 폴더>
```

스킬 폴더가 어디인지 확실하지 않으면 사용자에게 묻습니다.
다른 AI 도구(둘 다 아닌 경우)는 `--to`를 빼고 실행해 표준 출력으로 받은 문서를 그 도구가 읽는 자리에 두도록 사용자에게 묻습니다.

## 9. 작품 폴더 정하기

작품은 폴더 하나입니다.
사용자에게 새 작품을 만들지, 이미 있는 작품을 쓸지 묻습니다.

새 작품은 위치(이미 있는 폴더), 슬러그(영문 소문자, 숫자, 하이픈), 제목을 사용자에게 확인한 뒤 만듭니다.

```bash
<둘 자리>/webtoon-studio create work --root <이미 있는 폴더> --slug <슬러그> --title "<제목>" --register
```

결과의 `result.path`가 작품 폴더입니다.
새 작품에는 AI 세션이 읽는 규칙 파일(`CLAUDE.md`와 `AGENTS.md`)이 저절로 생깁니다.

이미 있는 작품은 등록하고 규칙 파일을 만듭니다.

```bash
<둘 자리>/webtoon-studio add work-folder <작품 폴더>
<둘 자리>/webtoon-studio export rules --work <작품 폴더>
```

`export rules`는 파일이 이미 있으면 표시 주석 사이의 규칙 구역만 바꾸고 다른 글은 그대로 둡니다.
이후 이 작품은 그 폴더에서 AI 세션을 열어 씁니다.

## 10. 화면 띄우는 법을 사용자에게 알리기

화면을 띄우는 것은 사용자가 하게 안내합니다.

- 실행 파일을 더블클릭하면 화면 서버가 뜨고 기본 브라우저가 열립니다. 맥에서는 터미널 창이 함께 뜨며, 그 창이 서버이므로 작업하는 동안 닫지 않습니다.
- 터미널에서는 `<둘 자리>/webtoon-studio`를 실행합니다. 기본 주소는 `http://127.0.0.1:8765`이고 `--port N`으로 바꿉니다.
- 끝낼 때는 서버 창에서 Ctrl+C를 누르거나 창을 닫습니다.
- AI 세션이 명령으로 원고를 고치는 동안 화면을 열어 두면 그 일이 화면에서 재생되어 보입니다.

사용자 안내서는 [docs/guide.md](docs/guide.md)에 있습니다.

## 알아 둘 것

- 이미지와 PDF를 내보내는 도구는 실행 파일에 들어 있습니다. 다만 macOS 26보다 낮은 맥에서는 `brew install librsvg`가 필요합니다. `sw_vers -productVersion`으로 판을 보고, 낮으면 설치가 필요하다고 알린 뒤 사용자가 승인하면 설치합니다.
- `render screen`(화면 확인 명령)에는 기기에 깔린 크롬이나 엣지가 필요합니다.
- 이 도구는 하루에 한 번 이 공개 저장소의 파일 하나를 읽어 새 버전과 공지를 확인하고, 보내는 정보는 없습니다. 7일이 넘도록 확인하지 못하면 편집만 막히고 인터넷에 연결하면 풀립니다.
