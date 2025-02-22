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
        usermgmt[유저 관리 서비스]
        auth[인증 서비스]
        datamanager[데이터 관리 서비스]
    end
    db[(유저 정보 저장소)]

    %% Relationships
    client -- [1] 회원가입 요청 --> usermgmt
    usermgmt -- [2] 유저 정보 검증 --> auth
    auth -- [3] 유저 정보 저장 --> datamanager
    datamanager -- [4] DB 저장 --> db

    %% Apply styles
    class client person
    class usermgmt,auth,datamanager system
    class db external
    class core boundary
```