
### 고민
URLSession을 이용해서 서버와 통신을 할때 자주 `JSON등의 형식을 Swift에 있는 타입으로 치환` 해야한다.   
우리가 원하는 정보만을 가지고 오기 위해서 Codable을 채택한 Custom Type들로 Decoding을 하는데 `매번 새로운 타입에 따라 함수를 수정하지 않고 조금 더 재사용 가능하게` 만들 수 없을까?  
그렇게 된다면, 매번 새로운 프로젝트에 새로운 타입으로 Decoding하는 함수를 만들 수고를 덜 수 있지 않을까? 🤔

### Key point
- Generic Type 
- Result Type
- Decodable

### 시도
- 어떤 Type이 들어오든지 그 타입을 Decode해야하기 때문에 `GenericType`을 활용.
- 서버에서 오는 데이터를 Decode해야하기때문에 Type에 `Decodable`이 포함되어야함.
- Swift에서 제공해주는 `Result`와 함께 사용한다면 더 가독성있는 에러처리 가능.

```Swift
    func dataTask<T: Decodable>(urlRequest: URLRequest, completion: @escaping((Result<T?, NetworkError>) -> Void)) {
        
        let dataTask = session.dataTask(with: urlRequest) { [weak self] data, response, error in
            guard let self = self else {
                return completion(.failure(.emptySession))
            }
            
            // handling transportError
            if let error = error {
                return completion(.failure(.transportError(error)))
            }
            
            // handling NoDataError
            guard let data = data else {
                return completion(.failure(.emptyData))
            }
            
            // handling ServerError
            guard let statusCode = self.getStatusCode(response: response) else { return }
            guard 200..<300 ~= statusCode else {
                return completion(.failure(.invalidResponse(statusCode: statusCode)))
            }
            
            // handling DecodingError
            do {
                let fetchedData = try JSONDecoder().decode(T.self, from: data) // Data -> T: Decodable
                return completion(.success(fetchedData))
                
            } catch {
                return completion(.failure(.decodingError))
            }
        }
        dataTask.resume()
    }

```

### 느낀점 및 배운점
서버에서 오는 `데이터는 항상 바뀔 수 있고`, 서버에서 오는 데이터가 항상 동일하더라도 막상 `클라이언트들이 필요한 데이터는 달라질 수 있다`.  
이 두가지 상황에 유연하게 대처할 수 있는 방법 중 하나가 될 수 있다고 생각한다.  
단, 네트워크 작업중 발생하는 에러 및 돌발상황은 무수히 많기 떄문에 항상 주의해야한다!
