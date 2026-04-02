# FE 자동화 파이프라인 고도화

> PRD/Figma 변경 → FE Tech Spec → 코드 생성 → 자동 테스트 → 코드 리뷰
> 각 단계에 실제 Claude Code Agent/Skill 매핑

## 1. FE 파이프라인 — Agent/Skill 매핑

```mermaid
graph TB
    subgraph INPUT["📌 Input Sources"]
        PRD["📄 PRD / 기획서<br/><small>Confluence · MD 파일</small>"]
        FIGMA["🎨 Figma 시안<br/><small>디자인 URL · 컴포넌트</small>"]
        API_DOC["📡 API 명세서<br/><small>Apidog · Swagger · MD</small>"]
    end

    subgraph PHASE1["Phase 1: 분석 & Spec & TC 생성"]
        direction TB

        subgraph P1A["Step 1-A: 분석 (AI 자동)"]
            DEV_PRD["/dev-prd-analyzer<br/><small>🔧 Skill</small><br/>──────────<br/>기획서 → 개발 PRD<br/>작업 분할 · 영향 범위"]
            API_GAP["/api-gap-analysis<br/><small>🔧 Skill</small><br/>──────────<br/>PRD ↔ API 커버리지<br/>FE 체크리스트 · 요청서"]
            FE_SPRINT["team-fe-sprint<br/><small>🔧 Skill</small><br/>──────────<br/>As-Is → To-Be 분석<br/>API 사용현황 · 스프린트 계획"]
        end

        subgraph GATE1["🔍 Gate 1: 분석 검증"]
            AI_V1["🤖 AI Validator 1<br/>──────────<br/>· PRD ↔ 분석 정합성 체크<br/>· API 커버리지 자동 비교<br/>· 누락 · 모순 · 모호함 탐지<br/>· 검증 리포트 생성"]
            HUMAN1{"👤 Human Review 1<br/>──────────<br/>AI 리포트 참고하여 판단<br/>· 개발 PRD 정확성<br/>· API 누락 항목 최종 확인<br/>· 스프린트 범위 적절성"}
            AI_V1 -->|"검증 리포트"| HUMAN1
        end

        subgraph P1B["Step 1-B: Spec 생성 (AI 자동)"]
            FE_SPEC["team-fe-spec<br/><small>🤖 Agent</small><br/>──────────<br/>컴포넌트 설계 · 상태관리<br/>라우팅 · UI 스펙"]
        end

        subgraph GATE2["🔍 Gate 2: Spec 검증"]
            AI_V2["🤖 AI Validator 2<br/>──────────<br/>· Spec ↔ PRD 요구사항 매칭<br/>· 컴포넌트 구조 일관성 체크<br/>· API 연동 누락 탐지<br/>· 기존 코드 패턴 비교"]
            HUMAN2{"👤 Human Review 2<br/>──────────<br/>AI 리포트 참고하여 판단<br/>· 컴포넌트 구조 적절성<br/>· 상태관리 전략<br/>· API 연동 설계"}
            AI_V2 -->|"검증 리포트"| HUMAN2
        end

        subgraph P1C["Step 1-C: TC 생성 (AI 자동)"]
            TC_GEN["qa-tester<br/><small>🤖 Agent — TC 생성 모드</small><br/>──────────<br/>PRD + Spec 기반 TC 생성<br/>테스트 시나리오 · 검증 기준"]
        end

        subgraph GATE3["🔍 Gate 3: TC 검증"]
            AI_V3["🤖 AI Validator 3<br/>──────────<br/>· TC ↔ PRD 커버리지 매트릭스<br/>· Spec 기능별 TC 매핑 확인<br/>· 엣지 케이스 자동 제안<br/>· 중복 TC 탐지"]
            HUMAN3{"👤 Human Review 3<br/>──────────<br/>AI 리포트 참고하여 판단<br/>· 시나리오 커버리지<br/>· 엣지 케이스 누락<br/>· 검증 기준 정확성"}
            AI_V3 -->|"검증 리포트"| HUMAN3
        end
    end

    subgraph PHASE2["Phase 2: 코드 생성"]
        direction TB
        API_PARSER["/api-spec-parser<br/><small>🔧 Skill</small><br/>──────────<br/>TS 타입 생성<br/>API 함수 · React Query 훅"]
        FIGMA_IMPL["figma-implement-design<br/><small>🔧 Skill</small><br/>──────────<br/>Figma → 마크업/스타일<br/>1:1 Visual Fidelity"]
        FE_DEV["frontend-developer<br/><small>🤖 Agent</small><br/>──────────<br/>비즈니스 로직 구현<br/>상태관리 · 라우팅 연동<br/><b>TC를 참고하며 개발</b>"]
    end

    subgraph PHASE3["Phase 3: 리뷰 검토 AI"]
        direction TB
        CODE_REV["/code-review<br/><small>🔧 Skill</small><br/>──────────<br/>컨벤션 체크<br/>Red/Yellow/Green 분류"]
        SPEC_REV["스펙 정합성 검토<br/><small>🤖 AI Reviewer</small><br/>──────────<br/>FE Spec ↔ 구현 코드 비교<br/>누락 기능 · 스펙 불일치 탐지"]
        DESIGN_REV["디자인 정합성 검토<br/><small>🤖 AI Reviewer</small><br/>──────────<br/>Figma ↔ 구현 비교<br/>Visual Regression 분석"]
    end

    subgraph PHASE4["Phase 4: 테스트 실행"]
        direction TB
        TEST_RUN["qa-tester<br/><small>🤖 Agent — 실행 모드</small><br/>──────────<br/>Phase 1 TC 기반 테스트 실행<br/>Unit · Integration · E2E"]
        TEST_REPORT["테스트 리포트<br/><small>📊 Report</small><br/>──────────<br/>커버리지 · 실패 분석<br/>버그 리포트 생성"]
    end

    subgraph CONVENTION["📏 컨벤션 레이어 (상시 적용)"]
        FRONT_CONV["/frontend-code-convention<br/><small>네이밍 · API 패턴 · BEM</small>"]
        COMMENT_CONV["/comment-convention<br/><small>주석 규칙 · JSX 번역</small>"]
        FOLDER_CONV["/folder-structure-convention<br/><small>폴더 · 컴포넌트 구조</small>"]
    end

    %% Input → Phase 1 Step A
    PRD -->|"기획서 전달"| DEV_PRD
    PRD -->|"PRD + API 명세"| API_GAP
    PRD -->|"PRD 기반"| FE_SPRINT
    API_DOC -->|"API 명세"| API_GAP
    API_DOC -->|"API 명세"| FE_SPRINT

    %% Step A → AI Validator 1 → Human Review 1 → Step B
    DEV_PRD -->|"개발 PRD"| AI_V1
    API_GAP -->|"FE 체크리스트"| AI_V1
    FE_SPRINT -->|"스프린트 계획"| AI_V1
    HUMAN1 -->|"✅ 승인"| FE_SPEC
    HUMAN1 -.->|"🔄 수정 요청"| DEV_PRD

    %% Step B → AI Validator 2 → Human Review 2 → Step C
    FE_SPEC --> AI_V2
    HUMAN2 -->|"✅ 승인"| TC_GEN
    HUMAN2 -.->|"🔄 수정 요청"| FE_SPEC

    %% Step C → AI Validator 3 → Human Review 3 → Phase 2
    TC_GEN --> AI_V3
    HUMAN3 -.->|"🔄 수정 요청"| TC_GEN

    %% Phase 1 → Phase 2 (Human Gate 3 승인 후)
    HUMAN3 -->|"✅ 전체 승인"| API_PARSER
    HUMAN3 -->|"✅ 전체 승인"| FIGMA_IMPL
    HUMAN3 -->|"✅ 전체 승인"| FE_DEV
    FE_SPEC -->|"컴포넌트 스펙"| FE_DEV
    FE_SPEC -->|"API 연동 스펙"| API_PARSER
    TC_GEN -->|"TC 참고하며 개발"| FE_DEV
    API_DOC -->|"API 명세"| API_PARSER
    FIGMA -->|"Figma URL"| FIGMA_IMPL
    FE_SPEC -->|"디자인 스펙"| FIGMA_IMPL

    API_PARSER -->|"타입 · 훅"| FE_DEV
    FIGMA_IMPL -->|"마크업 · 스타일"| FE_DEV

    %% Phase 2 → Phase 3
    FE_DEV -->|"구현 코드"| CODE_REV
    FE_DEV -->|"구현 코드"| SPEC_REV
    FE_DEV -->|"구현 코드"| DESIGN_REV
    FE_SPEC -->|"원본 스펙"| SPEC_REV
    FIGMA -->|"원본 디자인"| DESIGN_REV

    %% Phase 3 → Phase 4
    CODE_REV -->|"리뷰 통과"| TEST_RUN
    SPEC_REV -->|"정합성 확인"| TEST_RUN
    DESIGN_REV -->|"디자인 일치"| TEST_RUN
    TC_GEN -->|"TC 전달"| TEST_RUN
    TEST_RUN --> TEST_REPORT

    %% Convention layer
    CONVENTION -.->|"코드 작성 시 자동 적용"| FE_DEV
    CONVENTION -.->|"리뷰 기준"| CODE_REV

    %% Feedback loops
    CODE_REV -.->|"❌ 컨벤션 위반"| FE_DEV
    SPEC_REV -.->|"❌ 스펙 불일치"| FE_DEV
    DESIGN_REV -.->|"❌ 디자인 불일치"| FIGMA_IMPL
    TEST_RUN -.->|"❌ 테스트 실패"| FE_DEV

    %% Styling
    classDef input fill:#4A90D9,stroke:#2C5F8A,color:#fff,stroke-width:2px
    classDef phase1 fill:#7B68EE,stroke:#5A4BC7,color:#fff,stroke-width:2px
    classDef phase2 fill:#50C878,stroke:#3A9459,color:#fff,stroke-width:2px
    classDef phase3 fill:#E67E22,stroke:#B8651C,color:#fff,stroke-width:2px
    classDef phase4 fill:#FF6B6B,stroke:#CC4444,color:#fff,stroke-width:2px
    classDef conv fill:#F5A623,stroke:#C47D1A,color:#fff,stroke-width:2px
    classDef aicheck fill:#1ABC9C,stroke:#16A085,color:#fff,stroke-width:2px
    classDef humangate fill:#fff,stroke:#E74C3C,color:#E74C3C,stroke-width:3px,stroke-dasharray: 5 5

    class PRD,FIGMA,API_DOC input
    class DEV_PRD,API_GAP,FE_SPRINT,FE_SPEC,TC_GEN phase1
    class AI_V1,AI_V2,AI_V3 aicheck
    class HUMAN1,HUMAN2,HUMAN3 humangate
    class API_PARSER,FIGMA_IMPL,FE_DEV phase2
    class CODE_REV,SPEC_REV,DESIGN_REV phase3
    class TEST_RUN,TEST_REPORT phase4
    class FRONT_CONV,COMMENT_CONV,FOLDER_CONV conv
```

