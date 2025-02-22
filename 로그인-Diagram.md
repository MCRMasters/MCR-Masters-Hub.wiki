```mermaid
graph TB
    %% C4 Styling
    classDef person fill:#08427B,stroke:#073B6F,color:#fff
    classDef system fill:#1168BD,stroke:#0B4884,color:#fff
    classDef external fill:#666,stroke:#0B4884,color:#fff
    classDef boundary fill:none,stroke:#666,stroke-dasharray: 5 5

    %% Components
    client[/게임 클라이언트/]:::person
    
    subgraph core[Core Server]
        auth[인증 서비스]:::system
        datamanager[데이터 관리 서비스]:::system
    end
    
    db[(유저 정보 저장소)]:::external

    %% Relationships
    client --[1] 로그인 요청--> auth
    auth --[2] 유저 정보 조회--> datamanager
    datamanager --[3] DB 조회--> db
    db --[4] 유저 정보 반환--> datamanager
    datamanager --[5] 유저 정보 전달--> auth
    auth --[6] 토큰 발급--> client

    %% Apply styles
    class core boundary
```