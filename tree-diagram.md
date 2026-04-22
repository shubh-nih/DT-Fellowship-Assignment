# Daily Reflection Tree — Visual Diagram

```mermaid
flowchart TD
    START([🌙 START\nGood evening...]) --> A1_OPEN

    %% AXIS 1 — LOCUS
    subgraph AXIS1 ["AXIS 1 — Locus: Victim ↔ Victor"]
        A1_OPEN[Q: How would you describe today?\nSunny / Cloudy / Stormy / Unpredictable]
        A1_D0{Decision}
        A1_Q1_HIGH[Q: When things went well, what was responsible?\nI planned / I adapted / Team / Luck]
        A1_Q1_LOW[Q: When things went sideways, first instinct?\nFind control / Frustrated / Push alone / Wait]
        A1_D1_HIGH{Decision}
        A1_D1_LOW{Decision}
        A1_Q2_INT[Q: One moment you made a deliberate choice?\nHow I communicated / Kept going / Asked for help / Let go]
        A1_Q2_EXT[Q: Was there a moment you could have chosen differently?\nSpoken up / Asked for help / Maybe / No]
        A1_D2{→ A1_R_INT}
        A1_D3{Decision}
        A1_R_INT[/REFLECT: You see your hand in today. That's agency./]
        A1_R_EXT_AWARE[/REFLECT: You can see the choice — even if you didn't take it./]
        A1_R_EXT_STUCK[/REFLECT: Some days corner you. But there was a moment.../]
    end

    A1_OPEN --> A1_D0
    A1_D0 -->|Sunny/Cloudy/Unpredictable| A1_Q1_HIGH
    A1_D0 -->|Stormy| A1_Q1_LOW
    A1_Q1_HIGH --> A1_D1_HIGH
    A1_D1_HIGH -->|Planned/Adapted| A1_Q2_INT
    A1_D1_HIGH -->|Team/Luck| A1_Q2_EXT
    A1_Q1_LOW --> A1_D1_LOW
    A1_D1_LOW -->|Find control| A1_Q2_INT
    A1_D1_LOW -->|Frustrated/Push/Wait| A1_Q2_EXT
    A1_Q2_INT --> A1_D2 --> A1_R_INT
    A1_Q2_EXT --> A1_D3
    A1_D3 -->|Spoken up / Asked / Maybe| A1_R_EXT_AWARE
    A1_D3 -->|No real options| A1_R_EXT_STUCK

    %% BRIDGE 1→2
    A1_R_INT --> BRIDGE_1_2
    A1_R_EXT_AWARE --> BRIDGE_1_2
    A1_R_EXT_STUCK --> BRIDGE_1_2
    BRIDGE_1_2[["⟶ BRIDGE: Now let's look at what you gave..."]]

    %% AXIS 2 — ORIENTATION
    subgraph AXIS2 ["AXIS 2 — Orientation: Entitlement ↔ Contribution"]
        A2_OPEN[Q: Your most significant interaction today?\nGave / Received / Played safe / Depleted]
        A2_D1{Decision}
        A2_Q1_CONT[Q: Nature of contribution?\nOutside job desc / Taught / Unglamorous task / Hard feedback]
        A2_Q1_ENT[Q: What were you most aware of missing?\nRecognition / Resources / Credit / Others stepping up]
        A2_Q2_CONT[Q: Did anyone notice?\nYes+felt good / Yes+didn't need it / No+fine / No+bothered me]
        A2_Q2_ENT[Q: Did you hold back a contribution?\nYes-not appreciated / Yes-waited / Maybe / No-gave what I had]
        A2_D2_CONT{Decision}
        A2_D2_ENT{Decision}
        A2_R_CONT_DEEP[/REFLECT: Giving without needing seen — that's maturity./]
        A2_R_CONT_NOTICE[/REFLECT: It's human to want to be seen. You still gave./]
        A2_R_ENT_AWARE[/REFLECT: Entitlement is a ledger always open. What if you closed it?/]
        A2_R_ENT_HONEST[/REFLECT: Hard day. But what could you add tomorrow unbidden?/]
    end

    BRIDGE_1_2 --> A2_OPEN
    A2_OPEN --> A2_D1
    A2_D1 -->|Gave/Safe| A2_Q1_CONT
    A2_D1 -->|Received/Depleted| A2_Q1_ENT
    A2_Q1_CONT --> A2_Q2_CONT
    A2_Q1_ENT --> A2_Q2_ENT
    A2_Q2_CONT --> A2_D2_CONT
    A2_D2_CONT -->|Didn't need/Fine| A2_R_CONT_DEEP
    A2_D2_CONT -->|Felt good/Bothered| A2_R_CONT_NOTICE
    A2_Q2_ENT --> A2_D2_ENT
    A2_D2_ENT -->|Held back/Waited| A2_R_ENT_AWARE
    A2_D2_ENT -->|Maybe/No| A2_R_ENT_HONEST

    %% BRIDGE 2→3
    A2_R_CONT_DEEP --> BRIDGE_2_3
    A2_R_CONT_NOTICE --> BRIDGE_2_3
    A2_R_ENT_AWARE --> BRIDGE_2_3
    A2_R_ENT_HONEST --> BRIDGE_2_3
    BRIDGE_2_3[["⟶ BRIDGE: Who else was in your story today?"]]

    %% AXIS 3 — RADIUS
    subgraph AXIS3 ["AXIS 3 — Radius: Self-Centric ↔ Altrocentric"]
        A3_OPEN[Q: Today's biggest challenge — who came to mind first?\nJust me / My team / Specific colleague / Customer]
        A3_D1{Decision}
        A3_Q1_SELF[Q: Did anyone carry something you didn't notice?\nYes+too in my head / Yes+slack / Maybe / No+aware]
        A3_Q1_TEAM[Q: Was someone carrying more weight?\nYes+checked in / Yes+no bandwidth / No+shared / Unsure]
        A3_Q1_OTHER[Q: Did you do something to make it better?\nYes+small / Yes+real effort / No+noticed / Wanted but unsure]
        A3_D2_SELF{Decision}
        A3_D2_TEAM{Decision}
        A3_D2_OTHER{Decision}
        A3_R_SELF_EXPAND[/REFLECT: You just zoomed out in real time. The frame got bigger./]
        A3_R_SELF_OK[/REFLECT: Focus was right today. Tomorrow — look sideways once./]
        A3_R_TEAM_ACTIVE[/REFLECT: You saw someone carrying more — and checked in. That's transcendence./]
        A3_R_TEAM_PASSIVE[/REFLECT: You were paying attention. What's the smallest thing tomorrow?/]
        A3_R_OTHER_ACT[/REFLECT: Altrocentrism as quiet habit. You built it a little today./]
        A3_R_OTHER_NOTICE[/REFLECT: Noticing is the prerequisite. Name what you'd do next time./]
    end

    BRIDGE_2_3 --> A3_OPEN
    A3_OPEN --> A3_D1
    A3_D1 -->|Just me| A3_Q1_SELF
    A3_D1 -->|Team| A3_Q1_TEAM
    A3_D1 -->|Colleague/Customer| A3_Q1_OTHER
    A3_Q1_SELF --> A3_D2_SELF
    A3_D2_SELF -->|Yes/Maybe| A3_R_SELF_EXPAND
    A3_D2_SELF -->|No+aware| A3_R_SELF_OK
    A3_Q1_TEAM --> A3_D2_TEAM
    A3_D2_TEAM -->|Checked in| A3_R_TEAM_ACTIVE
    A3_D2_TEAM -->|No bandwidth/Shared/Unsure| A3_R_TEAM_PASSIVE
    A3_Q1_OTHER --> A3_D2_OTHER
    A3_D2_OTHER -->|Yes small/Yes effort| A3_R_OTHER_ACT
    A3_D2_OTHER -->|No/Wanted| A3_R_OTHER_NOTICE

    %% SUMMARY + END
    A3_R_SELF_EXPAND --> SUMMARY
    A3_R_SELF_OK --> SUMMARY
    A3_R_TEAM_ACTIVE --> SUMMARY
    A3_R_TEAM_PASSIVE --> SUMMARY
    A3_R_OTHER_ACT --> SUMMARY
    A3_R_OTHER_NOTICE --> SUMMARY

    SUMMARY[["📋 SUMMARY\nAxis 1: {axis1.dominant}\nAxis 2: {axis2.dominant}\nAxis 3: {axis3.dominant}\n3 questions for tomorrow"]]
    SUMMARY --> END([✓ END\nGood night. See you tomorrow.])

    %% Styling
    classDef startEnd fill:#1a1a2e,color:#fff,stroke:#7c83fd
    classDef question fill:#16213e,color:#e0e0e0,stroke:#0f3460
    classDef decision fill:#0f3460,color:#fff,stroke:#533483
    classDef reflection fill:#533483,color:#fff,stroke:#e94560
    classDef bridge fill:#e94560,color:#fff,stroke:#e94560
    classDef summary fill:#2d6a4f,color:#fff,stroke:#40916c

    class START,END startEnd
    class A1_OPEN,A1_Q1_HIGH,A1_Q1_LOW,A1_Q2_INT,A1_Q2_EXT question
    class A2_OPEN,A2_Q1_CONT,A2_Q1_ENT,A2_Q2_CONT,A2_Q2_ENT question
    class A3_OPEN,A3_Q1_SELF,A3_Q1_TEAM,A3_Q1_OTHER question
    class A1_D0,A1_D1_HIGH,A1_D1_LOW,A1_D2,A1_D3 decision
    class A2_D1,A2_D2_CONT,A2_D2_ENT decision
    class A3_D1,A3_D2_SELF,A3_D2_TEAM,A3_D2_OTHER decision
    class A1_R_INT,A1_R_EXT_AWARE,A1_R_EXT_STUCK reflection
    class A2_R_CONT_DEEP,A2_R_CONT_NOTICE,A2_R_ENT_AWARE,A2_R_ENT_HONEST reflection
    class A3_R_SELF_EXPAND,A3_R_SELF_OK,A3_R_TEAM_ACTIVE,A3_R_TEAM_PASSIVE,A3_R_OTHER_ACT,A3_R_OTHER_NOTICE reflection
    class BRIDGE_1_2,BRIDGE_2_3 bridge
    class SUMMARY summary
```