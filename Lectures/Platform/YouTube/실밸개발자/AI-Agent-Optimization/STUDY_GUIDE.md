# 📚 학습 가이드 & 체크리스트

**강의**: AI 가 길 잃지 않는 코드베이스 & 토큰 비용 최적화  
**예상 학습 시간**: 10-15시간 (4주)  
**필수 조건**: Python 기본, Git 이해

---

## 🎯 학습 단계별 계획

### 📖 1단계: 개념 이해 (1주차)

#### Day 1-2: 기초 개념 (3시간)
- [ ] NOTES.md 완독
- [ ] 7가지 평가항목 이해
- [ ] 4가지 효율 지표 숙지
- [ ] 모델별 가격표 암기

**활동**: 각 항목을 자신의 말로 정리

#### Day 3-4: 도구 이해 (2시간)
- [ ] resources/tools-setup.md 읽기
- [ ] score.py 기능 이해
- [ ] analyze_sessions.py 기능 이해
- [ ] build_dashboard.py 기능 이해

**활동**: 각 도구의 입출력 흐름도 그리기

#### Day 5-7: 실제 사례 (2시간)
- [ ] examples/before-after-comparison.md 읽기
- [ ] 실제 절감 효과 계산 연습
- [ ] 자신의 프로젝트에 적용 시뮬레이션

**활동**: 가상 프로젝트로 절감액 계산

**완료 지표**: ✅ 7가지 항목과 4가지 지표를 30초 내에 설명 가능

---

### 🔧 2단계: 도구 숙달 (2주차)

#### Day 1-2: 설치 및 설정 (2시간)
- [ ] Python 3.10+ 설치 확인
- [ ] score.py 다운로드 및 테스트
- [ ] analyze_sessions.py 다운로드 및 테스트
- [ ] 도구 실행 환경 구성

**활동**:
```bash
# 설치 확인
python3 --version

# 첫 실행
python3 ~/.claude/skills/ai-readiness-cartography/scripts/score.py --help
```

#### Day 3-5: 첫 평가 실행 (3시간)
- [ ] 자신의 주요 프로젝트 선택
- [ ] AI-Readiness 평가 실행
- [ ] 결과 분석
- [ ] 현재 점수 기록

**활동**:
```bash
# Step 1: 평가 실행
python3 score.py /path/to/my-project \
  --json /tmp/score.json

# Step 2: 결과 확인
cat /tmp/score.json | python3 -m json.tool

# Step 3: 대시보드 생성 (자동)
open /tmp/ai-readiness-map.html
```

#### Day 6-7: 토큰 분석 (2시간)
- [ ] 기존 Claude Code 세션 확인
- [ ] analyze_sessions.py 실행
- [ ] 토큰 사용 패턴 분석
- [ ] 효율 대시보드 생성

**활동**:
```bash
python3 analyze_sessions.py --repo $(pwd) \
  --out /tmp/session_analysis.json

python3 build_dashboard.py \
  --input /tmp/session_analysis.json \
  --out /tmp/efficiency_report.html
```

**완료 지표**: ✅ 현재 점수 파악 및 주요 약점 3가지 확인

---

### 💡 3단계: 분석 및 계획 (1주차)

#### Day 1-3: 결과 분석 (2시간)
- [ ] AI-Readiness 약점 분석
- [ ] ROI 액션 리스트 작성
- [ ] TOP 3 액션 선정
- [ ] 각 액션별 예상 시간 계산

**활동**: 자신의 프로젝트 현황
```
현재 점수: _____ / 100
약점 TOP 3:
1. _____________ (___점 감소)
2. _____________ (___점 감소)
3. _____________ (___점 감소)

ROI 액션 TOP 3:
1. _____________ (Effort: ___ / Impact: +__점)
2. _____________ (Effort: ___ / Impact: +__점)
3. _____________ (Effort: ___ / Impact: +__점)
```

#### Day 4-7: 액션 플랜 작성 (2시간)
- [ ] action_plan/week1.md 작성
- [ ] 팀/리더에게 계획 공유
- [ ] 피드백 수집 및 조정
- [ ] 실행 승인 획득

**활동**: action_plan/ 템플릿 채우기

**완료 지표**: ✅ TOP 3 액션에 대한 상세 계획 수립

---

### 🚀 4단계: 실행 및 개선 (2주차)

