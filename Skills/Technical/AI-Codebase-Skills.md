# 📚 Codebase AI Skills - 강의 노트

**강의**: AI 가 길 잃지 않는 코드베이스 & 토큰 비용 최적화  
**채널**: 실밸개발자 (YouTube)  
**출처**: [jha0313/skills_repo](https://github.com/jha0313/skills_repo)

---

## 📌 학습 목표

1. AI 에이전트가 효율적으로 작동하는 코드베이스의 조건 이해
2. 토큰 사용량 분석 및 비용 최적화 기법 습득
3. 자동화된 평가 및 모니터링 도구 구축

---

## 1️⃣ Part 1: AI-Readiness Cartography

### 개념
- **목적**: 임의의 코드베이스가 AI 에이전트에 얼마나 "친화적"인지 평가
- **방식**: 7가지 카테고리로 100점 만점으로 채점
- **산출물**: HTML 대시보드 + JSON 점수표 + 개선 액션 리스트

### 7가지 평가 카테고리

| 카테고리 | 배점 | 설명 | 예시 |
|---------|------|------|------|
| **A. Navigation** | 15 | 모듈 찾기 용이성 | CLAUDE.md, AGENTS.md 보유 |
| **B. Context Quality** | 20 | 문서 명확도, 교차 참조 | README, Architecture docs |
| **C. Tribal Knowledge** | 20 | 암묵적 지식 문서화 | Five-Question framework |
| **D. Dependency Mapping** | 15 | 의존성 명확화 | ARCHITECTURE.md, Mermaid 다이어그램 |
| **E. Verification Gates** | 15 | 자동 검증 | Build/test infra, CI/CD |
| **F. Freshness** | 10 | 최신 정보 유지 | Commit history, mtime 비교 |
| **G. Generative Testing** | 5 | 테스트 자동화 | evals/, benchmarks/ |

### 핵심 기법: E1 - Hallucinated Path 검증
- **정의**: AI가 생성한 파일 경로 중 실제로 존재하지 않는 경로
- **심각도**: 최고 우선순위 (1건이라도 있으면 즉시 수정)
- **해결**: 스크립트가 모든 경로를 실제 존재 여부로 검증

### 등급 시스템
```
90-100 | AI-Native   | 🟢 완벽
75-89  | AI-Ready    | 🟢 준비됨
60-74  | AI-Assisted | 🟡 보조 필요
40-59  | AI-Fragile  | 🟡 취약
<40    | AI-Hostile  | 🔴 불가능
```

### 개선 전략 (ROI 우선 순위)

각 개선안마다:
- **Effort**: S (<1h) / M (1-4h) / L (4h+)
- **Impact**: 정량적 단위 (예: "회귀 5건 catch" / "task당 3min × 5/일")
- **Priority Score**: `impact / effort_hours`

---

## 2️⃣ Part 2: Improve Token Efficiency

### 개념
- **목적**: Claude Code 세션 로그 분석 → 토큰 비용 최적화
- **방식**: 세션별 토큰 사용량, 캐시 효율, 중복 읽기 분석
- **산출물**: HTML 대시보드 + 절감안

### 4가지 효율 지표

| 지표 | 가중치 | 측정 방식 | 목표 |
|------|-------|---------|------|
| **Cache Utilization** | 40% | `cache_read / total_input` | ≥85% |
| **Output Density** | 20% | `output_tokens / input_tokens` | ~2% |
| **Read Redundancy** | 20% | 동일 파일 반복 호출 수 | 최소화 |
| **Tool Economy** | 20% | 출력 1k 토큰당 툴 호출 수 | 2-10 범위 |

### 토큰 종류 및 가격

```
Input Tokens:
├─ Cache Miss (캐시 없음) ─ 기본 가격
├─ Cache Write 5m (단시간) ─ 1.25배 가격
└─ Cache Write 1h (장시간) ─ 2배 가격

Output Tokens:
├─ 생성된 토큰 ─ 기본 가격
└─ Cache Read ─ 0.1배 가격 (매우 저렴)
```

### 비용 최적화 전략

#### 1️⃣ Opus → Sonnet 라우팅
```
효과: 전체의 30%를 Sonnet으로 이관
비용비: Opus는 Sonnet의 약 5배
절감: 30% × (1 - 1/5) = 24% 절감
```

#### 2️⃣ 장시간 세션 /compact
```
대상: 상위 14개 세션 (전체 비용의 63%)
효과: 캐시 재사용률 30% 향상
도구: /compact 명령어
```

#### 3️⃣ 이미지 세션 관리
```
문제: 이미지 포함 시 ~40k 토큰이 세션 전체 유지
해결: 이미지 제거 또는 이미지 최적화
절감: 50% 토큰 제거 가능
```

#### 4️⃣ Cache TTL 1h → 5m
```
효과: 캐시 쓰기 비용 절감
계산: (1h 캐시의 40%) × ($30 - $18.75) / $30
절감: ~4% 추가 절감
```

#### 5️⃣ 세션 Scope 축소
```
방법: 상위 14개 외 세션 분석, 불필요 컨텍스트 제거
절감: 캐시 재사용률 15% 향상
```

#### 6️⃣ 중복 Read 제거
```
원인: 같은 파일을 여러 번 읽기
해결: Grep/Glob으로 먼저 위치 좁히기
계산: 중복_읽기 × 3000토큰 × (캐시쓰기 + 10번 재읽기)
```

### 모델별 가격 (per 1M tokens)

| Model | Input | Output | Cache Write 5m | Cache Write 1h | Cache Read |
|-------|-------|--------|---|---|---|
| **Opus 4.x** | $15.0 | $75.0 | $18.75 | $30.0 | $1.50 |
| **Sonnet 4.x** | $3.0 | $15.0 | $3.75 | $6.0 | $0.30 |
| **Haiku 4.x** | $0.80 | $4.0 | $1.0 | $1.6 | $0.08 |

---

## 💡 실무 적용 팁

### AI-Readiness 개선
1. **우선순위 TOP 3 액션** 선택 (ROI 순)
2. **E1 hallucinated paths** 즉시 수정
3. **네비게이션 강화** (CLAUDE.md 작성)
4. **컨텍스트 품질** 개선 (Five-Question framework)
5. **자동화 검증** 추가 (CI/CD 강화)

### 토큰 비용 절감
1. **분석부터**: `analyze_sessions.py` 실행
2. **큰 것부터**: 상위 14개 세션 최적화 (Pareto 원칙)
3. **측정하기**: 개선 후 재분석으로 효과 검증
4. **지속적**: 월 1회 리뷰 권장

---

## 🔧 도구 사용법

### AI-Readiness Cartography

**Step 1: 채점 실행**
```bash
python3 ~/.claude/skills/ai-readiness-cartography/scripts/score.py \
  /path/to/repo \
  --json /tmp/ai-readiness-score.json
```

**Step 2: 대시보드 생성**
- JSON 데이터를 `assets/template.html`에 반영
- 7개 카테고리 바 차트 생성
- ROI 액션 리스트 추가

**Step 3: 확인**
```bash
open /path/to/ai-readiness-map.html
```

### Improve Token Efficiency

**Step 1: 세션 분석**
```bash
python3 ~/.claude/skills/improve-token-efficiency/scripts/analyze_sessions.py \
  --repo $(pwd) \
  --out /tmp/session_analysis.json
```

**Step 2: 대시보드 생성**
```bash
python3 ~/.claude/skills/improve-token-efficiency/scripts/build_dashboard.py \
  --input /tmp/session_analysis.json \
  --out /tmp/efficiency_report.html
```

**Step 3: 확인**
```bash
open /tmp/efficiency_report.html
```

---

## 📊 실제 적용 사례

### 사례 1: 공개 저장소 평가
```
입력: github.com/torvalds/linux

출력:
├─ AI-Readiness Score: 32/100 (AI-Hostile)
├─ 약점: 네비게이션(-20), 컨텍스트(-15)
└─ 액션: CLAUDE.md 작성 + ARCHITECTURE 문서화
```

### 사례 2: 토큰 비용 분석
```
입력: 106개 Claude Code 세션

출력:
├─ 총 비용: $1,248
├─ 평균 등급: B+
├─ 상위 14개 세션: 전체의 63%
└─ 절감안:
   ├─ Opus→Sonnet 라우팅: ~$300 절감 (24%)
   ├─ 장시간 세션 관리: ~$180 절감 (14%)
   └─ 기타: ~$120 절감 (10%)
   총합: ~40% 절감 기대
```

---

## 🎯 다음 학습 단계

1. **이해**: 이 노트의 각 섹션 정독
2. **실습**: 자신의 프로젝트에 도구 적용
3. **분석**: 결과 해석 및 개선안 우선순위 정하기
4. **적용**: TOP 3 액션 실행
5. **측정**: 2주 후 재측정으로 효과 검증

---

## 📚 추가 자료

- **원본 저장소**: https://github.com/jha0313/skills_repo
- **채점 루브릭**: `references/scoring-rubric.md`
- **스크립트 소스**: `scripts/score.py`, `scripts/analyze_sessions.py`

---

**작성일**: 2026-01-05  
**마지막 업데이트**: 2026-01-05
