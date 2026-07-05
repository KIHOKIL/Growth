# 🚀 Growth Repository

개인 성장을 위한 통합 학습 기록소입니다. 강의, 자료, 코드, 기술, 경험 등을 체계적으로 기록하고 관리합니다.

---

## 📁 폴더 구조 및 가이드

### 📚 [Lectures/](./Lectures) - 강의 및 교육 자료
다양한 플랫폼의 강의 자료 및 학습 노트를 저장합니다.
- **Platform/**: Udemy, Coursera, Inflearn, YouTube 등 플랫폼별 분류
- **Topic/**: 언어, 프레임워크, DevOps 등 주제별 분류
- **Notes/**: 강의별 상세 노트

**작성 예시:**
```
Lectures/Platform/Udemy/Python_Advanced/notes.md
```

---

### 📖 [Learning-Resources/](./Learning-Resources) - 학습 자료 및 링크
아티클, 문서, 책 추천 등을 저장합니다.
- **Articles/**: 블로그, 기술 기사
- **Documentation/**: 공식 문서 요약
- **Books/**: 책 추천 및 요약
- **Links.md**: 카테고리별 유용한 링크 모음

---

### 💻 [Code-Samples/](./Code-Samples) - 코드 샘플 및 스니펫
실제 작성한 코드 샘플, 패턴, 스니펫을 저장합니다.
- **Language/**: Python, JavaScript, Go, Java 등 언어별
- **Framework/**: React, Django, Spring 등 프레임워크별
- **Patterns/**: 디자인 패턴, 모범 사례
- **Snippets/**: 자주 사용하는 코드 조각

---

### 🎯 [Skills/](./Skills) - 기술 및 스킬 개발
습득한 기술, 스킬, 자격증을 정리합니다.
- **Technical/**: 프로그래밍, DevOps, 데이터 등 기술 스킬
- **Soft-Skills/**: 커뮤니케이션, 리더십, 시간관리
- **Certificates/**: 자격증, 수료증 기록

---

### 📊 [Experience/](./Experience) - 경험 및 회고
프로젝트, 문제 해결, 테스트 경험을 기록합니다.
- **Projects/**: 개인/팀 프로젝트 기록
- **Challenges/**: 코딩 테스트, 알고리즘 문제 풀이
- **Retrospective/**: 프로젝트 회고, 배운 점
- **Learnings/**: 실무에서 얻은 교훈

---

### 📝 [Weekly-Notes/](./Weekly-Notes) - 주간 학습 기록
매주 배운 내용을 요약합니다.
- **YYYY-MM-WN/** 형식으로 폴더 구성 (예: 2026-01-W1)
- 주간 요약, 성과, 다음주 목표 기록

**파일 예시:**
```
Weekly-Notes/2026-01-W1/summary.md
```

---

### 🔖 [Bookmarks/](./Bookmarks) - 읽을 것들 모음
나중에 읽을 자료들을 임시로 저장합니다.
- 링크와 간단한 설명
- 읽은 후 해당 폴더로 이동

---

## 📋 파일 작성 가이드

### 1️⃣ 강의/학습 노트 템플릿
```markdown
---
date: 2026-01-05
category: 강의
platform: Udemy
topic: Python Advanced
instructor: John Doe
duration: 12 hours
status: In Progress
rating: ⭐⭐⭐⭐⭐
link: https://...
---

# 강의 제목

## 📌 주요 학습 내용
- 포인트 1
- 포인트 2
- 포인트 3

## 💡 실제 적용 가능한 부분
- 적용 1
- 적용 2

## 💻 연습 코드
\`\`\`python
# 코드 예시
\`\`\`

## 🔗 참고 자료
- [링크명](URL)

## ⚡ 다음 학습 주제
- 주제 1
```

### 2️⃣ 일일 기록 템플릿
```markdown
# 2026-01-05 (월요일)

## 📚 오늘 배운 것
- 학습 항목 1
- 학습 항목 2
- 학습 항목 3

## 💻 작성한 코드
### 문제
어떤 문제를 풀었는가?

### 해결책
\`\`\`python
# 코드
\`\`\`

### 배운 점
- 포인트 1
- 포인트 2

## 🎯 내일 계획
- [ ] 계획 1
- [ ] 계획 2

## 💭 오늘의 회고
자유롭게 작성...
```

### 3️⃣ 프로젝트 기록 템플릿
```markdown
---
date_started: 2026-01-01
date_ended: 2026-01-15
project_name: 프로젝트명
team_size: 1명
skills: Python, Django, PostgreSQL
status: Completed
link: https://...
---

# 프로젝트명

## 📝 프로젝트 개요
프로젝트에 대한 설명

## 🎯 목표
- 목표 1
- 목표 2

## 🔧 사용 기술 및 도구
- 기술 1
- 기술 2

## 📊 주요 성과
- 성과 1
- 성과 2

## 😊 배운 점
- 교훈 1
- 교훈 2

## 🚀 개선할 점
- 개선 사항 1
- 개선 사항 2
```

---

## 🔄 사용 워크플로우

### 1단계: 로컬 환경에서 작성
Obsidian 또는 텍스트 에디터에서 Markdown으로 작성

### 2단계: 커밋 및 푸시
```bash
git add .
git commit -m "2026-01-05: Python 강의 노트 추가"
git push origin main
```

### 3단계: GitHub에서 확인
브라우저에서 GitHub 저장소 접속하여 확인

---

## 📊 최근 업데이트

- 2026-01-05: 초기 구조 설정

---

## 💡 팁 및 모범 사례

### ✅ DO
- ✅ 정기적으로 기록하기 (최소 주 2-3회)
- ✅ 카테고리에 맞게 정리하기
- ✅ 날짜와 함께 기록하기
- ✅ 배운 점과 실용성 함께 기록하기
- ✅ 자주 커밋하기

### ❌ DON'T
- ❌ 흩어진 위치에 저장하기
- ❌ 너무 길게 작성하기 (핵심만)
- ❌ 오래된 것 무시하기
- ❌ 완벽함을 추구하기 (실행이 우선)

---

## 🎓 추가 리소스

### Obsidian 연동
- GitHub에 Obsidian vault 폴더로 동기화
- 로컬에서 작성 후 자동으로 버전 관리

### GitHub Actions (향후 추가 예정)
- 자동 README 업데이트
- 주간 요약 생성
- 통계 자동 계산

---

## 📞 자주 묻는 질문 (FAQ)

**Q: 얼마나 자주 업데이트해야 하나요?**
A: 최소 주 2-3회, 가능하면 매일 짧게라도 기록하세요.

**Q: 폴더 구조를 변경해도 되나요?**
A: 물론입니다! 자신의 스타일에 맞게 커스터마이징하세요.

**Q: 개인 정보를 기록해도 되나요?**
A: 저장소가 공개이므로 민감한 정보는 기록하지 마세요.

---

## 📈 성장 목표

- [ ] 월별 최소 40시간 학습
- [ ] 매주 1개 이상의 새로운 기술 학습
- [ ] 월 1-2개 프로젝트 완료
- [ ] 분기별 회고 작성

---

**마지막 업데이트**: 2026-01-05  
**저장소**: [KIHOKIL/Growth](https://github.com/KIHOKIL/Growth)

Happy Learning! 🎓✨