#### Day 1-3: 첫 번째 액션 (4시간)
- [ ] 액션 1 시작
- [ ] 진행상황 progress.md에 기록
- [ ] 일일 스탠드업
- [ ] 중간 검토

**활동**:
```
액션 1: CLAUDE.md 작성
- 목표: Navigation 항목 +5점
- 예상 시간: 3시간
- 실제 시간: ___ 시간
- 상태: ⬜ 미시작 / 🟡 진행중 / ✅ 완료
```

#### Day 4-7: 액션 완료 및 측정 (3시간)
- [ ] 액션 1-3 완료
- [ ] 변경사항 커밋
- [ ] 재평가 실행
- [ ] 점수 향상 확인

**활동**:
```bash
# 변경사항 커밋
git commit -m "docs: Add CLAUDE.md for AI-Readiness"

# 재평가
python3 score.py . --json /tmp/score-after.json

# 비교
echo "Before: $(cat /tmp/score.json | jq .total)"
echo "After: $(cat /tmp/score-after.json | jq .total)"
```

**완료 지표**: ✅ 점수 향상 (+5점 이상) 확인

---

## 📋 체크리스트

### 개념 이해
- [ ] 7가지 평가항목 설명 가능
- [ ] 4가지 효율 지표 설명 가능
- [ ] 6가지 최적화 기법 이해
- [ ] 팀 플러그인화의 필요성 이해

### 도구 숙달
- [ ] score.py 실행 가능
- [ ] analyze_sessions.py 실행 가능
- [ ] 대시보드 생성 가능
- [ ] JSON 결과 해석 가능

### 실행 능력
- [ ] 현재 점수 파악
- [ ] 약점 분석 가능
- [ ] ROI 액션 선정 가능
- [ ] 액션 계획 수립 가능
- [ ] 진행 상황 추적 가능

### 비용 최적화
- [ ] 6가지 기법 이해
- [ ] 세션 분석 완료
- [ ] TOP 절감 항목 파악
- [ ] 절감액 계산 가능

---

## 🎯 주간 목표

### Week 1: 기초
- **목표**: 개념 이해 + 도구 설치
- **시간**: 5시간
- **산출물**: 학습 노트, 도구 설치 완료
- **검증**: 각 도구 1회씩 성공적으로 실행

### Week 2: 분석
- **목표**: 현황 파악 + 계획 수립
- **시간**: 5시간
- **산출물**: 현재 점수 리포트, ROI 액션 리스트
- **검증**: TOP 3 액션 확정

### Week 3-4: 실행
- **목표**: 개선 실행 + 성과 측정
- **시간**: 8-12시간 (액션 복잡도에 따라)
- **산출물**: 커밋된 변경사항, 개선된 점수
- **검증**: 최소 +5점 향상

---

## 💬 Q&A

### Q: 현재 AI-Readiness가 30점이면 75점까지 어떻게 걸려?
**A**: 
- 각 카테고리마다 +10-15점 향상 가능
- TOP 3 ROI 액션으로 +30-40점
- 나머지는 점진적 개선
- 실제 진행: 30점 → 2주 40점 → 4주 60점 → 8주 75점

### Q: Token Efficiency는 어디부터 시작?
**A**:
1. analyze_sessions.py로 현황 분석
2. TOP 절감 항목 파악
3. 가장 쉬운 것부터 (예: 모델 라우팅)
4. 효과 측정
5. 다음 항목 진행

### Q: 혼자 하기 어렵다면?
**A**:
- 팀 리더와 공유
- 주간 스탠드업 추가
- 서로 다른 액션 담당
- 대시보드 공유 (공개 압박)

---

## 📚 추가 학습

### 심화 주제
- [ ] Prompt Engineering 심화
- [ ] Claude API 고급 활용
- [ ] 조직 단위 Cost Management
- [ ] MLOps/DevOps 통합

### 추천 순서
1. 이 강의 완수 (4주)
2. Prompt Engineering 심화 (2주)
3. 조직 표준화 (지속)

---

## ✅ 최종 검증

강의 완수 후 다음을 할 수 있어야 합니다:

- ✅ 임의의 코드베이스를 AI-Readiness로 평가 가능
- ✅ Claude Code 세션 토큰 사용량 분석 가능
- ✅ TOP 3 개선 액션 선정 가능
- ✅ 비용 절감액 계산 가능
- ✅ 팀 플러그인 아이디어 제시 가능

---

**학습 시작일**: _____________  
**목표 완료일**: _____________  
**실제 완료일**: _____________
