# 골목 낙서방 (그림 퀴즈)

2–6명이 실시간으로 즐기는 한국어 그림 퀴즈입니다. 넷마블 캐치마인드를 참고했고, 배경은 밤에 문 여는 골목 문방구입니다.

- 접속 주소: https://hideonbush1753.github.io/golmok-badminton/doodle.html
- 초대 링크 형식: `doodle.html?room=ABCD`

## 구성

기존 골목길 게임과 같은 저장소와 배포 방식을 사용합니다. 다만 채점과 제시어 보호를 위해 **게임 규칙은 서버가 처리**합니다.

| 구분 | 위치 | 역할 |
|---|---|---|
| 화면(프런트엔드) | `golmok-badminton/doodle.html` + `doodle/` 리소스 | 그림판·입력·표시. GitHub Pages로 배포 |
| 게임 서버 | `golmok-relay/doodle.js`, `doodle-words.js` | 방 상태·타이머·출제 순서·채점·권한 검사. Cloudflare Worker + Durable Object(`DoodleRoom`), 경로 `/doodle/{방코드}` |
| 음성 | 브라우저끼리 직접 연결(PeerJS) | 기존 게임과 같은 방식. 서버에는 음성 ID와 마이크 상태만 전달 |

기존 중계 서버(`Room`, `/room/{코드}`)는 바꾸지 않았습니다. `worker.js`에는 `/doodle/` 경로 연결 한 줄만 추가했습니다.

## 게임 규칙

- 기본 5라운드, 라운드당 60초입니다. 출제자는 참가 순서대로 돌아가며, 연결이 끊긴 사람은 건너뜁니다.
- 제시어는 출제자 화면에만 전송합니다. 나머지 사람은 글자 수만 봅니다.
- 첫 정답자는 100점, 그 라운드 출제자는 30점을 받습니다. 첫 정답이 나오거나 시간이 끝나면 라운드가 종료됩니다.
  - 서버는 한 번에 메시지 하나씩 처리합니다. 그래서 동시에 정답을 보내도 점수는 한 번만 확정됩니다.
- 정답 비교 방식: 유니코드 NFC 정규화 → 앞뒤 공백 제거 → 연속 공백 1칸 → 영문 소문자.
  - 동의어는 `golmok-relay/doodle-words.js`에서 제시어마다 직접 지정합니다.
  - 예: `['휴대폰', '핸드폰', '스마트폰']`
- 상태 흐름: 대기(lobby) → 진행(playing) → 라운드 결과(result, 6초) → 최종 결과(final). 최종 결과에서 방장이 다시하기를 누르면 대기실로 돌아갑니다.
- 대기실에서 준비 완료가 2명 이상이면 방장이 시작할 수 있습니다. 시작하면 대기실에 있는 사람 모두가 참여합니다.
- 연결이 끊겼을 때 처리:
  - 재접속: 같은 브라우저는 저장된 토큰으로 같은 자리에 돌아옵니다. 현재 라운드, 남은 시간, 그림, 점수가 그대로 복구됩니다.
  - 출제자가 나가기를 누르면 그 라운드는 바로 끝나고 다음 순서로 넘어갑니다. 연결만 끊긴 경우에는 8초 안에 돌아오지 않으면 같은 처리를 합니다.
  - 방장이 나가기를 누르면 권한이 바로 다음 참가자에게 넘어갑니다. 연결만 끊긴 경우에는 10초 뒤에 넘어갑니다.
  - 게임 중에 1명만 남으면 바로 최종 결과로 넘어갑니다.

## 보안

- 닉네임과 채팅·정답은 화면에 `textContent`로만 넣습니다. 그래서 HTML로 해석되지 않습니다. 서버는 보이지 않는 제어문자와 방향 제어문자를 지우고 길이를 제한합니다(닉네임 10자, 입력 40자).
- 서버가 거부하는 요청:
  - 출제자가 아닌 사람의 그리기·되돌리기·전체 지우기 → `notdrawer`
  - 방장이 아닌 사람의 시작·다시하기 → `nothost`
  - 출제자의 정답 입력 → `drawerchat`
  - 허용 목록에 없는 색·굵기, 범위를 벗어난 좌표
  - 지나치게 많은 그림이나 메시지
