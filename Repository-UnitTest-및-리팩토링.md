## Repository의 역할
Unit test를 하기 전에 `Repository가 현재 하고 있는 일`이 무엇인지 살핀다.
1. NetworkManager에 요청을 한다.
2. Cache처리가 될 수 있으면 한다.

### 문제점 및 고민
NetworkManager를 Test하는 로직은 이미 Unit Test를 한번 해보았기 때문에 수월하게 작성할 수 있었다. 
그런데...Repository가 `Cache 처리를 했는지 안했는지 어떻게 알 수 있을까?`

### 시도
MockCachemanager를 만든다음  실행이 되면 Bool값이 바뀌도록 설정을 했다.
만약, Cache처리를 `시도했다면 이 값들은 True`로 바뀔 것이다.

~~~swift
var checkCacheIsCalled: Bool = false
var setMemoryCacheIsCalled: Bool = false

let cache = NSCache<NSString, CachedData>()

func checkCache(url: URL) -> CachedData? {
    self.checkCacheIsCalled = true
    return nil
}

func setMemoryCache(url: URL, data: CachedData) {
    self.setMemoryCacheIsCalled = true
}
~~~

### 문제점 및 고민
MockCacheManager를 주입하려면 `CacheManager를 추상화 해서 주입`을 해야 했다.  
이때, CachenManager가 추상화된 프로토콜인 `CacheManagable은 associated Type`을 가지고 있기 때문에 CacheManagable을 가지고 있는 Repository에서 `associated Type을 구체적`으로 정해주어야했다.  
그렇지 않고, `프로토콜을 타입으로 사용`하고자 한다면 다시, 밑과 같은 `에러`를 마주 할 수 있었다.

```
Protocol 'CacheManagable' can only be used as a generic constraint because it has Self or associated type requirements
```

### 시도
CacheManager때와 마찬가지로 Repository를 한번 더 감쌀 수 있는 Wrapper를 선언해서 감싸주었다.
이제, `Case별로 Repository를 만들어서 Wrapper로` 감싸주면 될 것이다.
~~~swift
struct RepositoryWrapper<T: Repositoriable> {
    
    var repository: T?
    
    init(repository: T) {
        self.repository = repository
    }
    
    func fetchData<T: Codable>(endpoint: Endpointable, decodeType: T.Type, onCompleted: @escaping(T?) -> Void)  {
        repository?.fetchData(endpoint: endpoint, decodeType: decodeType, onCompleted: onCompleted)
    }
}
~~~

### 결과
두개의 Case로 Repository를 만들고 Test 할 수 있었다.
~~~swift
    var sut: RepositoryWrapper<Repository>!
    var sut2: RepositoryWrapper<MockCacheRepository>!
~~~

### 느낀점 및 배운점
- 위처럼 만들고 나니 `지나치게 추상화`를 시키는 것은 아닌가? associatedType을 만날때 마다 이렇게 할것인가? 에 대한 고민이  있었다.  
솔직히 말하면 이번 케이스에서는 필요가 없다.  
이렇게 복잡하고 읽기 어려워 질빠에는 Wrapper를 만들지말고 `두개의 Repository를 각각 만드는 것`이 더 편해 보인다.  
하지만, 만약 Repository들을 `한 배열에 담고 싶다`던지.. 한곳에 `하나의 Wrapper Type으로 모으고` 싶을 때에는 큰 도움이 될것이라 생각이 든다.

- Wrapper와 같은 방법 대신 `opaque type`을 활용하는 방법도 있다고 한다.  
이 부분은 조금더 공부해서 다음엔 적용을 시도 해야겠다.
