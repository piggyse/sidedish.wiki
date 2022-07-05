## 계기
우리가 Unit Test용 Target을 만들면 그림과 같이 폴더 구조가 형성이 된다.   
이 때, `각 Test에 필요한 파일만 Target Membership에 체크`를 하고 싶었다.(Test에 필요없는 Code마저 Target에 포함시키는 것은 비효율적이므로..)  

<br>

|폴더|TargetMembership|
|---|---|
|![스크린샷 2022-05-20 오전 11 58 21](https://user-images.githubusercontent.com/80263729/169441505-42f72382-295d-499d-a8d1-d867cf71b472.png)|![스크린샷 2022-05-20 오전 11 59 18](https://user-images.githubusercontent.com/80263729/169441603-9fb1cea2-6804-49a0-ba10-a07255fc21f3.png)|

### 문제점
Test를 위한 `MockData를 불러올 때 문제점`이 생겼다.  
보통 프로젝트안의 데이터를 불러올떄 사용했던 코드는 밑과 같다.

~~~swift
Bundle.main.url(forResource: name, withExtension: "json")
~~~

하지만, 위의 경로로 파일을 찾을 경우 파일을 찾을 수 없다는 `에러`가 나온다.

### 원인
Apple의 플랫폼에서 앱들은 `번들단위로 배포`가 되기 때문에 내부 파일에 엑세스 하려면, 먼저 설정된 기본 `번들 내에서 검색`을 해야하는 것이다.   
하지만 위의 코드에서 `bundle.main`은 TestBundle에 액세스 하는 것이 아니라 main app target에 접근하는 것이기 때문에 찾지 못한다.

### 시도
기본 Bundle을 main이 아닌 Test로 바꿔주자.  

~~~swift
let bundle = Bundle(for: Self.self)  // 현재 번들
~~~

~~~swift
let url = bundle.url(forResource: name, withExtension: "json") // 현재 번들에서 파일을 찾는다.
~~~


### 느낀점 및 배운점
- 현재 앱은 작은편이지만 규모가 큰 앱일 수록 필요한 Code만 Test하는 것은 중요하다고 생각하기에, Target설정과 bundle의 개념은 중요하다.

- Main bundle이 모든 값을 가지고 있다고 생각하지 말자.

- local 리소스를 가지고 올때에는 Bundle을 주입받도록 해서 이런 에러를 미연에 예방할 수 있게 하자.

- 여러개의 Bundle과 Target을 다뤄볼 기회가 없었는데 Test Code를 짜면서 이러한 경험도 하게 된것 같다.

- Bundle과 Target개념을 잘 숙지한다면, Test뿐만아니라 각종 버전 관리도 가능할 것이라 생각이 든다.

[참고](https://www.swiftbysundell.com/articles/working-with-files-and-folders-in-swift/)
