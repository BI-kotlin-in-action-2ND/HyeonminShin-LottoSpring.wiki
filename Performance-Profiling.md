로또 생성 부분에 존재하는 비즈니스 로직에 대해 3가지 카테고리로 나누어 성능 평가를 해보았다. 결과는 다음과 같다.

## 성능 측정 결과

(생성 모드: RANDOM / 측정 시간 단위: ms)

| Requested Lotto Count | Blocking | Coroutine (Default) | Coroutine (Virtual Thread) |
| --------------------: | -------: | ------------------: | -------------------------: |
| 100                   | 183      | 39                  | 187                        |
| 1,000                 | 740      | 279                 | 513                        |
| 10,000                | 3180     | 3760                | 3170                       |
| 100,000               | 32930    | 35840               | 32020                      |

**알 수 있는 점**

1,000 ~ 10,000개 사이 값 중 어딘가까지는 Dispatchers.Default를 쓴 coroutine이 우세했다. 하지만 결국 CPU 자원을 기반으로 생성하게 한 해당 로직은 대량 요청에는 적합하지 않다는 것을 알 수 있다. 가장 느린 것은 언제나 Blocking 로직이며 그럴 수 밖에 없다. LOOM은 Java 21부터 도입된 Virtual Thread을 코루틴 디스패치 적용한 것이다. 높은 처리량 기준으로는 Virtual Thread 기반이 제일 빠른 것을 알 수 있다.

결과가 이렇게 나온 것에는 이유가 존재한다. 애초에 사용 목적이 다른 kotlin의 coroutine과 java의 virtual thread 간의 차이가 있기 때문이다. coroutine은 동시성 이슈가 많이 발생하는 곳에 유용하며, virtual thread는 VM 안에서 발생하는 쓰레드 처리에 더 유용하다. 이런 점에서 보면 이 프로젝트에서는 **로또 생성에 집중하는 IO가 더 많이 일어난다**. 따라서 십만 개 이하의 로또 생성 트랜잭션이 자주 일어나는 환경에서는 coroutine을, 십만 개 이상의 로또 생성이 자주 일어나는 환경이라면 virtual thread를 이용하는 것이 바람직할 것이다.

## Coroutine VS. Virtual Thread

Java 21에 Virtual Thread가 정식으로 도입되기 전에 나온 영상을 기반으로 어떤 분이 정리한 글이 하나 있다. 추후 둘 중 어떤 것을 써야할지, 혹은 개념이 헷갈릴 때 보면 좋을 것이다.

https://perfectacle.github.io/2023/07/10/java-virtual-thread-vs-kotlin-coroutine/