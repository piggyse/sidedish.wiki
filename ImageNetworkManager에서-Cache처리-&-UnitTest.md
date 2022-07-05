## 계기
Caching하는 로직을 UnitTest하고 싶었다.  
하지만 Caching하는 함수만을 따로 빼서 `Test하기는 어려웠다`.  
왜냐하면, ImageNetworkManager의 `request함수 안에 모든 로직`이 들어가 있기 때문이다.

`현재 Cache하는 Flow`  
repository -> ImageNetworkManager reqeust  

`reqeust가 처리되는 과정`
1. Memory에 Cache가 있는 지 확인
2. 없으면 Disk에 Cache가 있는지 확인
3. Disk에 있다면 네트워크 요청을 보내기 전에 그 값을 가지고 와서 리턴, MemoryCache에 값을 저장
4. Disk에도 요청값이 없다면 Network요청, Disk, Memory에 값을 저장.

이 과정에서 Caching TestCode를 작성하다보니 request 함수 하나에 Caching과 networking요청이 다 있어서 필요한 부분(Caching)만 Test가 힘든 문제가 생겼다.   
`네트워크 매니저는 Network작업`만 하고 `Cache를 처리하는 클래스는 Cache처리`만 하도록 `분리` 할 수는 없을까?  

### 1 ~ 3번 과정을 분리해보자!  
Repository에서 Cache처리가 가능한지 확인을 하고 Cache가 가능하다면 NetworkManger에게 요청을 하지 않고 바로 값을 VC에게 전달해주자.  

`예상 그림`  

