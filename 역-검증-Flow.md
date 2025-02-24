```mermaid
graph TB
    A[손패 + 조건 입력] --> B[블럭 나누기]
    B --> C["텐파이 손패에서 34개의<br>winning tile을 입력해봐서<br>[텐파이패 확인]"]
    B --> D[일반형]
    B --> E[치또이]
    B --> F[불고]
    B --> G[국사]
    B --> H[조합룡 + 일반형]
    D --> I[80개 역에 대해 점수 높은 역 -> 낮은 역 순으로<br>포함관계/예외관계 처리하면서 탐색]
    E --> I
    F --> I
    G --> I
    H --> I
    I --> J["{역: 점수}의 배열 리턴<br>[점수 확인]"]
    style C fill:#FFEEFD,stroke:#333,stroke-width:2px
    style J fill:#FFDDFD,stroke:#333,stroke-width:2px

```