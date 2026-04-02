# 팀별 자동화 개발 워크플로우

> PRD/Figma 업데이트 → FE Tech Spec → FE 개발 → TC 자동 테스트 전체 파이프라인

## 전체 파이프라인 흐름

```mermaid
graph TB
    subgraph SOURCE["📌 Source of Truth"]
        PRD["📄 PRD<br/><i>기획서 · 정책 문서</i>"]
        FIGMA["🎨 Figma<br/><i>디자인 시안 · 컴포넌트</i>"]
    end

    subgraph DETECT["🔍 Change Detection Layer"]
        PRD_WATCH["PRD Watcher<br/><i>Confluence · Notion 변경 감지</i>"]
        FIGMA_WATCH["Figma Watcher<br/><i>Figma webhook · diff 감지</i>"]
        DIFF["Change Diff Engine<br/><i>변경 범위 · 영향도 분석</i>"]
    end

    subgraph SPEC["📋 Auto Spec Generation"]
        ANALYZER["PRD Analyzer<br/><i>요구사항 파싱 · 도메인 추출</i>"]
        DESIGN_PARSER["Design Parser<br/><i>Figma → 컴포넌트 트리 추출</i>"]
        API_GAP["API Gap Analysis<br/><i>PRD ↔ API 커버리지 체크</i>"]
        FE_SPEC["FE Tech Spec<br/><i>컴포넌트 설계 · 상태 관리<br/>라우팅 · API 연동 스펙</i>"]
    end

    subgraph DEV["⚙️ Auto Development"]
        CODE_GEN["Code Generator<br/><i>컴포넌트 · 훅 · 타입 생성</i>"]
        FIGMA_IMPL["Figma → Code<br/><i>디자인 → 마크업/스타일</i>"]
        API_HOOK["API Integration<br/><i>타입 · React Query 훅 생성</i>"]
        MERGE["Code Merger<br/><i>생성 코드 통합 · 충돌 해결</i>"]
    end

    subgraph TEST["🧪 Auto Testing"]
        TC_GEN["TC Generator<br/><i>PRD 기반 테스트 케이스 생성</i>"]
        UNIT["Unit Test<br/><i>컴포넌트 · 훅 단위 테스트</i>"]
        INTEG["Integration Test<br/><i>API 연동 · 플로우 테스트</i>"]
        VISUAL["Visual Regression<br/><i>Figma 시안 ↔ 구현 비교</i>"]
        REPORT["Test Report<br/><i>커버리지 · 실패 분석 · 리포트</i>"]
    end

    subgraph REVIEW["✅ Review & Deploy"]
        CR["Code Review<br/><i>컨벤션 · 보안 · 성능 체크</i>"]
        PR["PR 생성<br/><i>변경사항 요약 · 리뷰어 지정</i>"]
        DEPLOY["Deploy Preview<br/><i>스테이징 배포 · QA 확인</i>"]
    end

    %% Source → Detection
    PRD -->|"변경 발생"| PRD_WATCH
    FIGMA -->|"변경 발생"| FIGMA_WATCH
    PRD_WATCH --> DIFF
    FIGMA_WATCH --> DIFF

    %% Detection → Spec
    DIFF -->|"PRD 변경분"| ANALYZER
    DIFF -->|"디자인 변경분"| DESIGN_PARSER
    ANALYZER --> API_GAP
    ANALYZER --> FE_SPEC
    DESIGN_PARSER --> FE_SPEC
    API_GAP -->|"누락 API 요청"| FE_SPEC

    %% Spec → Dev
    FE_SPEC -->|"컴포넌트 스펙"| CODE_GEN
    FE_SPEC -->|"디자인 스펙"| FIGMA_IMPL
    FE_SPEC -->|"API 스펙"| API_HOOK
    CODE_GEN --> MERGE
    FIGMA_IMPL --> MERGE
    API_HOOK --> MERGE

    %% Dev → Test
    MERGE -->|"생성된 코드"| TC_GEN
    TC_GEN --> UNIT
    TC_GEN --> INTEG
    TC_GEN --> VISUAL
    UNIT --> REPORT
    INTEG --> REPORT
    VISUAL --> REPORT

    %% Test → Review
    REPORT -->|"All Pass"| CR
    CR --> PR
    PR --> DEPLOY

    %% Feedback loops
    REPORT -.->|"Fail → 재생성"| CODE_GEN
    VISUAL -.->|"디자인 불일치"| FIGMA_IMPL
    CR -.->|"컨벤션 위반"| CODE_GEN

    %% Styling
    classDef source fill:#4A90D9,stroke:#2C5F8A,color:#fff,stroke-width:2px
    classDef detect fill:#F5A623,stroke:#C47D1A,color:#fff,stroke-width:2px
    classDef spec fill:#7B68EE,stroke:#5A4BC7,color:#fff,stroke-width:2px
    classDef dev fill:#50C878,stroke:#3A9459,color:#fff,stroke-width:2px
    classDef test fill:#FF6B6B,stroke:#CC4444,color:#fff,stroke-width:2px
    classDef review fill:#20B2AA,stroke:#178A84,color:#fff,stroke-width:2px

    class PRD,FIGMA source
    class PRD_WATCH,FIGMA_WATCH,DIFF detect
    class ANALYZER,DESIGN_PARSER,API_GAP,FE_SPEC spec
    class CODE_GEN,FIGMA_IMPL,API_HOOK,MERGE dev
    class TC_GEN,UNIT,INTEG,VISUAL,REPORT test
    class CR,PR,DEPLOY review
```