## 2. 현재 vs 목표 — 자동화 수준 비교

```mermaid
graph LR
    subgraph NOW["🔵 현재: 수동 오케스트레이션"]
        direction TB
        N1["① 사람이 PRD 읽고<br/>수동으로 /dev-prd-analyzer 실행"]
        N2["② 결과 보고<br/>수동으로 /api-gap-analysis 실행"]
        N3["③ 결과 모아서<br/>수동으로 team-fe-spec 호출"]
        N4["④ 스펙 보고<br/>수동으로 코드 작성 지시"]
        N5["⑤ 코드 완성 후<br/>수동으로 /code-review 실행"]
        N1 --> N2 --> N3 --> N4 --> N5
    end

    subgraph GOAL["🟢 목표: 자동 파이프라인"]
        direction TB
        G1["① PRD/Figma 변경 감지<br/><small>Trigger: webhook · watch</small>"]
        G2["② 분석 Agent 자동 실행<br/><small>dev-prd → api-gap → fe-sprint</small>"]
        G3["③ FE Spec 자동 생성<br/><small>team-fe-spec Agent</small>"]
        G4["④ 코드 자동 생성<br/><small>api-parser + figma + fe-dev</small>"]
        G5["⑤ 테스트 · 리뷰 자동<br/><small>qa-tester + code-review</small>"]
        G1 --> G2 --> G3 --> G4 --> G5
    end

    NOW -.->|"고도화"| GOAL

    classDef now fill:#6C8EBF,stroke:#4A6A9B,color:#fff
    classDef goal fill:#82B366,stroke:#5D8A48,color:#fff

    class N1,N2,N3,N4,N5 now
    class G1,G2,G3,G4,G5 goal
```

