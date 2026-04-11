# 🎵 홍지윤 음악 앱

홍지윤 가수의 최신 노래를 유튜브에서 검색하여 바로 들을 수 있는 웹 앱입니다.

## ✨ 주요 기능

- **최신 순 검색**: 홍지윤 관련 최신 동영상을 자동으로 정렬
- **실시간 재생**: 유튜브 임베디드 플레이어로 즉시 감상
- **반응형 디자인**: 모바일, 태블릿, PC 모두 최적화
- **PWA 지원**: 홈 화면에 추가하여 네이티브 앱처럼 사용
- **API 키 저장**: 한 번 입력하면 자동으로 저장

## 🚀 사용 방법

### 1. YouTube Data API 키 발급받기

1. [Google Cloud Console](https://console.cloud.google.com/apis/credentials) 접속
2. 새 프로젝트 생성 또는 기존 프로젝트 선택
3. "사용 설정" → "YouTube Data API v3" 선택
4. "인증 정보 만들기" → "API 키" 생성
5. 생성된 API 키를 복사

### 2. 앱 실행하기

#### 옵션 A: 로컬 서버로 실행 (권장)

```bash
# Python 이 설치된 경우
python -m http.server 8000

# Node.js 가 설치된 경우
npx serve .

# 그 후 브라우저에서 http://localhost:8000 접속
```

#### 옵션 B: 직접 파일 열기

`index.html` 파일을 브라우저에서 직접 열 수도 있습니다.

### 3. API 키 입력 및 사용

1. 앱에서 API 키 입력란에 복사한 키 입력
2. "최신 노래 검색하기" 버튼 클릭
3. 원하는 동영상 클릭하여 재생

## 📱 PWA 설치 방법

### 모바일 (Android/iOS)

**Android (Chrome):**
1. 앱 접속 후 메뉴 (⋮) → "홈 화면에 추가"
2. 앱 아이콘이 홈 화면에 추가됨

**iOS (Safari):**
1. 앱 접속 후 공유 버튼 탭
2. "홈 화면에 추가" 선택
3. 앱 아이콘이 홈 화면에 추가됨

### 데스크톱 (Chrome/Edge)

1. 앱 접속 후 주소창 오른쪽의 설치 아이콘 클릭
2. "설치" 버튼 클릭

## 🛠️ 기술 스택

- HTML5, CSS3, JavaScript (ES6+)
- YouTube Data API v3
- YouTube IFrame Player API
- PWA (Progressive Web App)
- Service Worker

## 📂 파일 구조

```
hongjiyun-app/
├── index.html      # 메인 앱 파일
├── manifest.json   # PWA 매니페스트
├── sw.js          # 서비스 워커
└── README.md      # 사용 설명서
```

## ⚠️ 주의사항

- YouTube Data API 는 일일 할당량 제한이 있습니다 (기본 10,000 단위)
- API 키는 본인만 사용하도록 관리해주세요
- 유튜브 이용정책을 준수해야 합니다

## 🎨 커스터마이징

앱의 색상, 레이아웃 등을 변경하려면 `index.html` 의 `<style>` 섹션을 수정하세요.

## 📄 라이선스

이 프로젝트는 개인 학습 목적으로 제작되었습니다.

---

즐거운 음악 감상 되세요! 🎵
