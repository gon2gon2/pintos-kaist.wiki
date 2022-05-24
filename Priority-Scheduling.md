## 1. Priority Scheduling
- 우선순위가 높은 스레드가 먼저 스케줄될 수 있도록한다.
- 우선순위의 범위: 0 ~ 63

***

## 2. Priority Scheduling and Synchronization
- 여러 스레드가 critical data에 접근하려고 하는 경우 우선순위가 높은 thread가 점유하도록 한다.


***

## 3.Priority Inversion Problem
- 우선순위가 높은 쓰레드가 낮은 쓰레드를 기다리는 현상
### 3-1. Priority Donation
- 낮은 우선순위의 스레드에게 자신의 우선순위 donation

### 3-2. Multiple Donation
- 낮은 우선순위의 스레드가 여러개의 lock을 가진 경우, 여러 곳에서 donation

### 3-3. Nested Donation
- 낮은 우선순위의 스레드가 가진 lock을 얻기 위해 donation, 그 스레드가 다시 자기보다 낮은 스레드의 lock을 얻기 위해 donation