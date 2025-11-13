```mermaid
flowchart TB

    %% ===== 노드 정의 =====
    subgraph G1["Channel 단계"]
        channel["channel\n(input_value)"]
        metaExtract["meta 추출기\n(input_value 중 일부를 meta 로 분리)"]
        channel --> metaExtract
    end

    subgraph G2["BA 단계"]
        BA["BA\n(input_value + meta 수신)"]
    end

    subgraph G3["commonAgent 단계"]
        commonAgent["commonAgent\n(input_value + meta 수신)"]
        toolSelect["tool 선택 로직\n(meta 활용 가능)"]
        commonAgent --> toolSelect
    end

    subgraph G4["Tool 단계"]
        toolA["tool A\n(meta 중 필요한 값만 사용)"]
        toolB["tool B\n(meta 중 필요한 값만 사용)"]
    end

    %% ===== 흐름 =====
    metaExtract -->|meta| BA
    channel -->|input_value| BA
    BA --> commonAgent
    toolSelect --> toolA
    toolSelect --> toolB

    %% ===== 강조 표시 (meta 관련 항목 하이라이트) =====
    style metaExtract fill:#d0eaff,stroke:#007acc,stroke-width:2px
    style BA fill:#e6f7ff,stroke:#4a9bdc,stroke-width:1.5px
    style commonAgent fill:#e6f7ff,stroke:#4a9bdc,stroke-width:1.5px
    style toolSelect fill:#d0eaff,stroke:#007acc,stroke-width:2px

