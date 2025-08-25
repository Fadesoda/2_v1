# 💰 미니 가계부 (모바일/PWA)

모바일 친화적 **PWA(설치형 웹앱)** 가계부입니다. GitHub Pages에 배포하면 휴대폰 홈 화면에 앱처럼 추가할 수 있어요.

## 기능
- 수입/지출 기록, 자동 합계(총 수입/지출/잔액)
- **오늘 날짜 자동 입력**, 버튼 큰 터치 영역
- **두 번 클릭 삭제**(안전), 오프라인 동작(Service Worker)
- JSON 백업/복원

## 빠른 시작
1. zip 압축 해제 → `index.html` 더블 클릭으로 실행
2. 모바일 브라우저에서 열고 “홈 화면에 추가”

## GitHub Pages 배포
1. GitHub 리포지토리 생성 후 이 폴더 파일 업로드
2. Settings → Pages → Branch: `main` / Folder: `/ (root)` 저장
3. 배포 URL 접속 후 브라우저 메뉴에서 “Add to Home Screen”

## 구조
```
mini-ledger-mobile/
├── index.html
├── manifest.webmanifest
├── service-worker.js
├── icons/
│   ├── icon-192.png
│   └── icon-512.png
├── README.md
├── LICENSE
└── .gitignore
```

## 데이터
로컬 스토리지(`localStorage`)를 사용합니다. 기기/브라우저별로 데이터가 다릅니다.

## 라이선스
MIT
