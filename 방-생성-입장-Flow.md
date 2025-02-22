```mermaid
graph TD
    %% C4 Styling
    classDef person fill:#08427B,stroke:#073B6F,color:#fff
    classDef system fill:#1168BD,stroke:#0B4884,color:#fff
    classDef boundary fill:none,stroke:#666,stroke-dasharray: 5 5

    %% Components
    client[/게임 클라이언트/]
    subgraph core[Core Server]
        auth[인증 서비스]
        roommgmt[방 관리 서비스]
        websocket_core[웹소켓 관리]
    end

    %% Room Entry Flow
    client -- [1] 방 생성/입장 요청 + 로그인 토큰 --> roommgmt
    roommgmt -- [2] 토큰 검증 --> auth
    roommgmt -- [3] 방 정보 응답 --> client
    client -- [4] 웹소켓 연결 요청 + 로그인 토큰 --> websocket_core

    %% Apply styles
    class client person
    class auth,roommgmt,websocket_core system
    class core boundary
```