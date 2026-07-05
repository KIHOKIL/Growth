# 🎓 AI 가 길 잃지 않는 코드베이스 & 토큰 비용 최적화

**채널**: 실밸개발자 (YouTube)  
**강의 제목**: AI 가 길 잃지 않는 코드베이스 & 토큰 비용 최적화  
**학습 날짜**: 2026-01-05  
**강의 길이**: 약 46분 (0:37 - 46:03)  
**난이도**: 중상  
**주요 기술**: Claude API, Prompt Caching, Python, DevOps  
**자료 출처**: [jha0313/skills_repo](https://github.com/jha0313/skills_repo)

---

## 📚 강의 구성

이 강의는 2부로 구성되어 있습니다:

### 1️⃣ **Part 1: AI-Ready 코드베이스 설계** (0:37 - 16:30)

AI 에이전트(Claude Code 등)가 "미로"처럼 느끼지 않고 효율적으로 작동하는 코드베이스를 만드는 방법

**2가지 핵심 단계**:
- **Codebase Sanity**: 에이전트가 잘못된 길로 들어가지 않게 함
- **Cartography**: 에이전트에게 명확한 내비게이션 제공

### 2️⃣ **Part 2: Token Efficiency & 비용 최적화** (16:30 - 46:03)

Claude API 사용량 증가에 따른 비용 폭증을 방지하는 기술적 대응책

**6가지 핵심 최적화 기법**:
- 무거운 탐색 작업 서브에이전트 위임
- 모델 성격에 맞는 최적 모델 선택
- 캐시 친화적 시스템 프롬프트 작성
- 끝난 작업 즉시 제거
- 반복 요청 결과 재사용
- 장기 세션 정기적 컴팩트

---

## 📁 강의 자료 구조

```
AI-Agent-Optimization/
├── README.md                          # 이 파일 (강의 소개)
├── NOTES.md                           # 강의 핵심 내용 정리
├── STUDY_GUIDE.md                     # 학습 가이드 및 체크리스트
├── resources/
│   ├── AI-Readiness-Cartography.md    # Part 1 상세 가이드
│   ├── Token-Efficiency-Guide.md      # Part 2 상세 가이드
│   ├── pricing-table.md               # 모델별 가격표
│   └── tools-setup.md                 # 도구 설치 및 설정
├── action_plan/
│   ├── week1.md                       # 주차별 액션 플랜
│   ├── week2.md
│   ├── week3.md
│   └── week4.md
├── examples/
│   ├── before-after-comparison.md     # 실제 개선 사례
│   └── cost-analysis-sample.md        # 비용 분석 예시
└── progress.md                        # 학습 진도 추적
```

---

## 🎯 학습 목표

이 강의를 이수하면 다음을 할 수 있습니다:

- ✅ AI 에이전트가 효율적으로 작동하는 코드베이스의 조건 이해
- ✅ 7가지 카테고리로 코드베이스 AI-Readiness 평가
- ✅ Claude API 토큰 사용량 분석 및 시각화
- ✅ 6가지 방법으로 토큰 비용 30-50% 절감
- ✅ 자동화된 모니터링 대시보드 구축
- ✅ 팀 플러그인화를 통한 조직 전체 표준화

---

## 📊 주요 개념

### AI-Ready 코드베이스의 7가지 평가 항목 (100점)

| 항목 | 배점 | 키워드 |
|------|------|--------|
| A. Navigation | 15 | CLAUDE.md, 네비게이션 |
| B. Context Quality | 20 | 문서, 교차참조 |
| C. Tribal Knowledge | 20 | 암묵적 지식, FAQ |
| D. Dependency Mapping | 15 | 의존성, 아키텍처 |
| E. Verification Gates | 15 | 자동검증, CI/CD |
| F. Freshness | 10 | 최신정보 유지 |
| G. Generative Testing | 5 | evals, benchmarks |

**등급**: 
- 90-100: AI-Native 🟢
- 75-89: AI-Ready 🟢
- 60-74: AI-Assisted 🟡
- 40-59: AI-Fragile 🟡
- <40: AI-Hostile 🔴

### 토큰 효율의 4가지 지표 (가중 합산)

| 지표 | 가중치 | 목표 |
|------|-------|------|
| Cache Utilization | 40% | ≥85% |
| Output Density | 20% | ~2% |
| Read Redundancy | 20% | 최소화 |
| Tool Economy | 20% | 2-10 범위 |

---

## 🚀 빠른 시작

### 1단계: 기초 이해 (1시간)
- [ ] NOTES.md 읽기
- [ ] 7가지 평가항목 이해
- [ ] 4가지 효율 지표 이해

### 2단계: 도구 설정 (30분)
- [ ] resources/tools-setup.md 따라하기
- [ ] `score.py` 설치
- [ ] `analyze_sessions.py` 설치

### 3단계: 실습 (1-2시간)
- [ ] 자신의 프로젝트 평가
- [ ] 토큰 사용량 분석
- [ ] 대시보드 생성

### 4단계: 개선 계획 (2시간)
- [ ] TOP 3 ROI 액션 선정
- [ ] action_plan/ 작성
- [ ] 팀 공유 및 실행

---

## 💡 핵심 인사이트

### 문제
- AI 에이전트: 코드베이스를 미로처럼 느낌
- 탐색에 토큰의 **80% 낭비**
- API 비용이 예측 불가능하게 증가

### 솔루션
1. **Cartography**: 명확한 지도 제공
2. **Prompt Caching**: 1/10 가격으로 재사용
3. **비용 게이트**: 예산 실시간 관리
4. **팀 표준화**: 플러그인화

### 기대효과
- 🎯 AI-Readiness: 40점 → 75점 (3개월)
- 💰 비용 절감: 30-50% (즉시 적용)
- ⚡ 개발 생산성: +40% (추정)
- 📊 가시성: 100% (대시보드)

---

## 📚 학습 자료

### 필수 자료
- **NOTES.md**: 강의 내용 완전 정리
- **STUDY_GUIDE.md**: 학습 체크리스트
- **resources/**: 상세 가이드 및 도구

### 보충 자료
- **examples/**: 실제 적용 사례
- **action_plan/**: 주차별 실행 계획
- **progress.md**: 진도 추적

---

## 🔗 외부 링크

- **원본 저장소**: [jha0313/skills_repo](https://github.com/jha0313/skills_repo)
- **유튜브 강의**: 실밸개발자 채널
- **AI-Readiness 루브릭**: skills_repo/references/scoring-rubric.md

---

## 📅 학습 시간표

| 단계 | 기간 | 목표 | 산출물 |
|------|------|------|--------|
| **기초** | 1주 | 개념 이해 | 학습 노트 |
| **실습** | 2주 | 도구 숙달 | 첫 번째 평가 리포트 |
| **적용** | 1주 | 개선 계획 | 액션 플랜 |
| **고도화** | 진행중 | 조직 표준화 | 팀 플러그인 |

---

## ✅ 체크리스트

### 완료 마크업
- [ ] NOTES.md 읽기
- [ ] 7가지 평가항목 이해
- [ ] 도구 설치
- [ ] 첫 번째 평가 실행
- [ ] 결과 분석
- [ ] TOP 3 액션 선정
- [ ] 팀에 공유
- [ ] 2주 후 재평가

---

**마지막 업데이트**: 2026-01-05  
**학습 상태**: 🔴 미시작 / 🟡 진행중 / 🟢 완료
