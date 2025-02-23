```mermaid
graph TD
    %% C4 Styling
    classDef person fill:#08427B,stroke:#073B6F,color:#fff
    classDef system fill:#1168BD,stroke:#0B4884,color:#fff
    classDef external fill:#666,stroke:#0B4884,color:#fff
    classDef boundary fill:none,stroke:#666,stroke-dasharray: 5 5

    %% Components
    client[/게임 클라이언트/]
    oauth[OAuth 제공자]
    subgraph core[Core Server]
        auth[인증 서비스]
        usermgmt[유저 관리 서비스]
    end
    db[(유저 정보 DB)]

    %% Relationships
    client -- [1] OAuth URL 요청 --> auth
    client -- [2] OAuth 페이지 접근 --> oauth
    oauth -- [3] Authorization Code와 함께 리다이렉트 --> client
    client -- [4] Authorization Code 전달 --> auth
    auth -- [5] Code + Client Secret으로 Access Token 요청 --> oauth
    auth -- [6] 유저 정보 요청 --> oauth
    auth -- [7] DB 저장 및 조회 --> usermgmt
    usermgmt -- [8] DB 처리 --> db
    auth -- [9] 서비스 토큰 --> client

    %% Apply styles
    class client person
    class auth,usermgmt system
    class oauth,db external
    class core boundary
```