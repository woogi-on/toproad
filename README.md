# 탑로드 러너 (앱 버전)

휴대폰 홈 화면에 설치해서 앱처럼 쓰는 웹앱(PWA)입니다. 처음 한 번 접속하면 이후에는 인터넷 없이도 실행됩니다.

## 1. GitHub Pages에 올리기
1. GitHub에서 새 저장소를 만듭니다 (예: `toproad`, Public).
2. 이 폴더의 파일 6개(index.html, manifest.json, sw.js, icon-180.png, icon-192.png, icon-512.png)를 그대로 업로드합니다.
3. 저장소 Settings → Pages → Branch를 `main` / `(root)`로 저장합니다.
4. 1~2분 뒤 `https://아이디.github.io/toproad/` 주소가 생깁니다.

## 2. 휴대폰에 설치
- 안드로이드(크롬): 주소 접속 → 메뉴(⋮) → "홈 화면에 추가" 또는 "앱 설치"
- 아이폰(사파리): 주소 접속 → 공유 버튼 → "홈 화면에 추가"

## 3. (선택) 플레이스토어용 APK 만들기
https://www.pwabuilder.com 에 위 주소를 넣으면 안드로이드 패키지(APK/AAB)를 만들 수 있습니다.

## 업데이트할 때
index.html을 바꾼 뒤 sw.js의 `toproad-v1`을 `toproad-v2`처럼 올려주면 설치된 앱도 새 버전으로 바뀝니다.

진행 상황은 휴대폰 브라우저 저장소에 저장됩니다. 앱을 지우면 기록도 지워집니다.
