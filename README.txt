탄막 피하기 - VS Code 프로젝트

[실행 방법]
1. 이 폴더 전체를 VS Code에서 엽니다.
2. index.html 파일을 엽니다.
3. Live Server 확장 프로그램을 사용한다면 'Go Live'를 누릅니다.
   (확장 프로그램이 없어도 index.html을 브라우저에서 직접 열 수 있습니다.)

[파일 구성]
- index.html    : 홈 화면 / 전체 메뉴
- style.css     : 홈, 안내, 결과, 랭킹, 미션 공통 디자인
- game.html     : 실제 탄막 피하기 게임
- guide.html    : 게임 방법
- result.html   : 최근 플레이 결과
- rank.html     : 이 브라우저에 저장된 점수 랭킹
- missions.html : 플레이 기록 기반 미션

[기록 저장 안내]
게임 기록은 브라우저의 localStorage에 저장됩니다. 따라서 같은 브라우저/기기에서 확인할 수 있으며,
다른 사람과 공유되는 온라인 랭킹은 아닙니다. 브라우저 데이터 삭제 시 기록도 사라질 수 있습니다.
