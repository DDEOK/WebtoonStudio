# 사용자 안내서

처음 쓰는 사람이 따라 할 수 있게 순서대로 적었습니다.
설치는 [README의 「세 단계로 시작하기」](../README.md#세-단계로-시작하기)가 첫 길이고, AI 세션에 요청문을 붙여 넣으면 설치부터 첫 작품 열기까지 맡길 수 있습니다.
직접 설치하는 방법과 경고 대처는 [설치와 설정](install.md)에 있습니다.
화면의 단축키와 자세한 조작은 도움말 창(머리말 오른쪽 물음표, 단축키 `?`)에도 있습니다.

## 1. 처음 실행

받은 파일을 더블클릭하면 화면 서버가 뜨고 기본 브라우저가 열립니다.
맥에서는 터미널 창이 함께 뜹니다.
그 창이 서버이므로 작업하는 동안 닫지 않습니다.
새 버전을 처음 실행하면 10~20초쯤 아무 표시가 없을 수 있으니 기다립니다.

브라우저에 화면이 뜨면 등록한 작품이 없다는 안내와 함께 「설정 열기」, 「새 작품 만들기」, 「작품 폴더 추가」가 보입니다.
화면을 끝내려면 서버 창에서 Ctrl+C를 누르거나 창을 닫습니다.
작업한 내용은 바꿀 때마다 저장되므로 따로 저장할 필요가 없습니다.
머리말 오른쪽의 초록 점이 저장 상태입니다.

## 2. 작품과 회차 만들기

작품은 폴더 하나이고, 그 아래에 회차 폴더(`ep01`, `ep02`)가 생깁니다.

1. 머리말 왼쪽 「작품」 상자 옆 「+」를 누릅니다.
2. 슬러그(폴더 이름, 영문 소문자와 숫자와 하이픈)와 제목을 적고, 작품 폴더를 만들 위치를 고릅니다. 예를 들어 슬러그는 `moonlight-diner`, 제목은 「달빛 식당」입니다.
3. 「작품 만들기」를 누릅니다. 만든 작품은 목록에 저절로 등록됩니다.
4. 머리말 「회차」 상자 옆 「+」를 누르고 제목과 출력 프리셋(게시처 규격)을 고른 뒤 「회차 만들기」를 누릅니다. 출력 프리셋은 나중에 정해도 됩니다.

이미 있는 작품 폴더는 「설정」 창의 「작품 폴더 추가」로 등록합니다(8절).
작품 상자에서 작품을, 회차 상자에서 회차를 바꿉니다.

## 3. 컷 넣기

컷은 이미지 한 장이 한 컷입니다.
이미지는 이 도구가 만들어 주지 않으니 AI나 다른 프로그램으로 만든 PNG를 준비합니다.
누가 그림을 만드는지와 그림이 없을 때 할 수 있는 일은 [11절](#11-그림은-누가-만드나)에 있습니다.

- 원고 아래 넣기 막대의 「컷」을 누르고 PNG 파일을 고릅니다. 40장까지 고르면 5장씩 나눠 차례로 들어갑니다.
- 또는 PNG 파일을 원고 위로 끌어다 놓습니다.

컷을 누르면 오른쪽 서랍의 「속성」 탭에서 값을 고칩니다.
컷 안의 그림 위치는 컷 위 가운데 「위치」 손잡이로 끌어 맞추고, 잘라 쓰려면 속성 패널의 「자르기 틀」을 엽니다(컷을 고르고 Enter 키도 됩니다).
컷을 지우려면 속성 패널 위쪽 줄의 휴지통을 누릅니다.
잘못 지웠으면 알림의 「되돌리기」를 누릅니다.

## 4. 말풍선과 글자

넣기 막대에서 고릅니다.

- 「말풍선」: 대사를 먼저 적고 모양 그림을 고른 뒤, 원고에서 놓을 자리를 누릅니다. 누른 자리의 컷에 붙고 크기는 대사에 맞춰집니다.
- 「텍스트」: 효과음, 내레이션처럼 말풍선 없는 글자입니다. 글자 스타일을 고릅니다.
- 「그림 얹기」: 아이콘, 소품, 집중선 같은 투명 PNG를 컷이나 원고 위에 얹습니다.

말풍선을 끌어 옮기고 네 모서리로 크기를 바꿉니다.
고른 말풍선의 노란 점은 꼬리 뿌리, 빨간 점은 꼬리 끝(말하는 사람을 가리키는 점)입니다.
말풍선을 옮겨도 빨간 점은 제자리에 있고 노란 점이 따라옵니다.

대사는 속성 패널의 대사 칸에서 바로 고치거나, 말풍선을 고르고 Enter(대사 창은 Shift+Enter)를 눌러 고칩니다.
바꾸면 바로 저장되고 저장 버튼은 없습니다.
대사가 말풍선 밖으로 넘치면 대사 창이나 속성 패널 맨 위에 알림이 뜨고, 「대사에 맞게 키우기」를 누르면 맞춰집니다.

## 5. 읽는 순서와 컷 옮기기

독자는 컷 순서대로 위에서 아래로 읽습니다.

- 컷은 위아래로 끌어 순서를 바꿉니다. 컷을 고르고 Alt+위 또는 아래 화살표를 눌러도 한 칸씩 옮겨집니다.
- 머리말(좁은 창에서는 「더 보기」 점 세 개 안)의 「읽는 순서 번호 보기」를 켜면 글자의 읽는 순서 번호가 원고 위에 보입니다.
- 「컷으로 이동」 상자는 읽는 순서대로 작은 그림과 설명을 보여 주고, 고르면 그 컷으로 갑니다. 키보드 G로 ID나 번호(예: 12번째)를 적어 찾을 수도 있습니다.
- 서랍의 「겹침」 탭은 겹침 순서(어느 것이 앞에 보이는지)를 바꿉니다. 겹침 순서를 바꿔도 읽는 순서는 바뀌지 않습니다.

## 6. 되돌리기와 독자 미리보기

머리말의 「되돌리기」(Cmd 또는 Ctrl+Z)와 「다시하기」(Shift+Cmd 또는 Ctrl+Z)는 사람이 한 변경과 AI가 한 변경을 한 이력으로 되돌립니다.
버튼에 마우스를 올리면 무엇을 되돌리는지 보입니다.
서랍의 「기록」 탭에는 최근 변경 50개가 있고, 하나를 골라 그 직후 상태로 한 번에 되살릴 수 있습니다.

독자가 폰에서 보는 모습은 「독자 미리보기」(눈 모양 버튼, 키보드 P)로 봅니다.
켜면 원고가 폰 폭으로 보이고 조각으로 나뉘는 자리가 표시됩니다.
Esc나 P로 나옵니다.
내보내기 전에 「출력 전 점검」(체크 모양 버튼)을 눌러 문제를 모아 보고, 항목을 눌러 그 자리로 갑니다.

## 7. 내보내기

머리말 맨 오른쪽 「출력」을 누릅니다.

1. 내보낼 언어를 고릅니다. 점검 문제가 있으면 한 번 더 묻습니다.
2. 출력 버튼을 누르면 회차 폴더의 `out/<언어>/` 아래에 조각 이미지(PNG 또는 JPG)와 조각을 이어 붙여 보는 HTML 파일이 생깁니다.
3. 끝나면 「출력 폴더 열기」나 「이어서 보기」로 엽니다.

「PDF로도 묶기」를 고르면 PDF도 만듭니다.
게시처 규격과 용량은 출력 창의 「설정 바꾸기」나 서랍의 「출력 설정」 탭에서 바꿉니다.
이미지와 PDF를 내보내는 도구는 실행 파일에 들어 있습니다.
다만 macOS 26보다 낮은 맥에서는 `brew install librsvg`로 따로 설치해야 합니다.

## 8. 설정 창

머리말 오른쪽 톱니바퀴(단축키 쉼표 `,`)를 누르면 「설정」 창이 열립니다.
이 창의 값은 이 컴퓨터에만 저장됩니다.
폴더 아이콘을 누르면 폴더 선택창이 뜨고, 고르면 바로 적용됩니다(저장 버튼이 없습니다).

- 작품 폴더: 등록한 작품의 목록입니다. 「작품 폴더 추가」로 이미 있는 작품 폴더를 넣고, 빈 폴더를 고르면 그 자리에 새 작품이 만들어집니다. 폴더를 옮겨서 「찾을 수 없음」으로 보이면 그 줄의 폴더 아이콘으로 새 위치를 고릅니다. 줄 오른쪽의 휴지통은 목록에서만 빼며 파일은 그대로 남습니다.
- 문서 폴더: 작품마다 있는 글 문서(대본, 콘티, 생성 기록)의 위치입니다. 작품에 따로 지정하거나 「기본 위치」의 「글 문서」(기본 문서 폴더)를 정하면 그 아래에 슬러그 이름 폴더가 생깁니다. 아무것도 없으면 작품 폴더 안 `.docs`입니다.
- 새 작품 기본 위치: 새 작품을 만들 때 처음 제안하는 위치입니다.
- 이 기기: 맨 아래 묶음으로, 이 컴퓨터에만 해당하는 값을 모았습니다.
  - 화면 포트: 화면 서버의 포트 번호입니다. 1024~65535 사이에서 적으면 쓸 수 있는지 바로 알려 줍니다. 안내 글은 없고 정상인지 오류인지와 오류 이유만 보입니다. 주사위 모양 버튼은 쓸 수 있는 번호를 무작위로 골라 정합니다. 바꾼 번호는 다음에 서버를 띄울 때부터 씁니다.
  - 설정 폴더: 위치가 보이고 열기 아이콘으로 엽니다. 맥은 `~/.config/webtoon-studio`, 윈도우는 `%APPDATA%\webtoon-studio`입니다.

## 9. 단축키 요약

맥은 Cmd, 윈도우는 Ctrl을 씁니다.

| 키 | 하는 일 |
| --- | --- |
| Cmd 또는 Ctrl + Z | 되돌리기 |
| Shift + Cmd 또는 Ctrl + Z | 다시하기 |
| Tab, Shift + Tab | 다음, 이전 대상으로 이동 |
| 화살표 | 고른 말풍선, 텍스트, 그림을 1픽셀 이동(Shift와 함께 10픽셀) |
| Delete 또는 Backspace | 고른 대상 지우기 |
| Cmd 또는 Ctrl + D | 고른 대상 복제 |
| Alt + 위 또는 아래 | 고른 컷의 순서를 한 칸 이동 |
| Enter | 말풍선은 안 대사로, 대사와 텍스트는 대사 창으로, 컷은 자르기 틀로 |
| Esc | 한 단계 위로, 선택 풀기, 열린 창 닫기 |
| Shift + 클릭 또는 Space | 여러 대상 고르기 |
| F6 | 고른 대상과 속성 서랍 사이를 오감 |
| Cmd 또는 Ctrl + 더하기, 빼기, 0 | 원고 확대, 축소, 창에 맞춤 |
| P | 독자 미리보기 켜고 끄기 |
| G | 컷으로 이동 창 |
| , | 설정 창 |
| ? | 도움말 창 |

## 10. AI와 함께 쓰기

이 도구는 이미지를 만들지 않습니다.
AI 세션(Claude Code, Codex)이 컷 이미지를 만들고, 이 도구의 명령으로 원고에 컷과 말풍선과 글자를 넣고 고칩니다.
사람은 화면에서 같은 원고를 고칩니다.

### 시키면 일어나는 일

AI 세션에게 일을 맡기는 입구는 둘입니다.
하나는 말로 바로 시키는 것이고, 다른 하나는 화면에서 「요청 달기」로 요청을 남긴 뒤 「요청 처리해 줘」라고 말하는 것입니다.
어느 입구든 아래 한 바퀴가 돕니다.
먼저 입구에서 원고가 고쳐지기까지입니다.

```mermaid
flowchart LR
    A["입구 1<br/>말로 시킨다"] --> B["AI 세션이<br/>규칙 파일과<br/>사용법 문서를 읽는다"]
    A2["입구 2<br/>「요청 달기」로 남기고<br/>「요청 처리해 줘」"] --> B
    B --> C["명령(wts ...)으로<br/>원고를 고친다"]
```

입구 1은 사용자가 말로 시키는 것이고, 입구 2는 화면에서 「요청 달기」로 요청을 남기고 AI 세션에 「요청 처리해 줘」라고 말하는 것입니다.
읽는 파일은 작품 폴더의 규칙 파일(`CLAUDE.md`, `AGENTS.md`)과 사용법 문서입니다.
요청이 있으면 세션이 고친 뒤 답을 달아 처리됨으로 바꿉니다.

그다음은 고친 결과를 확인하는 순서입니다.

```mermaid
flowchart LR
    D["열려 있는 화면이<br/>편집을 재생한다"] --> E{"사용자가<br/>확인한다"}
    E -->|마음에 든다| F["끝<br/>「확인 완료」로<br/>요청을 닫는다"]
    E -->|마음에 안 든다| G["되돌리거나<br/>다시 시킨다"]
    G -.-> H["위 그림의<br/>처음으로"]
```

마음에 안 들면 말로, 또는 화면의 「요청 달기」로 다시 시키고 위 그림이 처음부터 다시 돕니다.

예를 들어 이렇게 시킵니다.

> 첫 컷 인물 위쪽에 「안녕하세요!」를 외침 말풍선으로 넣어 줘.

AI 세션은 이런 명령을 칩니다(컷 ID와 칸 값은 예시이고, 실제로는 세션이 원고를 읽어 정합니다).

```bash
./webtoon-studio add balloon --cut c001 --preset shout --box 40,40,300,150 --tail-tip 190,260 --text "안녕하세요!"
```

그러면 말풍선이 컷에 얹히고, 화면에는 AI 커서가 그 일을 하는 모습이 재생됩니다.
결과는 아래와 같은 모습입니다.

<img src="images/balloons/shout.jpg" width="200" alt="외침 말풍선에 안녕하세요가 든 결과">

AI는 시킨 말을 해석해 시도하는 것이라 한 번에 원하는 모습이 나오지 않을 수 있습니다.
그럴 때는 아래 셋 중 편한 쪽을 씁니다.

- 되돌립니다. 되돌리기(변경 기록)로 한 단계씩 돌릴 수 있습니다(6절).
- 더 구체적으로 다시 시킵니다. 어느 컷의 어느 말풍선을 어디로, 얼마나 키우라는 식으로 짚어 줍니다.
- 화면에서 그 컷, 말풍선, 글자를 두 번 눌러 「요청 달기」로 남깁니다(아래 「화면 확인과 요청」).

사람이 화면에서 직접 고쳐도 되고, 화면과 명령은 같은 원고와 같은 되돌리기 이력을 씁니다.
재생의 조작은 아래 「AI가 고치는 동안 화면에서 보기」에 있습니다.

### AI 세션을 작품 폴더에서 열기

AI 세션은 작품 폴더에서 엽니다.
그 폴더의 `CLAUDE.md`(Claude Code)와 `AGENTS.md`(Codex)는 같은 내용의 규칙 파일이고, 세션이 시작할 때 저절로 읽습니다.
규칙 파일에는 도구를 부르는 이름, 사용법 문서를 꺼내는 길, 기본 규칙(원고는 명령으로만 고친다 등), 화면에서 남긴 요청을 처리하는 짧은 순서와 도구 버전이 적힙니다.
그래서 「요청 처리해 줘」라고만 말해도 세션이 규칙 파일의 순서대로 요청을 읽고 고친 뒤 답을 답니다.

- 새로 만든 작품에는 규칙 파일이 저절로 생깁니다.
- 이미 있는 작품이나 도구를 새 버전으로 바꾼 뒤에는 도움말 창의 「이 작품에 AI 세션 규칙 파일 쓰기」를 누르거나 `export rules --work <작품>` 명령을 씁니다. 파일이 있으면 표시 주석 사이의 규칙 구역만 바꾸고 직접 적은 글은 그대로 둡니다.

### 편집이 막혔을 때

도구는 하루에 한 번 온라인 확인을 하고, 오래 확인하지 못하면 원고를 고치는 일만 막습니다(자세한 규칙은 [설치와 설정의 「온라인 확인」](install.md#온라인-확인)).
화면 도움말 창(머리말 오른쪽 물음표)의 「알림 받기」 줄 옆 「지금 확인」 버튼을 누르면 원고를 건드리지 않고 온라인 확인을 지금 한 번 합니다.
AI에게는 「온라인 확인을 다시 해 줘」라고 하면 됩니다.
다만 네트워크가 막힌 AI 샌드박스 안에서는 AI가 확인하지 못하므로, 그때는 AI가 알려 주는 대로 직접 「지금 확인」을 한 번 누릅니다.

### 사용법 문서

세션이 명령을 알려면 사용법 문서(`SKILL.md`)가 필요합니다.
도움말 창의 「AI 세션용 사용법 문서 내보내기」를 누르고 폴더를 고르면 그 아래 `webtoon-studio/SKILL.md`가 만들어집니다.
명령으로는 `export skill --to <스킬 폴더>`입니다.
Claude Code는 `~/.claude/skills`, Codex는 `~/.codex/skills`를 주면 스킬로 읽습니다.

### AI가 고치는 동안 화면에서 보기

화면을 열어 둔 동안 AI 세션이 명령으로 원고를 고치면, 「AI」 이름표가 붙은 커서가 버튼을 누르고 창을 띄우고 글자를 치고 대상을 끌어 옮기는 모습으로 그 일을 차례로 보여 줍니다.
고친 내용은 명령을 실행할 때 이미 원고에 저장되어 있고, 재생은 보여 주기만 합니다.

- 위쪽 가운데 재생 띠에 몇 번째 작업인지와 지금 하는 일이 보입니다.
- 띠를 누르면 작업 목록이 펼쳐지고, 속도(느리게, 보통, 빠르게), 잠시 멈춤(Space), 끝으로 건너뛰기(Esc)를 고를 수 있습니다. 끝으로 건너뛰면 바로 최종 모습이 됩니다.
- 재생하는 동안에는 편집이 잠깁니다. 보기, 스크롤, 확대는 됩니다. 끝나거나 건너뛰면 잠금이 풀립니다.
- 끌거나 글을 치던 중에 세션이 고치면 하던 일을 마친 뒤에 재생합니다.
- 화면을 닫아 둔 동안 고친 것은 재생하지 않고, 다시 열면 최종 모습으로 보입니다.
- 머리말의 「더 보기」(점 세 개) 안 재생 버튼으로 재생을 끄고 켭니다. 끄면 세션이 고친 것이 바로 최종 모습으로 보이고 알림만 뜹니다.

### 화면 확인과 요청

AI 세션이 화면 모습을 직접 확인하는 `render screen` 명령에는 기기에 깔린 크롬이나 엣지가 필요합니다.
사람은 컷, 말풍선, 텍스트를 두 번 눌러 「요청 달기」 창을 열고 AI 세션에게 수정이나 질문을 남길 수 있습니다.
요청의 상태는 열림(세션이 처리할 차례), 처리됨(세션이 처리하고 사람의 확인을 기다림), 확인 완료입니다.
서랍의 「요청」 탭에서 모아 봅니다.

<img src="images/request-flow.gif" width="960" alt="사람이 말풍선에 요청을 남기고, AI 세션이 읽어 처리하고, 사람이 확인 완료를 누르는 과정">

앞부분은 사람이 요청을 남기는 모습이고 뒷부분은 AI 세션이 그것을 읽어 처리하는 모습입니다.
오른쪽 터미널은 AI 세션 창을 본뜬 그림이지만, 적힌 요청, 명령, 답변은 실제로 Codex(`codex exec`)에 시켜 받은 것입니다.
기다린 시간은 줄였고, 긴 명령과 결과는 `…`로 줄여 보였습니다.

요청 하나가 지나가는 순서는 이렇습니다.

1. 사람이 말풍선을 두 번 눌러 「요청 달기」 창을 열고 메모를 적어 남깁니다.

   <img src="images/request/dialog.jpg" width="480" alt="말풍선 b002에 대한 요청 달기 창에 메모가 적힌 모습">

2. 서랍의 「요청」 탭에 요청이 열림으로 뜹니다.

   <img src="images/request/tab-open.jpg" width="480" alt="요청 탭에 q001이 열림으로 보이는 모습">

3. 사람이 AI 세션에게 말로 처리를 맡기면, 세션이 요청을 읽고 원고를 고치고 답을 달아 처리됨으로 바꿉니다. 화면에서는 그 편집이 재생됩니다.
4. 사람이 결과를 보고 마음에 들면 「확인 완료」를 눌러 닫습니다.

실제로 돌린 한 건은 이렇습니다.

- 남긴 요청(말풍선 b002): 이 말풍선 글자를 조금 더 크게 해 줘.
- AI 세션에게 한 말: 요청 처리해 줘
- 세션이 친 명령 중 요청과 원고에 닿은 것(읽기 명령 일부는 줄였습니다):

```bash
wts list request --ep ep01 --scope all
wts show text t002 --ep ep01 | grep -E 'size|content|overflow|lines|ko|Size'
wts set text t002 --size 26 --lang ko --ep ep01
wts reply request q001 --ep ep01 --text "글자 크기를 24px에서 26px로 키웠습니다. 두 줄 모두 말풍선 안에 잘 들어가는 것을 확인했습니다." --status resolved
```

- 상태 변화: 열림, 처리됨, 확인 완료. 글자 크기는 24에서 26으로 바뀌어 두 줄이 되었습니다.
- 세션의 마지막 답변: 1화 요청 `q001`을 처리했습니다. 말풍선 글자 크기를 24px에서 26px로 키웠습니다. 렌더링 결과에서 글자가 잘리지 않는 것을 확인했습니다. 요청에 답변을 남기고 해결 완료로 변경했습니다. 남은 요청은 없습니다.

## 11. 그림은 누가 만드나

이 도구는 그림을 만들지 않습니다.
이미지 생성 API를 부르지 않고, API 키를 묻거나 받지도 않습니다.
컷 그림은 다음 두 길 가운데 하나로 들어옵니다.

- 쓰는 사람의 AI 세션이 자기 이미지 생성 기능으로 그림을 만들어 넣습니다. 그 세션이 구독이나 계정으로 쓸 수 있는 기능이고, 이 도구는 만들어진 PNG 파일만 받습니다.
- 사람이 직접 그리거나 다른 프로그램으로 만든 그림 파일을 넣습니다.

이미지를 만들 수 없는 AI 세션이라면 준비한 그림을 폴더에 두고 「이 폴더의 그림으로 컷을 넣어 줘」라고 시키면 됩니다.
AI가 그림을 만들어 넣을 때는 프롬프트와 만든 도구를 생성 기록으로 함께 남깁니다(`add cut --gen ai=yes --gen tool=<도구> --gen prompt=<기록 위치>`).
기록이 빠진 그림은 출력 전 점검이 알려 줍니다.

그림이 하나도 없어도 쓸 수 있는 기능이 많습니다.

- 단색 컷: `./webtoon-studio add cut --color '#000000' --size 1080x600`처럼 색과 크기만으로 컷을 만들어 제목이나 장면 전환에 씁니다.
- 말풍선, 글자, 글자 효과: 아래 12절의 기능은 모두 그림 없이 동작합니다.
- 집중선: `add overlay --lines radial`처럼 도구가 계산으로 그립니다.
- 기본 효과 소재: 반짝이, 빛 번짐, 꽃잎, 만화 기호, 구분 띠, 스크린톤 18가지가 도구 안에 들어 있습니다(`add overlay --image <이름> --builtin`).

## 12. 표현 기능 예시

아래 그림은 모두 이 도구로 만들어 이미지로 내보낸 것을 잘랐습니다.
배경 그림은 AI 세션이 만든 한 장을 여러 번 썼습니다.
각 칸의 굵은 글씨는 화면의 이름, 그 옆은 명령에 주는 값입니다.
명령마다 모든 옵션은 `./webtoon-studio <동사> <대상> --help`로 볼 수 있습니다.
아래 명령 예시는 회차 폴더(`<작품 폴더>/ep01`)에서 친다고 보고 적었고, 다른 곳에서 칠 때는 끝에 `--ep <회차 폴더>`를 붙입니다.
말풍선, 텍스트, 그림의 ID(`b004`, `t005`, `o001`)는 시연 작품의 것이고, 실제로는 명령 결과의 `created`로 받은 ID를 씁니다.
AI 세션에게는 칸 아래의 쓰임처럼 장면을 말로 설명해도 되고, 이름을 짚어 시켜도 됩니다.

### 말풍선 모양

16가지 모양을 같은 대사와 같은 크기로 그렸습니다.
화면에서는 넣기 막대의 「말풍선」 창에서 고르고, 명령으로는 `add balloon --preset <값>`입니다.

- <img src="images/balloons/oval.jpg" width="200" alt="타원"><br>**타원** `oval`<br>보통 대사
- <img src="images/balloons/rect.jpg" width="200" alt="사각"><br>**사각** `rect`<br>보통 대사, 또박또박 하는 말, 글이 많은 대사
- <img src="images/balloons/thought.jpg" width="200" alt="생각"><br>**생각** `thought`<br>속마음, 생각
- <img src="images/balloons/radial.jpg" width="200" alt="방사선"><br>**방사선** `radial`<br>가는 선이 둘러싼 원형 풍선. 속마음, 깨달음, 힘주어 강조하는 말
- <img src="images/balloons/narration.jpg" width="200" alt="내레이션"><br>**내레이션** `narration`<br>상자째 넣는 내레이션, 장소와 시간 안내, 독백
- <img src="images/balloons/ornate.jpg" width="200" alt="장식 내레이션"><br>**장식 내레이션** `ornate`<br>안쪽 테두리와 모서리 장식이 있는 내레이션 상자. 회상, 옛이야기, 판타지 해설
- <img src="images/balloons/subtitle.jpg" width="200" alt="반투명 자막"><br>**반투명 자막** `subtitle`<br>그림 위에 까는 어두운 반투명 띠 상자. 장소와 시간 자막, 화면 밖 해설
- <img src="images/balloons/shout.jpg" width="200" alt="외침"><br>**외침** `shout`<br>외침, 놀람, 화난 목소리
- <img src="images/balloons/burst.jpg" width="200" alt="폭발"><br>**폭발** `burst`<br>비명, 충격, 폭발하듯 터지는 고함
- <img src="images/balloons/jagged.jpg" width="200" alt="찢긴 외침"><br>**찢긴 외침** `jagged`<br>찢긴 종이 같은 불규칙한 꺾인 윤곽. 다급한 외침, 분노, 갑작스러운 고함
- <img src="images/balloons/double.jpg" width="200" alt="겹선"><br>**겹선** `double`<br>힘주어 하는 말, 선언, 강조
- <img src="images/balloons/whisper.jpg" width="200" alt="속삭임"><br>**속삭임** `whisper`<br>속삭임, 귓속말, 혼잣말처럼 작은 목소리
- <img src="images/balloons/wobble.jpg" width="200" alt="떨림"><br>**떨림** `wobble`<br>떨리는 목소리, 겁먹음, 아픔, 힘이 빠진 말
- <img src="images/balloons/icicle.jpg" width="200" alt="고드름"><br>**고드름** `icicle`<br>차갑게 식은 말투, 냉랭한 대꾸, 싸늘한 분노
- <img src="images/balloons/electric.jpg" width="200" alt="전자음"><br>**전자음** `electric`<br>전화, 무전, 방송, 스피커를 거친 목소리
- <img src="images/balloons/angular.jpg" width="200" alt="각진"><br>**각진** `angular`<br>로봇, 인공지능, 시스템 안내처럼 딱딱한 기계 말투

AI에게 시키는 말 예시: 「c003에 찢긴 외침 말풍선으로 "거기 서!"를 넣고 꼬리는 인물 입 쪽으로 해 줘」

```bash
./webtoon-studio add balloon --cut c003 --preset jagged --box 40,40,360,190 --tail-tip 170,330 --text "거기 서!"
```

### 말풍선 채움 효과와 윤곽 합치기

채움 효과는 어느 모양에나 걸립니다.
반투명은 0에서 1 사이 값, 그러데이션은 시작 색, 끝 색, 방향(0은 왼쪽에서 오른쪽, 90은 위에서 아래), 그림자는 가로 어긋남, 세로 어긋남, 흐림, 색, 불투명도입니다.
윤곽 합치기는 모양이 겹친 말풍선 둘 이상을 한 윤곽으로 잇고, `unmerge balloon`으로 풉니다.

- <img src="images/fill-effects/base.jpg" width="240" alt="효과 없음"><br>**효과 없음** `oval`<br>기본 채움
- <img src="images/fill-effects/opacity.jpg" width="240" alt="반투명"><br>**반투명** `--fill-opacity 0.6`<br>뒤 그림이 비친다
- <img src="images/fill-effects/gradient.jpg" width="240" alt="그러데이션"><br>**그러데이션** `--fill-gradient '#ffffff,#ffb3d1,90'`<br>위에서 아래로 두 색
- <img src="images/fill-effects/shadow.jpg" width="240" alt="그림자"><br>**그림자** `--shadow 8,10,6,'#000000',0.55`<br>말풍선이 떠 보인다
- <img src="images/fill-effects/merge.jpg" width="240" alt="윤곽 합치기"><br>**윤곽 합치기** `merge balloon b001 b002`<br>겹친 두 말풍선을 한 윤곽으로

AI에게 시키는 말 예시: 「두 말풍선을 연분홍 그러데이션에 그림자를 넣고 하나로 이어 줘」

```bash
./webtoon-studio set balloon b004 --fill-gradient '#fff7d6,#ffc6dc,90' --shadow 6,8,6,'#000000',0.45
./webtoon-studio merge balloon b004 b005
```

### 글자 스타일

17가지 스타일을 같은 글자로 그렸습니다.
명령으로는 `add text --preset <값>`이고, 말풍선 안 대사는 `add balloon --text-preset <값>`입니다.

- <img src="images/text-styles/dialogue.jpg" width="200" alt="대사"><br>**대사** `dialogue`<br>보통 말소리
- <img src="images/text-styles/emphasis.jpg" width="200" alt="힘준 대사"><br>**힘준 대사** `emphasis`<br>힘주어 하는 말, 단호한 말, 강조
- <img src="images/text-styles/shout.jpg" width="200" alt="외침"><br>**외침** `shout`<br>외침, 놀람, 화난 목소리
- <img src="images/text-styles/whisper.jpg" width="200" alt="속삭임"><br>**속삭임** `whisper`<br>속삭임, 귓속말, 기어드는 목소리
- <img src="images/text-styles/thought.jpg" width="200" alt="속마음"><br>**속마음** `thought`<br>속으로 하는 말, 혼잣말
- <img src="images/text-styles/italic.jpg" width="200" alt="기울인 대사"><br>**기울인 대사** `italic`<br>전화나 방송 너머 목소리, 외국어, 회상 속 말처럼 결이 다른 말
- <img src="images/text-styles/narration.jpg" width="200" alt="내레이션"><br>**내레이션** `narration`<br>상황 설명, 해설 글
- <img src="images/text-styles/caption.jpg" width="200" alt="자막"><br>**자막** `caption`<br>그림 위에 바로 얹는 장소, 시간, 해설
- <img src="images/text-styles/system.jpg" width="200" alt="시스템 창"><br>**시스템 창** `system`<br>게임 상태 창, 알림, 메시지 화면의 글
- <img src="images/text-styles/title-gradient.jpg" width="200" alt="그러데이션 제목"><br>**그러데이션 제목** `title-gradient`<br>장 제목, 회차 제목, 강조 문구
- <img src="images/text-styles/sfx.jpg" width="200" alt="효과음"><br>**효과음** `sfx`<br>말풍선 밖 소리 글자
- <img src="images/text-styles/sfx-impact.jpg" width="200" alt="충격 효과음"><br>**충격 효과음** `sfx-impact`<br>쾅, 콰앙처럼 크게 터지는 소리
- <img src="images/text-styles/sfx-speed.jpg" width="200" alt="빠른 효과음"><br>**빠른 효과음** `sfx-speed`<br>휙, 슉처럼 빠르게 스치는 소리
- <img src="images/text-styles/sfx-soft.jpg" width="200" alt="작은 효과음"><br>**작은 효과음** `sfx-soft`<br>톡, 사락, 두근처럼 가볍고 작은 소리와 의태어
- <img src="images/text-styles/sfx-white.jpg" width="200" alt="흰 효과음"><br>**흰 효과음** `sfx-white`<br>밤이나 어두운 그림 위의 소리
- <img src="images/text-styles/sfx-glow.jpg" width="200" alt="빛나는 효과음"><br>**빛나는 효과음** `sfx-glow`<br>번쩍, 반짝, 마법이나 빛이 터지는 소리
- <img src="images/text-styles/sfx-shake.jpg" width="200" alt="떨리는 효과음"><br>**떨리는 효과음** `sfx-shake`<br>덜덜, 부들부들, 두근두근처럼 떨리거나 흔들리는 소리

AI에게 시키는 말 예시: 「컷 오른쪽 아래에 충격 효과음으로 "쾅!"을 기울여 넣어 줘」

```bash
./webtoon-studio add text --cut c003 --preset sfx-impact --box 430,600,340 --content "쾅!" --rotate -8
```

### 글자 효과

글자 효과는 대사와 효과음 모두에 걸리고 외곽선, 회전, 기울임과 함께 씁니다.
읽어야 하는 대사보다는 큰 효과음과 제목에 쓰는 편이 잘 읽힙니다.

- <img src="images/text-effects/base.jpg" width="220" alt="기본"><br>**기본** `sfx`<br>효과음 스타일 그대로
- <img src="images/text-effects/gradient.jpg" width="220" alt="그러데이션"><br>**그러데이션** `--fill-gradient '#ffe14d,#ff5a1f'`<br>글자 안을 두 색으로
- <img src="images/text-effects/glow.jpg" width="220" alt="빛 번짐"><br>**빛 번짐** `--glow '#fff3a0,16'`<br>글자 둘레가 빛난다
- <img src="images/text-effects/shadow.jpg" width="220" alt="그림자"><br>**그림자** `--shadow 6,8,3,'#000000',0.7`<br>글자 아래 그림자
- <img src="images/text-effects/shake.jpg" width="220" alt="흔들림"><br>**흔들림** `--effect shake,8`<br>글자마다 조금씩 어긋난다

AI에게 시키는 말 예시: 「"덜덜"이 떨리게 흔들림을 세게 넣고, 제목은 노란 빛이 나게 해 줘」

```bash
./webtoon-studio set text t005 --effect shake,7
./webtoon-studio set text t011 --glow '#fff3a0,18'
```

### 이미지 효과: 페이드, 흐림, 집중선

페이드는 컷이 그 변에서 원고 바탕색으로 서서히 풀리는 장면 전환이고 값은 풀리는 길이(1~5000)입니다.
흐림은 1~40이고 말풍선과 글자는 흐려지지 않습니다.
집중선은 그림 파일 없이 도구가 그리고, 선 수, 굵기, 색, 중심, 가운데 빈 영역을 옵션으로 바꿉니다.

- <img src="images/image-effects/base.jpg" width="240" alt="원본"><br>**원본** <br>효과 없음
- <img src="images/image-effects/fade-top.jpg" width="240" alt="위 페이드"><br>**위 페이드** `--fade-top 260`<br>위에서 바탕색으로 풀린다
- <img src="images/image-effects/fade-bottom.jpg" width="240" alt="아래 페이드"><br>**아래 페이드** `--fade-bottom 260`<br>아래로 풀린다
- <img src="images/image-effects/fade-left.jpg" width="240" alt="왼쪽 페이드"><br>**왼쪽 페이드** `--fade-left 260`<br>왼쪽으로 풀린다
- <img src="images/image-effects/fade-right.jpg" width="240" alt="오른쪽 페이드"><br>**오른쪽 페이드** `--fade-right 260`<br>오른쪽으로 풀린다
- <img src="images/image-effects/blur-3.jpg" width="240" alt="흐림 3"><br>**흐림 3** `--blur 3`<br>살짝 초점이 풀린다
- <img src="images/image-effects/blur-8.jpg" width="240" alt="흐림 8"><br>**흐림 8** `--blur 8`<br>회상, 꿈
- <img src="images/image-effects/blur-16.jpg" width="240" alt="흐림 16"><br>**흐림 16** `--blur 16`<br>형체만 남는다
- <img src="images/image-effects/lines-radial.jpg" width="240" alt="방사 집중선"><br>**방사 집중선** `--lines radial`<br>가운데로 모이는 선
- <img src="images/image-effects/lines-vertical.jpg" width="240" alt="세로 집중선"><br>**세로 집중선** `--lines vertical`<br>위아래 끝에서 들어오는 선
- <img src="images/image-effects/lines-horizontal.jpg" width="240" alt="가로 집중선"><br>**가로 집중선** `--lines horizontal`<br>좌우 끝에서 들어오는 속도선

AI에게 시키는 말 예시: 「회상 컷은 색을 바래게 하고 살짝 흐리게, 위아래는 풀리게 해 줘」

```bash
./webtoon-studio set cut c005 --saturation -50 --temperature 30 --blur 4 --fade-top 220 --fade-bottom 220
./webtoon-studio add overlay --lines radial --cut c003 --lines-count 140 --lines-inner 0.4 --lines-center 0.62,0.5 --opacity 0.8
```

### 기본 효과 소재

도구 안에 든 소재 18가지입니다(목록은 `./webtoon-studio list image --builtin`).
화면에서는 「그림 얹기」 창의 「기본 소재」 탭에서 고르고, 명령으로는 `add overlay --image <이름> --builtin`입니다.
아래 그림은 소재 자체가 보이게 같은 바탕에 그대로 얹었고, 실제 컷에서는 칸에 적은 섞기 방식을 권합니다.
구분 띠는 폭이 800이라 가운데 부분만 잘라 보였고, 스크린톤은 400 크기로 줄여 얹었습니다.

- <img src="images/builtin/sparkle-star.jpg" width="160" alt="네 갈래 반짝이"><br>**네 갈래 반짝이** `sparkle-star`<br>반짝이, 권하는 섞기: `--blend screen`
- <img src="images/builtin/sparkle-cluster.jpg" width="160" alt="반짝이 무리"><br>**반짝이 무리** `sparkle-cluster`<br>반짝이, 권하는 섞기: `--blend screen`
- <img src="images/builtin/sparkle-glint.jpg" width="160" alt="빛 반사 십자"><br>**빛 반사 십자** `sparkle-glint`<br>반짝이, 권하는 섞기: `--blend screen`
- <img src="images/builtin/glow-soft.jpg" width="160" alt="부드러운 빛 번짐"><br>**부드러운 빛 번짐** `glow-soft`<br>빛 번짐, 권하는 섞기: `--blend screen`
- <img src="images/builtin/glow-flare.jpg" width="160" alt="렌즈 플레어"><br>**렌즈 플레어** `glow-flare`<br>빛 번짐, 권하는 섞기: `--blend screen`
- <img src="images/builtin/glow-halo.jpg" width="160" alt="방사 후광"><br>**방사 후광** `glow-halo`<br>빛 번짐, 권하는 섞기: `--blend screen`
- <img src="images/builtin/petal-cherry.jpg" width="160" alt="벚꽃 꽃잎 하나"><br>**벚꽃 꽃잎 하나** `petal-cherry`<br>꽃잎, 권하는 섞기: 그대로
- <img src="images/builtin/petals-falling.jpg" width="160" alt="흩날리는 꽃잎"><br>**흩날리는 꽃잎** `petals-falling`<br>꽃잎, 권하는 섞기: 그대로
- <img src="images/builtin/mark-sweat.jpg" width="160" alt="땀방울"><br>**땀방울** `mark-sweat`<br>만화 기호, 권하는 섞기: 그대로
- <img src="images/builtin/mark-anger.jpg" width="160" alt="화남 표시"><br>**화남 표시** `mark-anger`<br>만화 기호, 권하는 섞기: 그대로
- <img src="images/builtin/mark-surprise.jpg" width="160" alt="놀람 표시"><br>**놀람 표시** `mark-surprise`<br>만화 기호, 권하는 섞기: 그대로
- <img src="images/builtin/mark-sigh.jpg" width="160" alt="한숨 연기"><br>**한숨 연기** `mark-sigh`<br>만화 기호, 권하는 섞기: 그대로
- <img src="images/builtin/divider-flower.jpg" width="160" alt="꽃문양 구분 띠"><br>**꽃문양 구분 띠** `divider-flower`<br>구분 띠, 권하는 섞기: 원고 위(`--page`)
- <img src="images/builtin/divider-dots.jpg" width="160" alt="점선 구분 띠"><br>**점선 구분 띠** `divider-dots`<br>구분 띠, 권하는 섞기: 원고 위(`--page`)
- <img src="images/builtin/divider-line.jpg" width="160" alt="겹선 구분 띠"><br>**겹선 구분 띠** `divider-line`<br>구분 띠, 권하는 섞기: 원고 위(`--page`)
- <img src="images/builtin/tone-dots.jpg" width="160" alt="망점 스크린톤"><br>**망점 스크린톤** `tone-dots`<br>스크린톤, 권하는 섞기: `--blend multiply --opacity 0.5`
- <img src="images/builtin/tone-gradient.jpg" width="160" alt="망점 그러데이션"><br>**망점 그러데이션** `tone-gradient`<br>스크린톤, 권하는 섞기: `--blend multiply --opacity 0.5`
- <img src="images/builtin/tone-lines.jpg" width="160" alt="사선 스크린톤"><br>**사선 스크린톤** `tone-lines`<br>스크린톤, 권하는 섞기: `--blend multiply --opacity 0.5`

AI에게 시키는 말 예시: 「별 옆에 반짝이 무리를 밝게 얹고, 놀란 고양이 머리 옆에 놀람 표시를 붙여 줘」

```bash
./webtoon-studio add overlay --image sparkle-cluster --builtin --cut c004 --at 610,520 --blend screen
./webtoon-studio add overlay --image mark-surprise --builtin --cut c003 --at 310,470
```
