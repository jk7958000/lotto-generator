# 로또 생성기 🎱

> 로또 번호 랜덤 생성 + 최근 100회차 당첨번호 분석 대시보드  
> **PWA** 지원 — 모바일 홈 화면에 추가해서 앱처럼 사용 가능

## 기능

### 번호 생성기 (`index.html`)
- 1~10개 조합 선택 후 로또 번호(1–45) 랜덤 생성
- 번호 범위별 색상 구분 (노랑/파랑/빨강/회색/초록)
- 조합별 공유 버튼 (Web Share API / 클립보드 복사)
- 생성된 조합 저장 기능 (localStorage, 최대 50개)
- 생성 기록 (세션 내, 최근 20회)
- 앱 공유하기 버튼

### 당첨 대시보드 (`dashboard.html`)
- 최근 100회차(1031~1130회) 1등 당첨번호 목록
- 회차 검색 및 특정 번호 필터 + 하이라이트
- 번호별 출현 빈도 막대 차트 (1–45)
- 많이 나온 번호 TOP 5 / 안 나온 번호 TOP 5
- 페이지네이션 (10개씩)
- 앱 공유하기 버튼

### PWA
- 오프라인 동작 (Service Worker 캐싱)
- 홈 화면 추가 지원 (Android / iOS)
- 다크 테마 + 골드 액센트 네이티브 앱 느낌

## 프로젝트 구조

```
lotto-generator/
├── index.html          # 번호 생성기
├── dashboard.html      # 당첨번호 대시보드
├── manifest.json       # PWA 매니페스트
├── service-worker.js   # 오프라인 캐싱
├── icons/
│   ├── icon-192.svg    # 앱 아이콘 192×192
│   └── icon-512.svg    # 앱 아이콘 512×512
├── .gitignore
└── README.md
```

## GitHub Pages 배포 방법

```bash
# 1. Git 저장소 초기화
git init
git add .
git commit -m "Initial commit: Lotto Generator PWA"

# 2. GitHub에 새 저장소 생성 후 연결
git remote add origin https://github.com/<your-username>/lotto-generator.git
git branch -M main
git push -u origin main

# 3. GitHub 저장소 설정
#    Settings → Pages → Branch: main / (root) → Save
#    배포 완료 후 접속: https://<your-username>.github.io/lotto-generator/
```

> **주의**: 서비스워커가 동작하려면 `https://` 환경이 필요합니다.  
> GitHub Pages는 자동으로 HTTPS를 제공하므로 배포 직후 PWA로 설치 가능합니다.

## 로컬 미리보기

파일을 직접 열면 서비스워커가 비활성화됩니다. 로컬 HTTPS 서버를 이용하세요.

```bash
# Python 3
python -m http.server 8080

# Node.js (npx)
npx serve .

# VS Code Live Server 확장 프로그램 사용
```

## 기술 스택

- **HTML / CSS / Vanilla JS** — 외부 프레임워크 없음
- **Web Share API** — 모바일 네이티브 공유 시트
- **Service Worker + Cache API** — 오프라인 지원
- **localStorage** — 번호 저장 영속성
- **Google Fonts** — Black Han Sans, Noto Sans KR, Orbitron

## 라이선스

MIT
