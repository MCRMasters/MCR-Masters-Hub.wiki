```mermaid
graph TD
    %% C4 Styling
    classDef person fill:#08427B,stroke:#073B6F,color:#fff
    classDef system fill:#1168BD,stroke:#0B4884,color:#fff
    classDef external fill:#666,stroke:#0B4884,color:#fff
    classDef boundary fill:none,stroke:#666,stroke-dasharray: 5 5

    %% Components
    client[/게임 클라이언트/]
    subgraph game[Game Server]
        logic[게임 로직 처리]
        cache[(Redis Cache)]
    end
    subgraph core[Core Server]
        datamanager[데이터 관리 서비스]
    end
    db[(게임 기록 저장소)]

    %% Relationships
    client -- [1] WebSocket 연결 --> logic
    logic -- [2] 게임 상태 저장 --> cache
    logic -- [3] 게임 결과 저장 --> datamanager
    datamanager -- [4] DB 저장 --> db

    %% Apply styles
    class client person
    class logic,datamanager system
    class cache,db external
    class game,core boundary
```