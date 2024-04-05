API 사용자가 겪을 수 있는 이슈들보다는 개발 과정에서 겪은 이슈들과 그 해결 과정에 초점을 맞추어 작성했다.

## **Common Issues and Solutions**

### **Issue: *.jar file & *-plain.jar file**

**Solution**:

- *.jar은 실행 가능한 아카이브, *-plain.jar은 실행 불가능한 아카이브.
- Spring Boot 2.5부터 생긴 기능인데 build.gradle.kts에 다음을 추가함으로써 plain.jar의 생성을 막을 수 있다.
- https://docs.spring.io/spring-boot/docs/2.6.7/gradle-plugin/reference/htmlsingle/#packaging-executable.and-plain-archives 
```kotlin
tasks.named<Jar>("jar") {
    enabled = false
}
```
    

### **Issue: @Scheduled 동작이 제대로 안됨**

- `WinningLottoInformation` class의 `round` 변수를 통제하기 위해서 Mutex를 걸어주는 작업을 했다.
- 하지만, 로직 상에는 문제가 없는데도 불구하고 제대로 cron대로 생성되지 않는 문제점이 존재했다.

**Solution**:

- 알고보니 Deadlock에 걸린 상태였다.

```kotlin
@Component
class WinningLottoInformation {
    val roundMutex = Mutex()
    var round: Int = 1
        protected set

    suspend fun increaseRound() {
	      roundMutex.withLock {
		        round += 1
		    }
    }
}

////////////////////////////////////////////////////////////////////////////
@Scheduled(cron = "\${schedule.cron}")
    suspend fun createWinningLotto() {
        coroutineScope {
            withContext(Dispatchers.IO) {
                winningLottoInformation.roundMutex.withLock {
                    val round = winningLottoInformation.round
                    winningLottoInformation.increaseRound()
                }
        ...
    }
```

- 전형적인 교착 상태가 생겨 아래 로직으로 진행되지 못한채로 정지해있었던 것이다.
- 바뀐 코드는 다음과 같다.

```kotlin
@Component
class WinningLottoInformation {
    val roundMutex = Mutex()
    var round: Int = 1
        protected set

    fun increaseRound() {
        round += 1
    }
}

////////////////////////////////////////////////////////////////////////////
@Scheduled(cron = "\${schedule.cron}")
    suspend fun createWinningLotto() {
        coroutineScope {
            withContext(Dispatchers.IO) {
                winningLottoInformation.roundMutex.withLock {
                    val round = winningLottoInformation.round
                    winningLottoInformation.increaseRound()
                    
                    ...
                }
            }
        }
    }
```

- increaseRound() 내부의 lock을 없애준 다음, 전체 당첨 번호 생성 로직에 의존하게끔 만들었다.

### **Issue: Service 안의 @Transactional 애노테이션 동작 이상**

