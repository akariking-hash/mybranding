# 이영실 (BBang72) - 개인 브랜딩 포트폴리오

AI를 도구가 아닌 **'나의 역량'으로 만드는** 이영실의 개인 포트폴리오 웹사이트입니다.

## 🌟 개요

"AI 활용이 막막한 직장인에게 실무에 바로 적용 가능한 AI 협업 방법을 통해, 업무 생산성을 극대화하고 창의적인 일에 집중하는 즐거움을 제공합니다."

## 📱 기능

### 1. 소개 (Hero Section)
- 프로필 이미지
- 핵심 슬로건
- 이름 및 닉네임 표시
- CTA 버튼 (커피챗, Instagram)

### 2. 한 눈에 보는 이영실 (About Section)
- 이름, 닉네임, 전문분야, 키워드
- 한 줄 소개 및 미션

### 3. 철학 (Philosophy Section)
- 개인 철학 및 신념 공유

### 4. 역량 (Values Section)
**3가지 핵심 역량:**

1. **AI 워크 스마트** 🤖
   - 실전 AI 활용법 & 성공 사례
   - ChatGPT, Claude 등 실무 활용

2. **AI 동료 만들기** 🔧
   - No-code/Low-code 업무 자동화
   - 반복 작업 효율화

3. **데이터 인사이트 발견** 📊
   - AI를 활용한 데이터 분석
   - 의사결정을 위한 시각화

### 5. 연락처 (Contact Section)
- 기본 정보 표시
- 커피챗 신청 링크
- Instagram 연결

## 🎨 디자인 특징

- **색상 팔레트**: 검은색 배경(#0A0A0A) + 빨간색 포인트(#EF4444)
- **폰트**: 
  - 한글: Noto Sans KR
  - 영문: Inter
- **반응형 디자인**: 모바일, 태블릿, 데스크탑 최적화
- **애니메이션**: 부드러운 페이드인 효과 및 스크롤 네비게이션
- **네비게이션**: 고정 상단 네비 with 스무스 스크롤

## 📁 파일 구조

```
mybranding/
├── index.html              # 메인 페이지 (HTML + CSS + JS 인라인)
├── images/
│   └── img01.png           # 프로필 이미지
├── assets/                 # 추가 자산 폴더
└── README.md              # 이 파일
```

## 🚀 사용 방법

### 1. 로컬에서 실행

#### Python 서버 (권장)
```bash
cd "path/to/mybranding"
python -m http.server 8000
```
브라우저에서 `http://localhost:8000` 접속

#### 직접 열기
HTML 파일을 브라우저로 드래그 & 드롭하거나 더블클릭

### 2. 배포

static 호스팅 서비스(GitHub Pages, Vercel, Netlify 등)에 업로드

```bash
# GitHub Pages 예시
git add .
git commit -m "Initial commit"
git push origin main
```

## 🔗 링크

- **커피챗 신청**: https://forms.gle/5qdD4QCNPDdLqku2A
- **Instagram**: https://www.instagram.com/bbang72/

## 📝 커스터마이징

### 프로필 이미지 변경
`index.html`에서 다음 부분 수정:
```html
<img src="./images/img01.png" alt="이영실" class="profile-image">
```

### 텍스트 콘텐츠 수정
각 섹션의 텍스트를 원하는 내용으로 변경

### 색상 변경
CSS 스타일에서 색상값 변경:
- 빨간색: `#EF4444` 
- 검은색: `#0A0A0A`

### 링크 업데이트
- 커피챗 폼: `https://forms.gle/5qdD4QCNPDdLqku2A` 변경
- SNS 링크: 해당 URL 변경

## 🛠 기술 스택

- **HTML5**: 마크업
- **CSS3**: 스타일링 (인라인)
- **Vanilla JavaScript**: 상호작용
  - Intersection Observer (스크롤 애니메이션)
  - 스무스 스크롤 네비게이션

## 📱 브라우저 호환성

- Chrome (최신)
- Firefox (최신)
- Safari (최신)
- Edge (최신)

## ✨ 특징

✅ 반응형 디자인  
✅ 빠른 로딩 속도 (CDN Google Fonts)  
✅ SEO 최적화  
✅ 접근성 고려  
✅ 부드러운 애니메이션  
✅ 현대적인 UI/UX  

## 📧 연락처

궁금한 점이나 협업 제안이 있으시면 커피챗 신청 또는 Instagram DM으로 연락 주세요!

---

**© 2026 이영실 · BBang72**  
*"AI를 나의 역량으로, 더욱 스마트하게."*
