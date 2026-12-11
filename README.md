# WebtoonStudio

AI 세션(Claude, Codex)이 생성한 컷 이미지를 세로 스크롤 웹툰 원고로 엮는 로컬 편집 도구입니다.
사람은 브라우저 화면에서 끌어서 고치고, AI 세션은 명령어로 같은 원고를 고칩니다.
화면과 명령은 같은 핵심 기능과 같은 되돌리기 이력을 쓰고, 도구는 이미지 생성 API를 부르지 않으며 API 키도 갖지 않습니다.
원고와 그림은 모두 내 컴퓨터의 폴더에만 있습니다.

## 받기

[Releases](../../releases)에서 운영체제에 맞는 파일을 받습니다.

- 윈도우: `webtoon-studio.exe`
- 맥: `webtoon-studio-darwin.tar.gz`(압축을 풀면 `webtoon-studio`가 나옵니다. 실행 권한이 풀리지 않게 압축해 올립니다)

설치 과정은 없고, 받은 파일 하나가 전부입니다.
처음 실행할 때 안의 파일을 사용자 캐시 폴더(맥 `~/Library/Caches/webtoon-studio/<버전>`, 윈도우 `%LOCALAPPDATA%\webtoon-studio\<버전>`)에 한 번 풀고, 다음부터는 그대로 씁니다.
버전마다 폴더가 하나씩 생기므로 지난 버전 폴더는 손으로 지웁니다.

## 지원 환경

- 맥: Apple Silicon, macOS 11 이상
- 윈도우: x64

## 실행

파일을 더블클릭하면 화면 서버가 뜨고 기본 브라우저가 열립니다.
맥에서는 터미널 창이 함께 뜨며, 그 창을 닫거나 Ctrl+C를 누르면 끝납니다.

터미널에서도 같은 방식으로 실행합니다.

```bash
./webtoon-studio                 # 화면 서버와 브라우저(기본 포트 8765)
./webtoon-studio --port 8766     # 포트를 지정
./webtoon-studio --no-open       # 브라우저를 열지 않음
./webtoon-studio list work       # 다른 인자를 주면 AI 세션이 쓰는 명령으로 동작
```

포트는 `--port N`, 환경 변수 `WTS_PORT`, 기본값 8765 순서로 정합니다.
그 포트에 이미 이 도구가 떠 있으면 그 주소만 열고, 다른 프로그램이 쓰고 있으면 다음 번호부터 빈 포트를 찾습니다.

## 서명이 없어 뜨는 경고

이 파일은 코드 서명과 공증을 받지 않아 처음 실행할 때 운영체제가 경고를 띄웁니다.

윈도우: SmartScreen 창에서 「추가 정보」를 누른 뒤 「실행」을 누릅니다.

맥: 터미널에서 격리 표시를 지우고 실행 권한을 줍니다.

```bash
xattr -d com.apple.quarantine <파일>
chmod +x <파일>
```

## 이미지·PDF 출력에 필요한 것

화면 편집과 명령은 추가 설치 없이 되지만, 이미지와 PDF 출력에는 `rsvg-convert`가 따로 있어야 합니다.
실행 파일에는 들어 있지 않습니다.
맥은 `brew install librsvg`로 설치합니다.
윈도우는 MSYS2를 깔고 `pacman -S mingw-w64-ucrt-x86_64-librsvg`로 설치한 뒤 `C:\msys64\ucrt64\bin`을 PATH에 넣습니다.

## AI 세션에 사용법 건네기

AI 세션은 이 도구의 명령을 모르므로 사용법 문서(`SKILL.md`)를 꺼내 읽힙니다.

```bash
./webtoon-studio export skill --to <이미 있는 폴더>
```

`<폴더>/webtoon-studio/SKILL.md`가 만들어집니다.
Claude Code는 `~/.claude/skills`, Codex는 `~/.codex/skills`를 주면 스킬로 읽습니다.
`--to`를 빼면 문서 내용을 표준 출력으로 냅니다.
화면에서는 도움말 창의 「AI 세션용 사용법 문서 내보내기」 버튼으로도 같은 일을 합니다.

## 설정 폴더

등록한 작품 폴더 목록(`library.json`)과 설정은 기기마다 따로 이 폴더에 저장됩니다.

- 맥: `~/.config/webtoon-studio`
- 윈도우: `%APPDATA%\webtoon-studio`

환경 변수 `WTS_CONFIG_DIR`로 위치를 바꿀 수 있습니다.

## 번들 폰트

나눔고딕과 검은고딕(Black Han Sans)을 함께 넣었고, 둘 다 SIL Open Font License 1.1입니다.
폰트를 포함한 제3자 구성 요소의 목록과 라이선스는 `THIRD-PARTY-NOTICES.md`를 참고합니다.

## 변경 내역

버전별 변경 내역은 [Releases](../../releases)를 참고합니다.

## 사용 조건

개인 작품과 상업 작품 제작에 무료로 쓸 수 있고, 이 도구로 만든 작품의 권리는 만든 사람에게 있습니다.
실행 파일의 재배포, 역분석, 수정, 파생물 제작은 금지합니다.
자세한 내용은 `LICENSE`를 참고합니다.

문제는 Issues에 남겨 주세요.

제3자 고지는 `THIRD-PARTY-NOTICES.md`를 참고합니다.
