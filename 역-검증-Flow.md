```mermaid
flowchart TB
    A["손패 + 조건 입력"]
    B["블럭 나누기"]
    A --> B
    
    %% 블럭 나누기 후 5가지 유형
    B --> C["일반형"]
    B --> D["치또이"]
    B --> E["불고"]
    B --> F["국사"]
    B --> G["조합형 + 일반형"]
    
    %% 블럭 나누기에 대한 주석(노트)
    %% Note right of B: "턴마다 유효패 3개가<br>winning tile이 될 수 있음을<br>(매턴마다 확인)"
    
    %% 최종 처리 단계
    H["80개 역에 대해<br>점수 높은 역 > 낮은 역 순으로<br>포함관계/예외관계 처리하면서 탐색<br>(역·점수)의 배열 리턴 [점수 확인]"]
    
    C --> H
    D --> H
    E --> H
    F --> H
    G --> H

```

참고 링크 :
[mermaid 공식홈페이지](https://mermaid.js.org/syntax/flowchart.html)