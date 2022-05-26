## thread의 기본적인 흐름도
- thread/init.c 에서 나오는 thread들, 그 외의 코드들에 있는 thread들은 모두 커널 쓰레드이다.
- thread.c 의 `kernel_thread` : 인자로 받은 function을 실행시킴 -> 그 인자는 thread가 종료될 떄 까지 실행되는 main함수의 역할인데 idle 쓰레드라고 불린다. pintos kernel 위에서 여러 스레드가 동시에 실행되게 한다.
- 우리가 할 일은 이 idle 스레드 위에서 여러 스레드가 동작하게 하는 것.
- 커널스레드는 idle 스레드를 생성하면서 시작된다. 
- thread_start에서 create하는 순간 idle 스레드가 생성되고 idle함수가 실행된다. 

thread_create: kernel_thread를 레지스터에 올려서 실행시켜줌.

## 범용 레지스터?

## thread의 구조

## 