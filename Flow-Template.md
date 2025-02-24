```mermaid
flowchart TD 
    %% C4 Styling
    classDef person fill:#08427B,stroke:#073B6F,color:#fff
    classDef system fill:#1168BD,stroke:#0B4884,color:#fff
    classDef external fill:#666,stroke:#0B4884,color:#fff
    classDef boundary fill:none,stroke:#666,stroke-dasharray: 5 5

    %% Components
    A[/이렇게 하면 평행사변형/]
    subgraph B[이렇게 하면 큰거]
        B1[이렇게하면 네모]
        B2[이렇게하면 네모]
    end
    db[(이렇게 하면 DB)]

    %% Relationships
    A --> B
    B1 -- 여기다가 글쓰면 됨 --> B2


    %% Apply styles
    class client A
    class B1,B2 system
    class db external
    class B boundary
```

참고 링크 :
[mermaid 공식홈페이지](https://mermaid.js.org/syntax/flowchart.html)