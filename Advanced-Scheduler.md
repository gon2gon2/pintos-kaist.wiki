## 4.4BSD scheduler와 비슷한 MLFQS를 구현하라.
### MLFQS
- CPU burst가 짧은 프로세스에게 높은 우선순위를 주는 방식
- 우선순위가 높을수록 time quantum이 작다.
- 짧은 time quantum안에 프로세스가 종료된다. -> CPU burst가 작다.
- time quantum안에 못 끝냈다. -> CPU burst가 커서 짧은 애들 먼저 처리하고 나중에 처리한다.
- MLFQ는 최초에 배정된 큐에서 이동할 수 없지만, MLFQS는 aging이나 CPU burst에 따라 다른 큐로 이동할 수 있다.
- 처음 생성된 프로세스는 가장 높은 우선순위의 큐에 배정되고, 
- 다음과 같은 파라미터들이 필요하다.
    - 큐의 수
    - 각 큐마다의 스케줄링 알고리즘(높은 우선순위는 짧은 time quantum의 RR,가장 낮은 우선순위는 FCFS)
    - 어떤 프로세스를 상향/하향 시켜줄 것인가.
    - 프로세스가 service가 필요할 때 어떤 큐에 넣어줄지에 대한 방법
- 가장 일반적인 CPU 스케줄러이지만, 설정할 파라미터가 많아 가장 복잡하다.
### 4.4BSD scheduler
- [scheduling metrics](https://github.com/gon2gon2/pintos-kaist/wiki/scheduling-metrics) 중 average response time 를 줄이기 위한 스케줄러
- niceness

