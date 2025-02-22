```mermaid
graph TD
    %% C4 Styling
    classDef person fill:#08427B,stroke:#073B6F,color:#fff
    classDef system fill:#1168BD,stroke:#0B4884,color:#fff
    classDef external fill:#666,stroke:#0B4884,color:#fff
    classDef boundary fill:none,stroke:#666,stroke-dasharray: 5 5

    %% Components
    client[/게임 클라이언트/]
    
    subgraph core[Core Server]
        gamemgmt[게임 관리 서비스]
        auth[인증 서비스]
        validator[게임 시작 검증 서비스]
    end

    subgraph game[Game Server]
        starter[게임 시작 핸들러]
    end

    %% Relationships
    client -- [1] 게임 시작 요청 --> gamemgmt
    gamemgmt -- [2] 토큰 검증 --> auth
    gamemgmt -- [3] 게임 시작 검증 --> validator
    gamemgmt -- [4] 게임 시작 요청 --> starter
    starter -. [5] 웹소켓 연결 .-> client

    %% Apply styles
    class client person
    class gamemgmt,auth,validator,starter system
    class core,game boundary
```