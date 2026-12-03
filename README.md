# 탑로드 좀비 디펜스 (앱 버전)

휴대폰 홈 화면에 설치해서 앱처럼 쓰는 웹앱(PWA)입니다. 처음 한 번 접속하면 이후에는 인터넷 없이도 실행됩니다.

## 1. GitHub Pages에 올리기
1. GitHub에서 새 저장소를 만듭니다 (예: `toproad`, Public).
2. 이 폴더의 파일 6개(index.html, manifest.json, sw.js, icon-180.png, icon-192.png, icon-512.png)를 그대로 업로드합니다.
3. 저장소 Settings → Pages → Branch를 `main` / `(root)`로 저장합니다.
4. 1~2분 뒤 `https://아이디.github.io/toproad/` 주소가 생깁니다.

## 2. 휴대폰에 설치
- 안드로이드(크롬): 주소 접속 → 메뉴(⋮) → "홈 화면에 추가" 또는 "앱 설치"
- 아이폰(사파리): 주소 접속 → 공유 버튼 → "홈 화면에 추가"

## 친구에게 링크 보내기
`https://아이디.github.io/toproad/` 주소만 보내면 됩니다.
- 안드로이드: 열자마자 [앱으로 설치하기] 버튼 → 설치 창이 바로 뜹니다.
- 아이폰: 버튼을 누르면 Safari에서 홈 화면에 추가하는 방법이 나옵니다(애플 정책상 자동 설치 창은 없음).
- 카카오톡으로 받은 링크는 자동으로 기본 브라우저(크롬/사파리)로 다시 열립니다.

## 3. (선택) 플레이스토어용 APK 만들기
https://www.pwabuilder.com 에 위 주소를 넣으면 안드로이드 패키지(APK/AAB)를 만들 수 있습니다.

## 업데이트할 때
index.html을 바꾼 뒤 sw.js의 `toproad-v3`를 `toproad-v4`처럼 올려주면 설치된 앱도 새 버전으로 바뀝니다.

진행 상황은 휴대폰 브라우저 저장소에 저장됩니다. 앱을 지우면 기록도 지워집니다.

## 온라인 랭킹 연결 (Firebase Realtime Database, 무료)
1. https://console.firebase.google.com 에서 새 프로젝트 만들기 (애널리틱스 꺼도 됨)
2. 왼쪽 메뉴 [빌드 → Realtime Database] → 데이터베이스 만들기 → 위치 아무거나 → "테스트 모드"로 시작
3. [규칙] 탭에 아래 내용 붙여넣고 게시
```json
{
  "rules": {
    "rank": {
      ".read": true,
      ".indexOn": ["s"],
      "$k": {
        ".write": true,
        ".validate": "newData.hasChildren(['n','s']) && newData.child('s').isNumber() && newData.child('s').val() < 100000 && newData.child('n').isString() && newData.child('n').val().length <= 10"
      }
    }
  }
}
```
4. 데이터베이스 주소(예: https://내프로젝트-default-rtdb.asia-southeast1.firebasedatabase.app)를 복사
5. index.html 에서 `const RANK_DB='';` 를 `const RANK_DB='복사한주소';` 로 바꾸고 다시 업로드
