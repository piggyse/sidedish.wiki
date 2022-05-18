## 문제 인식.
- 역할: ImageNetworkManager는 url로부터 `서버에게 특정한 ImageData`를 요청하고, 이미 있는 `Image라면 Caching 처리`를 하는 역할을 한다.

- 문제점:
    - Cache시에 `URL의 Path를 Key`로 `UIIamge를Value`로 담게 되어있는데 이 때문에 `UIKit을 import` 해야함.
    - UIKit을 import할 경우 Cache가 잘 되었는지 `Test를 할때에도 UIkit을 import`하게 됨.
    - TestCode를 작성할때에는 `최대한 많은 의존성을 줄여야 하고` 특히 UIKit과 같은 View와 관련된 framework는 우리가 예상을 하기 어렵기 때문에 `Test하기 쉽지 않다`.

### 따라서, `UIKit을 분리`해보자.
- 근본적인 원인인 UIImage대신에 `NSData를 Value`로 넣자.

~~~swift
private let cache = NSCache<NSString, NSData>()
~~~

- 성공했을떄 completionhandler로 Data를 넘겨주자.(`UIImage(data:)` 이니셜라이저를 쓰기위함)  
단, `NSDataType에서 Data Type으로 캐스팅` 시켜주어야 하기 때문에 Data(referencing:) 이니셜라이저를 써서 변환 후 넘겨준다.  
### 기록 후 추가로 알게된 사항
`NSData와 Data 타입은 서로 변환이 가능하다!!`    
    
![스크린샷 2022-05-18 오후 6 02 47](https://user-images.githubusercontent.com/80263729/169005737-88bb7123-4f49-4c9b-a154-ab2faeb0cac1.png)


~~~swift
// CheckMemory
if let imageNSData = findImageDataInMemoryCache(from: url) {
    let imageData = Data(referencing: imageNSData)
    return completion(.success(imageData as? T))
}

// CheckDisk
if let imageNSData = findImageInDiskCache(from: url) {
    self.cache.setObject(imageNSData, forKey: url.lastPathComponent as NSString)
    let imageData = Data(referencing: imageNSData)
    return completion(.success(imageData as? T))
}
~~~

### 실제 구현부
받아온 Data를 이용해서 `UIImage를 만든다`.(ViewController or DataSource)  

~~~swift
imageNetworkManager.request(endpoint: EndPointCase.getImage(imagePath: imageURL.path).endpoint) { [weak self] (result: Result<Data?, NetworkError>) in
    guard let self = self else { return }
    switch result {
    case .success(let imageData):
        DispatchQueue.main.async {
            guard let imageData = imageData,
                  let image = UIImage(data: imageData) else { return }
            self.detailScrollView.setRecipe(image: image, at: index)
        }
~~~

### 결론
- Cache 관련 test코드 작성시 `UIkit을 import하지 않아도 된다`.
- 다만 구현부의 `코드가 조금 더 길어졌다`.(UIImage로 변환하는 코드 추가)
   - 하지만 Repository를 재활용함에 따라 case문과 같은 구문이 사라져 `전체적으로는 코드양이 줄었다`.

|before|after|
|------|---|
|![스크린샷 2022-05-17 오후 9 42 04](https://user-images.githubusercontent.com/80263729/168814322-9d5e2a6f-8e54-4a87-a3d2-4c2a11199562.png)|![스크린샷 2022-05-17 오후 9 41 47](https://user-images.githubusercontent.com/80263729/168814330-47415dd3-5e78-4774-8b02-0ec888c7a536.png)|

- UIImage로 변환하는 코드도 중간 레이어로 분리시킬수 있을까? 고민을 해봤지만 `UIKit을 import할 중간 레이어를 마땅히 생각하지 못헀다`.