좀 더 빠른 로또 생성 처리를 위해 Kotlin의 coroutine을 도입했다. 문제는 @Transactional 애노테이션이 붙은 함수를 suspend 함수로 만들었을 때 발생했다. 트랜잭션이 종료되어 commit되고 난 이후 [[user.money](http://user.money/)](http://user.money) 정보를 dirty-checking으로 update 쿼리를 날려줄거라 예상했지만 그냥 종료되는 현상이 발생했다.

구글링 결과 결국 원인은 JPA 동작 방식에 있었는데 간단히 요약하자면, Service와 Repository의 커넥션이 발생하여 자동적으로 생성된 ThreadLocal이 존재한다. JPA에서 해당 ThreadLocal을 기준으로 동작하는 방식인데 다른 쓰레드로 갈아타버리는 루틴이 생기면 다른 ThreadLocal이 생성되기 때문에 요청한 곳에 있는 ThreadLocal의 값은 변경되지 않으므로 결국 JPA의 이점을 챙길 수 없는 상황이 생겨버리는 것이다.

**Solution**:

- @Transactional 애노테이션이 붙은 함수는 suspend 함수화 시켜서는 안된다.
- 고쳐야할 것 같긴한데, 지금은 Blocking IO와 Non-Blocking IO의 브릿지 역할을 하는 runBlocking으로 제어하고 있다.
    - 고쳐야 하는 이유는 공식 문서에서도 설명하는데 결국 이걸 사용하게 되면 추가적인 쓰레드의 생성을 방해하므로 coroutine을 사용하는 이유가 없을 수도 있다.
    - 그래서 가급적이면 쓰지말고 써도 main()이나 최상위 함수에서만 쓰는 것을 권장한다.
- Repository에 접근하는 Disk IO 로직과 비즈니스 로직 부분을 분리해서 비즈니스 로직 부분만을 비동기화 시켰다.

### **Issue: docker build 시, 암시적인 의존 문제 발생**

```kotlin
165.9 Starting a Gradle Daemon (subsequent builds will be faster)
260.9 > Task :checkKotlinGradlePluginConfigurationErrors
279.3 > Task :processResources
279.4 > Task :copyDocs FAILED
290.9 > Task :compileKotlin
295.4 w: file:///app/src/main/kotlin/com/hm/hyeonminshinlottospring/domain/lotto/service/LottoService.kt:138:59 'toEntities(User, Int): List<Lotto>' is deprecated. Blocking IO method
295.6 
295.6 FAILURE: Build failed with an exception.
295.6 
295.6 * What went wrong:
295.6 A problem was found with the configuration of task ':copyDocs' (type 'Copy').
295.6   - Gradle detected a problem with the following location: '/app/src/main/resources/static/docs'.
295.6     
295.6     Reason: Task ':processResources' uses this output of task ':copyDocs' without declaring an explicit or implicit dependency. This can lead to incorrect results being produced, depending on what order the tasks are executed.
295.6     
295.6     Possible solutions:
295.6       1. Declare task ':copyDocs' as an input of ':processResources'.
295.6       2. Declare an explicit dependency on ':copyDocs' from ':processResources' using Task#dependsOn.
295.6       3. Declare an explicit dependency on ':copyDocs' from ':processResources' using Task#mustRunAfter.
295.6     
295.6     For more information, please refer to https://docs.gradle.org/8.5/userguide/validation_problems.html#implicit_dependency in the Gradle documentation.

```

위와 같은 Gradle 에러가 발생했다. 이는 Gradle로 빌드를 진행할 때, task 간의 암시적인 의존 문제가 존재할 때 해당 에러가 출력된다. 공식 문서를 봐도 처음엔 이해가 잘 안됐는데 결국 순서(Ordering)을 헷갈려해서 생기는 문제다.

위쪽에 Task: 로 진행되는 테스크의 순서를 보면 문제가 발생하는 processResources와 copyDocs 테스크 간의 경로 접근이 표시되는 경로에서 겹쳐서 Gradle 입장에선 어디를 먼저 우선순위 테스크로 두고 실행해야 할지 모른다.

- `processResources` 란?
    
    [[ProcessResources (Gradle API 8.7)](https://docs.gradle.org/current/javadoc/org/gradle/language/jvm/tasks/ProcessResources.html)](https://docs.gradle.org/current/javadoc/org/gradle/language/jvm/tasks/ProcessResources.html)
    
    Jvm에서 실행하는 테스크다. 설명은 다음과 같이 되어있다.
    
    Copies resources from their source to their target directory, potentially processing them. Makes sure no stale resources remain in the target directory.
    

**Solution**:

- processResources가 커스텀 테스크인 copyDocs보다 먼저 실행되어야한다는 것을 표시하기 위해 Gradle 문법인 [[mustRunAfter](https://docs.gradle.org/8.5/dsl/org.gradle.api.Task.html#org.gradle.api.Task:mustRunAfter(java.lang.Object%5B%5D))](https://docs.gradle.org/8.5/dsl/org.gradle.api.Task.html#org.gradle.api.Task:mustRunAfter(java.lang.Object[]))을 사용한다.
- 참고 링크: [[https://github.com/happymoment-s/TIL/blob/master/Gradle/[Gradle][Task]](https://github.com/happymoment-s/TIL/blob/master/Gradle/%5BGradle%5D%5BTask%5D) 태스크 정리.md](https://github.com/happymoment-s/TIL/blob/master/Gradle/%5BGradle%5D%5BTask%5D%20%ED%83%9C%EC%8A%A4%ED%81%AC%20%EC%A0%95%EB%A6%AC.md)

### **Issue: ssh .pem 파일의 권한 문제**

![Screenshot 2024-04-03 at 4.29.31 PM.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/129ea3b7-02ef-4e22-b3a3-88730328b2f3/558b6272-0847-4ff8-9f7b-afebc0ea300a/Screenshot_2024-04-03_at_4.29.31_PM.png)

ssh로 Oracle Cloud 접속을 하려 하는데 키 파일 권한이 너무 열려있다는 에러다.

**Solution**:

- chmod 600 명령어로 권한을 축소시켜준다.

### **Issue: Ubuntu 20.04에서 docker-compose 버전이 너무 낮음**

**Solution**:

[[docker-compose 명령어 수행 시, docker-compose.yml is unsupported](https://cmaven.github.io/docker/docker-compose-version-unsupported/)](https://cmaven.github.io/docker/docker-compose-version-unsupported/)

- 만약 which로 경로 봤는데 잘 안 잡혀있으면, ~/.bashrc 에다가 alias로 경로 맞춰서 추가해주기

### **Issue: docker-compose 특정 컨테이너 살리기**

여러 서비스 중 하나의 서비스만 죽었을 때 다 다운시키고 살리기는 너무 큰 비용이 든다.

**Solution**:

```bash
docker-compose restart [서비스 이름]
docker-compose restart -t 30 [서비스 이름] # failover 테스트하고 싶을 때
```