## 3. FE 오케스트레이터 — 자동화 시퀀스

```mermaid
sequenceDiagram
    autonumber

    actor User as 👤 FE 개발자
    participant Orch as 🎯 FE Orchestrator<br/>(신규 Command)
    participant Analyze as 📋 분석 Phase
    participant Validator as 🤖 AI Validator
    participant Dev as ⚙️ 개발 Phase
    participant Review as 🔍 리뷰 AI Phase
    participant Test as 🧪 테스트 Phase

    User->>Orch: /fe-pipeline PRD.md + API명세 + Figma URL

    rect rgb(123, 104, 238, 0.1)
        Note over Orch,Analyze: Phase 1-A — 분석 (병렬 실행)
        Orch->>+Analyze: dev-prd-analyzer 실행
        Orch->>+Analyze: api-gap-analysis 실행
        Orch->>+Analyze: team-fe-sprint 실행
        Analyze-->>-Orch: 개발 PRD
        Analyze-->>-Orch: FE 체크리스트 + 플랫폼 요청서
        Analyze-->>-Orch: As-Is→To-Be + 스프린트 계획
    end

    rect rgb(26, 188, 156, 0.1)
        Note over Orch,Validator: 🤖 AI 검증 1 — 분석 정합성 체크
        Orch->>+Validator: 분석 결과 + 원본 PRD 전달
        Validator->>Validator: PRD ↔ 분석 교차 검증
        Validator->>Validator: API 커버리지 자동 비교
        Validator->>Validator: 누락 · 모순 · 모호함 탐지
        Validator-->>-Orch: 📊 검증 리포트 (이슈 0건 / N건)
    end

    rect rgb(255, 255, 200, 0.3)
        Note over User,Validator: 👤 Human Gate 1 — AI 리포트 기반 분석 검토
        Orch-->>User: 📋 분석 결과 + 🤖 AI 검증 리포트
        Note right of User: AI가 발견한 이슈 확인<br/>+ 도메인 지식 기반 판단
        alt 수정 필요
            User->>Orch: 🔄 수정 피드백 (AI 이슈 + 추가 의견)
            Orch->>Analyze: 분석 재실행 (피드백 반영)
            Analyze-->>Orch: 수정된 분석 결과
            Orch->>Validator: 재검증
            Validator-->>Orch: 📊 재검증 리포트
            Orch-->>User: 📋 수정 결과 + 재검증 리포트
        end
        User->>Orch: ✅ 분석 승인
    end

    rect rgb(123, 104, 238, 0.1)
        Note over Orch,Analyze: Phase 1-B — FE Spec 생성
        Orch->>+Analyze: team-fe-spec (승인된 분석 결과 종합)
        Analyze-->>-Orch: 컴포넌트 설계 · 상태관리 · API 연동 스펙
    end

    rect rgb(26, 188, 156, 0.1)
        Note over Orch,Validator: 🤖 AI 검증 2 — Spec 정합성 체크
        Orch->>+Validator: FE Spec + 승인된 분석 결과 전달
        Validator->>Validator: Spec ↔ PRD 요구사항 매칭
        Validator->>Validator: 컴포넌트 구조 일관성 체크
        Validator->>Validator: API 연동 누락 탐지
        Validator->>Validator: 기존 코드 패턴 비교
        Validator-->>-Orch: 📊 검증 리포트 (매칭률 · 이슈)
    end

    rect rgb(255, 255, 200, 0.3)
        Note over User,Validator: 👤 Human Gate 2 — AI 리포트 기반 Spec 검토
        Orch-->>User: 📐 FE Spec + 🤖 AI 검증 리포트
        Note right of User: AI 매칭률 확인<br/>+ 아키텍처 판단
        alt 수정 필요
            User->>Orch: 🔄 스펙 수정 피드백
            Orch->>Analyze: team-fe-spec 재실행
            Analyze-->>Orch: 수정된 스펙
            Orch->>Validator: 재검증
            Validator-->>Orch: 📊 재검증 리포트
            Orch-->>User: 📐 수정 결과 + 재검증 리포트
        end
        User->>Orch: ✅ Spec 승인
    end

    rect rgb(123, 104, 238, 0.1)
        Note over Orch,Analyze: Phase 1-C — TC 생성
        Orch->>+Analyze: qa-tester — TC 생성 모드
        Note right of Analyze: 승인된 PRD + FE Spec 기반<br/>테스트 시나리오 · 검증 기준
        Analyze-->>-Orch: TC 문서 (테스트 케이스)
    end

    rect rgb(26, 188, 156, 0.1)
        Note over Orch,Validator: 🤖 AI 검증 3 — TC 커버리지 체크
        Orch->>+Validator: TC + PRD + FE Spec 전달
        Validator->>Validator: TC ↔ PRD 커버리지 매트릭스
        Validator->>Validator: Spec 기능별 TC 매핑 확인
        Validator->>Validator: 엣지 케이스 자동 제안
        Validator->>Validator: 중복 TC 탐지
        Validator-->>-Orch: 📊 검증 리포트 (커버리지율 · 제안)
    end

    rect rgb(255, 255, 200, 0.3)
        Note over User,Validator: 👤 Human Gate 3 — AI 리포트 기반 TC 검토
        Orch-->>User: 🧪 TC + 🤖 AI 검증 리포트 + 엣지 케이스 제안
        Note right of User: AI 커버리지율 확인<br/>+ 엣지 케이스 채택/기각
        alt 수정 필요
            User->>Orch: 🔄 TC 수정/추가 (AI 제안 포함)
            Orch->>Analyze: TC 재생성
            Analyze-->>Orch: 수정된 TC
            Orch->>Validator: 재검증
            Validator-->>Orch: 📊 재검증 리포트
            Orch-->>User: 🧪 수정 결과 + 재검증 리포트
        end
        User->>Orch: ✅ TC 승인 → Phase 2 진행
    end

    rect rgb(80, 200, 120, 0.1)
        Note over Orch,Dev: Phase 2 — 코드 생성 (TC 참고하며 개발)
        Orch->>+Dev: api-spec-parser (타입 · 훅 생성)
        Orch->>+Dev: figma-implement-design (마크업)
        Dev-->>-Orch: TS 타입 + API 함수 + React Query 훅
        Dev-->>-Orch: 컴포넌트 마크업 · 스타일
        Orch->>+Dev: frontend-developer (비즈니스 로직 통합)
        Note right of Dev: TC를 참고하여<br/>검증 가능한 코드 작성
        Dev-->>-Orch: 완성된 코드
    end

    rect rgb(230, 126, 34, 0.1)
        Note over Orch,Review: Phase 3 — 리뷰 검토 AI (병렬 실행)
        Orch->>+Review: code-review (컨벤션 체크)
        Orch->>+Review: 스펙 정합성 검토 (FE Spec ↔ 코드)
        Orch->>+Review: 디자인 정합성 검토 (Figma ↔ 코드)
        Review-->>-Orch: 컨벤션 리포트 (Red/Yellow/Green)
        Review-->>-Orch: 스펙 일치 여부 · 누락 기능
        Review-->>-Orch: 디자인 일치 여부 · Visual diff
    end

    alt 리뷰 불합격
        Orch->>Dev: 🔄 자동 수정 (컨벤션/스펙/디자인)
        Dev->>Review: 재검토
    end

    rect rgb(255, 107, 107, 0.1)
        Note over Orch,Test: Phase 4 — 테스트 실행
        Orch->>+Test: qa-tester — 실행 모드 (Phase 1 TC 기반)
        Test->>Test: Unit Test 실행
        Test->>Test: Integration Test 실행
        Test->>Test: E2E Test 실행
        Test-->>-Orch: 테스트 리포트 (커버리지 · 실패 분석)
    end

    alt 테스트 실패
        Orch->>Dev: 🔄 실패 TC 기반 코드 수정
        Dev->>Test: 재실행
    end

    Orch-->>User: 📊 최종 리포트 + PR 초안

    Note over User,Test: 컨벤션 Skills는 Phase 2~3 전체에 상시 적용<br/>frontend-code-convention · comment-convention · folder-structure-convention
```