## 팀별 역할 매핑

```mermaid
graph LR
    subgraph TEAMS["👥 팀별 Agent 매핑"]
        direction TB

        PM["🧑‍💼 PM Team<br/>─────────<br/>• PRD Analyzer<br/>• API Gap Analysis<br/>• Change Diff Engine"]

        FE["👨‍💻 FE Team<br/>─────────<br/>• FE Tech Spec Writer<br/>• Code Generator<br/>• Figma → Code<br/>• API Hook Generator"]

        BE["👨‍💻 BE Team<br/>─────────<br/>• API Spec Provider<br/>• Endpoint 설계<br/>• 데이터 모델 정의"]

        QA["🧪 QA Team<br/>─────────<br/>• TC Generator<br/>• Unit/Integration Test<br/>• Visual Regression<br/>• Test Report"]

        DESIGN["🎨 Design Team<br/>─────────<br/>• Figma 시안 관리<br/>• Design Token 정의<br/>• 컴포넌트 라이브러리"]
    end

    PM -->|"Tech Spec"| FE
    PM -->|"API 요청"| BE
    BE -->|"API 명세"| FE
    DESIGN -->|"디자인 시안"| FE
    FE -->|"구현 코드"| QA
    QA -.->|"버그 리포트"| FE
    QA -.->|"디자인 불일치"| DESIGN

    classDef pm fill:#7B68EE,stroke:#5A4BC7,color:#fff,stroke-width:2px
    classDef fe fill:#50C878,stroke:#3A9459,color:#fff,stroke-width:2px
    classDef be fill:#4A90D9,stroke:#2C5F8A,color:#fff,stroke-width:2px
    classDef qa fill:#FF6B6B,stroke:#CC4444,color:#fff,stroke-width:2px
    classDef design fill:#F5A623,stroke:#C47D1A,color:#fff,stroke-width:2px

    class PM pm
    class FE fe
    class BE be
    class QA qa
    class DESIGN design
```

## 자동화 트리거 시퀀스

```mermaid
sequenceDiagram
    autonumber

    actor PM as 📄 PM / 기획자
    actor Designer as 🎨 디자이너
    participant Watch as 🔍 Change Watcher
    participant Spec as 📋 Spec Generator
    participant Dev as ⚙️ Code Generator
    participant Test as 🧪 Test Runner
    participant Review as ✅ Review Bot

    Note over PM,Review: 🔄 PRD 변경 트리거 플로우

    PM->>Watch: PRD 업데이트
    Watch->>Watch: 변경 범위 분석
    Watch->>Spec: 변경분 전달

    Spec->>Spec: 요구사항 파싱
    Spec->>Spec: API Gap 분석
    Spec->>Spec: FE Tech Spec 생성
    Spec-->>PM: ⚠️ 누락 API 목록 알림

    Spec->>Dev: Tech Spec 전달
    Dev->>Dev: 컴포넌트 코드 생성
    Dev->>Dev: API 훅 생성
    Dev->>Dev: 코드 통합

    Dev->>Test: 생성 코드 전달
    Test->>Test: TC 자동 생성
    Test->>Test: Unit Test 실행
    Test->>Test: Integration Test 실행

    alt 테스트 실패
        Test-->>Dev: ❌ 실패 → 코드 재생성
        Dev->>Test: 수정 코드 재전달
    end

    Test->>Review: ✅ All Pass
    Review->>Review: 코드 리뷰 (컨벤션 체크)
    Review->>Review: PR 생성
    Review-->>PM: 📬 PR 링크 알림

    Note over PM,Review: 🔄 Figma 변경 트리거 플로우

    Designer->>Watch: Figma 시안 업데이트
    Watch->>Watch: 디자인 diff 분석
    Watch->>Spec: 변경 컴포넌트 목록

    Spec->>Dev: 디자인 스펙 전달
    Dev->>Dev: Figma → Code 변환
    Dev->>Dev: 스타일 업데이트

    Dev->>Test: 변경 코드 전달
    Test->>Test: Visual Regression 실행

    alt 디자인 불일치
        Test-->>Dev: ❌ 불일치 → 재변환
    end

    Test->>Review: ✅ Visual Match
    Review-->>Designer: 📬 구현 결과 알림
```
