# 🎓 Codebase AI Skills Repository

유튜브 채널 "실밸개발자"의 AI 강의 시리즈에서 배우는 필수 스킬들을 정리한 저장소입니다.

**출처**: [jha0313/skills_repo](https://github.com/jha0313/skills_repo)

---

## 📚 포함된 스킬

### 1. AI-Readiness Cartography (AI 길 잃지 않는 코드베이스)

임의의 레포지토리를 **AI-Ready 코드베이스 v2 루브릭**으로 감사하는 스킬입니다.

**평가 항목 (7 카테고리, 100점 만점):**
- **A**: Navigation (네비게이션 - 15점)
- **B**: Context Quality (컨텍스트 품질 - 20점)
- **C**: Tribal Knowledge (암묵적 지식 - 20점)
- **D**: Dependency Mapping (의존성 맵핑 - 15점)
- **E**: Verification Gates (검증 게이트 - 15점)
- **F**: Freshness (신선도 - 10점)
- **G**: Generative Testing (생성형 테스팅 - 5점)

**산출물:**
- JSON 점수표 (raw 데이터)
- 단일 HTML 대시보드 (시각화)
- ROI 순 액션 리스트 (우선순위 개선안)

**등급:**
- 90-100: AI-Native (초록)
- 75-89: AI-Ready (초록)
- 60-74: AI-Assisted (주황)
- 40-59: AI-Fragile (주황)
- <40: AI-Hostile (빨강)

**사용 시나리오:**
- "이 레포가 얼마나 agent-friendly 한가?"
- "AI-readiness 지도를 만들어줘"
- "Claude Code 가 이 레포를 잘 다룰 수 있을까?"
- Codebase audit / 레포 평가

### 2. Improve Token Efficiency (토큰 비용 최적화)

Claude Code 세션 로그를 분석하여 **토큰/컨텍스트 효율 리포트**를 생성합니다.

**계산 지표:**
| 지표 | 설명 | 가중치 |
|---|---|---|
| **Cache Utilization** | 캐시 재사용률 | 40% |
| **Output Density** | 입력 대비 출력 비율 | 20% |
| **Read Redundancy** | 중복 파일 읽기 감지 | 20% |
| **Tool Economy** | 1k 토큰당 툴 호출 수 | 20% |

**점수 등급:**
- A+ ≥90, A ≥85, A- ≥80, B+ ≥75, B ≥70, B- ≥65
- C+ ≥60, C ≥55, C- ≥50, D ≥40, F <40

**비용 절감 휴리스틱:**
1. **Opus → Sonnet 라우팅**: 30% 비용 전환 시 ~20% 절감
2. **장시간 세션 /compact**: 상위 세션 30% 절감
3. **이미지 세션 관리**: ~50% 오버헤드 제거
4. **Cache TTL 1h → 5m**: 38% 캐시 쓰기 비용 절감
5. **세션 scope 축소**: 15% 추가 감소
6. **중복 Read 제거**: 명시적 계산

**사용 시나리오:**
- "토큰 효율을 분석해줘"
- "Claude Code 비용을 줄이려면?"
- "세션별 토큰 사용 현황"

---

## 📖 주요 파일 구조

### 각 스킬의 구성:
```
├── SKILL.md                    # 상세 스킬 문서 (이 파일)
├── CREATION_PROMPT.md          # 스킬 생성을 위한 프롬프트
├── assets/                     # 템플릿, 이미지 자료
├── references/                 # 채점 루브릭 등 참고 자료
└── scripts/                    # Python 자동화 스크립트
```

---

## 🔧 실행 방법

### AI-Readiness Cartography
```bash
# 1. 채점 실행
python3 ~/.claude/skills/ai-readiness-cartography/scripts/score.py <repo-path> \
  --json <output-path>/ai-readiness-score.json

# 2. 대시보드 생성
# (JSON 점수표를 템플릿에 반영)

# 3. 브라우저에서 열기
open <output-path>/ai-readiness-map.html
```

### Improve Token Efficiency
```bash
# 1. 세션 분석
python3 ~/.claude/skills/improve-token-efficiency/scripts/analyze_sessions.py \
  --repo "$(pwd)" \
  --out /tmp/session_analysis.json

# 2. 대시보드 생성
python3 ~/.claude/skills/improve-token-efficiency/scripts/build_dashboard.py \
  --input /tmp/session_analysis.json \
  --out /tmp/efficiency_report.html

# 3. 브라우저에서 열기
open /tmp/efficiency_report.html
```

---

## 📊 모델별 가격 기준 (per 1M tokens)

| Model | Input | Output | Cache Write 5m | Cache Write 1h | Cache Read |
|-------|-------|--------|---|---|---|
| Claude Opus 4.x | $15.0 | $75.0 | $18.75 | $30.0 | $1.50 |
| Claude Sonnet 4.x | $3.0 | $15.0 | $3.75 | $6.0 | $0.30 |
| Claude Haiku 4.x | $0.80 | $4.0 | $1.0 | $1.6 | $0.08 |

---

## 💡 주요 인사이트

### AI-Ready 코드베이스의 특징
- ✅ 명확한 네비게이션 (CLAUDE.md, AGENTS.md)
- ✅ 높은 컨텍스트 품질 (Five-Question framework)
- ✅ 체계적인 의존성 문서화
- ✅ 자동화된 검증 (E1: hallucinated path 검증)
- ✅ 최신 정보 유지 (context drift 최소화)
- ✅ 검증 게이트 (테스트, 린터 등)
- ✅ 생성형 테스팅 (evals, benchmarks)

### 토큰 효율 최적화 전략
1. **캐시 활용 극대화**: 캐시 적중률 85% 이상 목표
2. **출력 밀도 조정**: 입력 대비 2% 수준의 출력 유지
3. **중복 읽기 제거**: Grep/Glob으로 사전 위치 좁히기
4. **도구 경제성**: 출력 1k당 2-10 호출 범위 유지

---

## 🔗 참고 링크

- **원본 저장소**: https://github.com/jha0313/skills_repo
- **유튜브 채널**: 실밸개발자
- **강의 제목**: "AI 가 길 잃지 않는 코드베이스 & 토큰 비용 최적화"

---

## 📝 학습 메모

이 두 스킬은 다음을 배우는 데 핵심:
1. AI 에이전트가 효율적으로 작동하기 위한 코드베이스 설계
2. Claude API 토큰 사용량 분석 및 최적화
3. 자동화된 평가 및 대시보드 생성
4. Python 기반 데이터 분석 및 시각화

---

**작성일**: 2026-01-05  
**강의 소스**: 실밸개발자 YouTube Channel  
**원본**: [jha0313/skills_repo](https://github.com/jha0313/skills_repo)
