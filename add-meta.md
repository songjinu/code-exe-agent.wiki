```mermaid
flowchart LR

    %% ===== 노드 그룹 =====
    subgraph G1["Channel 단계"]
        channel["channel\ninput_value"]
        metaExtract["meta 추출기\n(input_value 중 일부를 meta 로 분리)"]
        channel --> metaExtract
    end

    subgraph G2["BA 단계"]
        BA["BA\ninput_value + meta 수신"]
    end

    subgraph G3["commonAgent 단계"]
        commonAgent["commonAgent\ninput_value + meta 수신"]
        toolSelect["tool 선택 로직 (meta 활용 가능)"]
        commonAgent --> toolSelect
    end

    subgraph G4["Tool 단계"]
        toolA["tool A\n(meta 중 필요한 값만 사용)"]
        toolB["tool B\n(meta 중 필요한 값만 사용)"]
    end

    %% ===== 흐름 =====
    metaExtract -->|meta| BA
    channel -->|input_value| BA
    BA -->|input_value + meta| commonAgent
    toolSelect --> toolA
    toolSelect --> toolB
