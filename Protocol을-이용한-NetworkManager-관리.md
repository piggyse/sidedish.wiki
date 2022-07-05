### 배경
서버에서 전체적인 데이터(음식 이름, image URL..)들을 가지고 오는 `NetworkManager`   
서버에서 가지고온 데이터 중 image URL을 가지고 image를 불러오는 `ImageNetworkManagner`  
둘 다 서버로 요청하는 함수를 통해 데이터를 받아오고 있는데 몇몇 코드가 겹침을 알 수 있었다.  
따라서, 이 둘을 protocol로 묶고 protocol의 Extension을 통해 `겹치는 코드를 제거` 및 실제로 이 NetworkManager들을 사용하는 곳(ViewController)에서의 `의존성 역전`을 시도함

### Key Point
-  NetworkManager는 Decoding을 해야하지만 imageNetworkManager는 따로 `Decoding이 필요없음`

- `Protocol의 Extension을 이용`하면 default값을 줄수 있어 중복 코드를 줄일 수 있다.

### 해결 중 고민
기존의 서버로 요청을 보내는 request함수는 제네릭 타입을 사용중이다.
~~~swift
func request<T:Codable>(endpoint: Endpointable, completion: @escaping((Result<T?, NetworkError>) -> Void))
func dataTask<T: Decodable>(urlRequest: URLRequest, completion: @escaping((Result<T?, NetworkError>) -> Void))
~~~
이 때, imageManager의 Reqeust안에 Result에는 성공시 UIImage를 전달하도록 되어있는데, UIImage는 decoding이나 Codable을 채택한 제네릭 T를 사용하기 까다로웠음.  
`UIImage대신 Codable을 채택할 수 있는 Data?타입`으로 변경해야 하나? 등의 고민이 있었으나  
프로토콜에 대해 조금더 알아본 결과 프로토콜 선언부에 제네릭 T가 만족해야할 프로토콜(이경우에는 Codable)을 구체타입인 ImageManageNetwork등에서 `반드시 지키지 않아도 되고`
바꿀수 있다는 것을 알게 되었고, `ImageNetwork에서는 제네릭 T가 Codable을 만족하지 않는 방법으로 진행`

### 시도 결과
- extension으로 중복된 코드를 제거한 결과, 단순하게 StatusCode를 가져오는데 도움을 주던 코드의 중복이 사라졌다.  
request, dataTask함수는 decoding되는 값이 달라서 extension으로 빼기 힘들었다.
~~~swift
    func getStatusCode(response: URLResponse?) -> Int? {
        guard let httpResponse = response as? HTTPURLResponse else { return nil }
        return httpResponse.statusCode
    }
~~~
- 구체타입에서 추상타입에 의존하도록 바꾸어 주었다.
~~~swift
var networkManger: NetworkManger = NetworkManger(.shared) -> var networkManager: NetworkManagable?
~~~

### 느낀점
생각보다 `코드의 양이 많이 줄지는 않았다`.  
오히려, 프로토콜을 선언함으로써 생긴 코드가 더 많아진 느낌이다.(의존성을 주입하는 코드도 써야하기에...)    
하지만, 구체타입이 아닌 추상타입에 의존하도록 하고 적절한 타이밍에(내 생각) 의존성을 주입해줌으로써 `좀 더 Testable한 코드가 되었다고 생각`이 든다.

### 기록 후 추가로 알게된 사항
 Extension을 통해 reqeust와 dataTask작업마더 기본값을 주어보려 시도 했으나, `ImageNetworkManager의 request가 아닌 Default로 선언한 request가 호출되는 것`이 확인.  

이유: default로 선언한 경우 프로토콜을 채택한 곳에서 아무리 똑같은 이름으로 바꾸더라도 `제네릭 T가 채택하는 프로토콜이 다르면 함수를 다르게 인식`한다.  

`따라서, Extension으로 뺴지 않는 편으로 수정.`  

실험 예시.
- 제네릭 타입도 없고, 프로토콜만 채택한 경우  
  <img src="https://user-images.githubusercontent.com/80263729/168810125-669020cb-fd2c-4c93-9f80-0c1277382af0.png" width="50%" height="400"/>

- 프로토콜을 따르는 제네릭이 있는 경우  
  <img src="https://user-images.githubusercontent.com/80263729/168810144-fb0229b3-87c5-4a1b-aaa4-0a67fd85dd26.png" width="50%" height="400"/>

- 프로토콜을 따르는 제네릭이 있고 Extension으로 구현했을 경우  
함수가 두개(extension으로 구현, 구체타입에서 구현)가 보이는 것을 확인 할 수 있다.   
  <img src="https://user-images.githubusercontent.com/80263729/168810142-61d8563f-91e1-4005-a717-e6f939a60f03.png" width="50%" height="400"/> 


### 배운점 및 느낀점
- 구체타입에서 추상타입으로 의존성을 바꾸었다고 해도 바로 Testable한 코드가 되었다고 말하기는 어렵다고 생각한다(특히, UIkit에 의존성이 있는 경우)  
Network작업을 하는 layer를 따로 분리 해서 `UIKit과 독립되게 하는 작업이 필요`해보임.

- 생성시 결국에는 구체타입을 상위 타입에서 생성하여 주입해주어야 하는 데 `생성 마저도 Factory 패턴을 이용하면 개선` 할 수 있을것 같음.

- Protocol의 Extension을 사용하면 코드양을 줄일 순 있지만, default값을 선언하는 것이기 때문에 의도와는 다른방향으로 흘려갈 수 있음.