- 채점은 서버만 합니다. 클라이언트는 "맞았다"는 신호를 보낼 수 없고, 입력한 글자만 보냅니다.

## 리소스 (ZIP → `doodle/`)

| 폴더 | 내용 |
|---|---|
| `01_backgrounds` | 문방구 배경(메인), `lobby-street`(대기실), `game-room`(게임방), 도화지·네이비·흰 캔버스 질감 |
| `02_characters/{id}-{state}.webp` | `characters.json`에서 경로를 읽습니다. 상태: idle(대기실), drawing(출제 중), thinking(정답 대기), correct(맞힘), timeout(시간 초과) |
| `03_props` | 연필·지우개(도구 버튼), 타이머, 정답·오답 도장(라운드 결과), 트로피(최종), 말풍선 |
| `04_ui` | 버튼 3종, 점수판, 타이머 막대, 캔버스 테두리, 채팅 말풍선. 이미지 위에 실제 HTML 글자를 렌더링 |
| `05_thumbnails` | 공유 미리보기(og:image), 아이콘 |
| `06_fonts` | 화면 전체 글꼴은 귀여운 **배민 주아체(Jua)** — KS X 1001 한글 2,350자 + 영문으로 줄인 woff2(약 200KB), 라이선스 `Jua-LICENSE.txt`(SIL OFL). 주아체에 없는 기호(○, · 등)는 Noto Sans CJK KR로 표시: Noto Sans CJK KR Regular/Bold. 원본은 각 14MB라서 KS X 1001 한글 2,350자 + 자모 + 영문·기호만 남겨 woff2로 줄였습니다(각 약 260KB). 목록에 없는 드문 글자는 기기 기본 글꼴로 표시됩니다. 라이선스: `NotoSansCJK-LICENSE.txt`(SIL OFL) |

PNG 원본은 웹용 WebP로 변환했습니다. 캐릭터는 256px, 소품은 192px입니다. 리소스 전체 용량은 43MB에서 약 1.5MB로 줄었습니다.

## 로컬 실행

필요한 것: Node.js 18 이상, Python 3

```bash
# 1) 게임 서버 (golmok-relay 폴더)
npx wrangler dev --port 8787 --ip 127.0.0.1

# 2) 화면 (golmok-badminton 폴더)
python3 -m http.server 8080

# 3) (선택) 음성 테스트용 PeerJS 서버
npm i peer express && node -e "const e=require('express'),h=require('http'),{ExpressPeerServer}=require('peer');const a=e(),s=h.createServer(a);a.use('/',ExpressPeerServer(s,{path:'/'}));s.listen(9000,'127.0.0.1')"
```

브라우저 두 개(또는 일반 창과 시크릿 창)로 아래 주소를 엽니다. 한쪽에서 방을 만들고, 다른 쪽에서 코드로 참여합니다.

```
http://127.0.0.1:8080/doodle.html?relay=ws://127.0.0.1:8787&ps=127.0.0.1:9000
```

- `relay`: 게임 서버 주소. 생략하면 운영 서버 `wss://golmok-relay.souohoo.workers.dev`를 씁니다.
- `ps`: PeerJS 서버 주소. 생략하면 PeerJS 공용 서버를 씁니다.
- 같은 브라우저의 두 탭은 저장소(토큰)를 같이 씁니다. 두 명으로 테스트할 때는 시크릿 창이나 다른 브라우저를 쓰세요.

## 배포

- 화면: `golmok-badminton`의 main 브랜치에 push하면 GitHub Pages에 반영됩니다.
- 서버: `golmok-relay`의 main 브랜치에 push하면 Cloudflare 연결 배포로 반영됩니다. `wrangler.toml`의 `migrations v2`가 `DoodleRoom`을 새로 등록합니다.

## 제시어 추가

`golmok-relay/doodle-words.js`의 `WORDS` 배열에 `['정답', '동의어1', '동의어2']` 형식으로 추가한 뒤 push합니다. 띄어쓰기가 다른 표현은 자동으로 인정되지 않으므로 필요하면 동의어로 넣으세요.
