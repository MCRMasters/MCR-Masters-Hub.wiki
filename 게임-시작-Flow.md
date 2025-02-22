```mermaid
graph TD
    %% C4 Styling
    classDef person fill:#08427B,stroke:#073B6F,color:#fff
    classDef system fill:#1168BD,stroke:#0B4884,color:#fff
    classDef boundary fill:none,stroke:#666,stroke-dasharray: 5 5

    %% Components
    client[/게임 클라이언트/]
    subgraph core[Core Server]
        roommgmt[방 관리 서비스]
        websocket_core[웹소켓 관리]
    end
    subgraph gameserver[Game Server]
        websocket_game[웹소켓 관리]
        game_mgmt[게임 관리 서비스]
    end

    %% Game Connection Flow
    client -- [1] 게임 시작 요청 + 로그인토큰 --> roommgmt
    roommgmt -- [2] 게임 준비 요청 --> game_mgmt
    game_mgmt -- [3] 게임토큰 + 서버정보 생성 --> game_mgmt
    game_mgmt -- [4] 연결정보 --> roommgmt
    roommgmt -- [5] 연결정보 --> websocket_core
    websocket_core -- [6] 연결정보 전달 --> client
    client -- [7] 웹소켓 연결 --> websocket_game

    %% Apply styles
    class client person
    class roommgmt,websocket_core,game_mgmt,websocket_game system
    class core,gameserver boundary
```