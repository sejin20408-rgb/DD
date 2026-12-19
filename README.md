# Dear Dane

친구들과 즐기는 실시간 술래잡기 + 마피아 놀이를 도와주는 사이트입니다.
방 만들기, 역할 비밀 배정, 타이머, 음성·채팅, 위치 미니맵, 랭킹과 전적을 서버가 관리해요.

## 폴더 구성
- `server.js` : 서버 (Node.js + Socket.IO). 모든 규칙과 권한 검사는 여기서 처리해요.
- `public/index.html` : 화면 전체
- `public/bgm.mp3` : 배경음악 (인트로 15.8초 지점에서 화면이 켜지고, 이후 구간이 반복됩니다)
- `public/emblem.jpg` : 스폰·투타임·아주르 아이콘, 투타임 사망 표식

## 내 컴퓨터에서 실행
    npm install
    npm start        # http://localhost:3000

## GitHub에 올리기
1. github.com 에서 새 저장소(New repository)를 만듭니다.
2. "uploading an existing file"을 눌러 이 폴더 안의 파일을 **폴더 구조 그대로** 끌어다 놓고 Commit 합니다.
   (`server.js`, `package.json`, `render.yaml`, `.gitignore`, `README.md`, `public/` 폴더 전체)

## Render로 무료 배포
1. render.com 에서 GitHub로 로그인 > New > Web Service > 방금 만든 저장소 선택
2. Build Command `npm install`, Start Command `npm start`, Plan `Free` (render.yaml이 있어서 자동으로 채워져요)
3. 배포가 끝나면 나오는 `https://…onrender.com` 주소를 친구들에게 보냅니다.
   마이크와 위치 공유는 https 주소에서만 동작해요.

## 알아둘 점
- 개발자 계정은 실명 `이세진`이고 개발자 키는 `claude`로 코드에 고정되어 있습니다. (`server.js`의 `DEV_KEY`)
  공개 저장소에 올리면 누구나 키를 볼 수 있으니, 비공개(Private) 저장소를 쓰거나 키를 바꿔 주세요.
- 계정, 칭호, 기록(악의, 승리, 킬, 플레이 시간)은 `accounts.json`에 저장돼요.
  무료 플랜은 재시작·재배포 때 이 파일이 사라질 수 있습니다. 유지하려면 유료 디스크를 붙이고 환경변수 `DATA_DIR`에 그 경로를 넣으세요.
- 칭호 지급 목록은 `server.js`의 `TITLE_GRANTS`에 있고, 개발자는 로비의 "칭호 관리"에서 직접 만들어 부여할 수 있어요.
- 방 정보는 서버 메모리에 있어서 서버가 하나일 때만 정상 동작해요. 여러 대로 늘리지 마세요.
- 일부 통신망에서는 음성이 연결되지 않을 수 있어 TURN 서버(coturn 등)가 필요할 수 있습니다.
- 배경음악 파일은 직접 올리신 영상에서 추출한 것이니, 저작권이 있는 곡이면 공개 배포 전에 확인해 주세요.