![스크린샷 2022-05-18 오후 4 50 07](https://user-images.githubusercontent.com/80263729/168986487-7afffb05-1372-45f9-bf06-148c717bdcb7.png)

### Protocol & Associatedtype
- `고민`: Cache를 하는 경우는 Image뿐만아니라 다른 값도 들어올 수 있는데 어떻게 하면 추상화 시킬 수 있을까?
- `시도`: 현재 상황에서는 Image밖에 Cache를 하지 않지만 `후에 어떤 값을 Cache할지 모르기 때문에 Protocol과 associatedtype을 이용`해 Cache Dictionary에 Value로 들어오게 했다.
~~~swift
protocol CacheManagable {
    associatedtype CachedData
    func checkCache(url: URL) -> CachedData?
}
~~~

~~~swift
struct ImageCacheManager: CacheManagable {
    typealias CachedData = NSData 
    private let cache = NSCache<NSString, CachedData>() 
~~~

### Refactory Repository
- `고민`: Cache처리를 하지 않는 request마저 Cache처리 로직을 넣는다면 `비효율적`인게 아닌가.?
- `시도`:Repository를 생성할 때 `cacheManager를 매개변수`로 받게 추가 하고, `기본값을 nil`로 주었다.
   - CacheManager를 주입한다면 request에서 CacheManager가 일을 할 것이고 아니면 실행 되지 않을 것이다.
~~~swift
struct NetworkRepository<C: CacheManagable> {
    // NetworkManagable를 채택한 NetworkManager가 어떤 것일지에 따라 request가 달라짐.
    private var networkManager: NetworkManagable?
    private var cacheManager: C?
    
    init(networkManager: NetworkManagable, cacheManager: C? = nil) {
        self.networkManager = networkManager
        self.cacheManager = cacheManager
    }
    func fetchData<T: Codable>(endpoint: Endpointable, decodeType: T.Type, onCompleted: @escaping(T?) -> Void) {
        guard let url = endpoint.getURL() else { return }
        ...
~~~

### 예시.
- Cache를 사용하고 싶지 않을 때
~~~swift
 networkRepository = NetworkRepository(networkManager: NetworkManager(session: .shared))
~~~
- 특정 Cache처리를 사용하고 싶을 때
~~~swift
networkRepository = NetworkRepository(
    networkManager: ImageNetworkManager(session: .shared),
    cacheMagnager: ImageCacheManager.shared
)
~~~

### DownLoadTask의 문제점
`고민`  
현재 ImageNetworkManager는 Disk와 Memory둘다 Caching이 되어 있지 않아서 네트워크에 request했을때, `downloadTask형식으로 file을 저장`하도록 되어있다.  
이때, 똑같은 이미지의 재요청이 왔을 때 `다시 disk에서 찾고 Memory Cache에 올리는 성능저하 이슈를 제거하기 위해서 file이 저장한 뒤 바로 MemoryCache에 올리는 로직`을 구현했다.  
하지만, 이렇게 하기 위해서는 `ImageNetworkManager가 Cache에 접근`을 할 수 있어야했다.  
ImageNetwork와 Cache처리를 분리 해놓았기 때문에 서로를 모르는것이 맞다고 생각이 되는데.. `어떻게 하면 Cache처리를 넘길 수 있을까?`

`시도`  
ImageCacheManager에 MemoryCache를 추가하는 함수를 하나 더 선언한다.

~~~swift
func setMemoryCache(url: URL, data: CachedData) {
    let cacheKey = url.lastPathComponent  // key
    self.cache.setObject(data, forKey: cacheKey as NSString)
}
~~~

request시 성공이 됬다면 CacheManager에게 MemoryCache에 추가하도록 한다.

~~~swift
networkManager?.request(endpoint: endpoint, completion: { (result: Result<T?, NetworkError>) in
    switch result {
    case .success(let success):
        onCompleted(success)
        
        // 이부분은 Cahce처리가 set되어 있지 않다면 실행이 되지 않을 것이다.
        if let data = success as? C.CachedData {
            cacheManager?.setMemoryCache(url: url, data: data)
        }
    case .failure(let error):
        os_log(.error, "\(error.localizedDescription)")
        }
    }
)
~~~

### UnitTest중 만난 문제 (Wrapper)

`에러.`  

프로토콜을 이용하여 UnitTest를 진행하려고 했으나 밑과 같은 에러를 마주침.

<img width="789" alt="스크린샷 2022-05-19 오후 2 45 46" src="https://user-images.githubusercontent.com/80263729/169255860-8a8c5f63-6bf1-41b9-b656-cb4721780657.png">  

Protocol 'CacheManagable' can only be used as a generic constraint because it has Self or associated type requirements 

`원인.`  

`associated 타입`은 일반 generic타입과 다르게 구현 타입이 `프로토콜을 채택한 시점에서 구현타입`이 정해진다.
프로토콜을 채택해야 associated타입을 제공하는데, 만약 프로토콜이 함수의 인자, 변수의 타입, 콜렉션의 타입으로 사용되면
`컴파일러는 associated 타입을 알 수 없다`.[참고](https://sanichdaniel.tistory.com/16)

`시도.`  

associated타입을 특정하기 위해서 Wrapper클래스를 만들어 본다.. 
지금 Wrapper클래스의 역할을 하는 것은 repository이다.  
하지만, respository로 test를 Cache만 따로 test하는 의미가 희석이 될 수 있기 때문에 `MockWrapper를 만들어서 해결`을 시도.  

~~~swift
struct MockCacheManagerWrapper<C: CacheManagable> {
    
    let cacheManager: C?
    
    init(cacheManger:C) {
        self.cacheManager = cacheManger
    }   
    
    func checkCache(url:URL) -> C.CachedData? {
        cacheManager?.checkCache(url: url)
    }
   
    func setMemoryCache(url: URL, data: C.CachedData) {
        cacheManager?.setMemoryCache(url: url, data: data)
    }
}

~~~~



### 배운점 및 느낀점
- 다양한 Case를 위해서 Protocol과 Generic을 사용했으나 가독성은 매우 떨어진 듯 하다.

- FileManager와 Protocol의 associated 타입에 대해 조금더 이해를 하게 되었다.

- Cache처리를 Test하기 위해서 나눈 것인데, 막상 Test하려하니 `cache가 private로 선언이 되어있어서 Test`가 힘듬.  
따라서, Mock객체를 이용해서 Test하거나 이 Cache를 사용하는 곳인, Repository의 fetchData함수를 Test해서 Cache가 잘 되어있는지 아닌지 확인해야 할 것 같다.  
`로직을 분리 하는 것`과 `Test하기 좋은 코드`를 짜는 것은 비슷하지만 `다른 영역`인 것 같다는 생각이 들었다.

