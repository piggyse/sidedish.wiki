## 네트워크 로직을 분리해보고자 함.

`VC`가 하고있는 네트워크 로직을 분리하고자 고민한 결과 `Response를 받는 부분`과 `필요한 model로 바꾸어 주는 부분`을 분리 할 수 있을 것이라 생각 진행

<br>

![스크린샷 2022-05-17 오후 5 02 00](https://user-images.githubusercontent.com/80263729/168760825-5818f00b-59b8-452e-8198-bf47ebbd1c59.png)


### 현재 상황
~~~swift
    private func getSideDishInfo() {
        Category.allCases.forEach { category in
            // 데이터 요청 & 필요한 모델로 decode
            networkManager?.request(endpoint: EndPointCase.get(category: category).endpoint) { [weak self] (result: Result<SideDishInfo?, NetworkError>) in
                guard let self = self else { return }
                switch result {
                case .success(let success):
                    guard let menus = success?.body else { return }
                    // View에 Model 전달
                    self.collectionViewDataSource.fetch(menus: menus, category: category)
                    self.setHeaderViewDelegate()
                    
                    // View업데이트
                    DispatchQueue.main.async {
                        guard let sectionIndex = Category.allCases.firstIndex(of: category) else { return }
                        switch category {
                        case .main:
                            self.orderingCollectionView.reloadSections(IndexSet(integer: sectionIndex))
                        case .soup:
                            self.orderingCollectionView.reloadSections(IndexSet(integer: sectionIndex))
                        case .side:
                            self.orderingCollectionView.reloadSections(IndexSet(integer: sectionIndex))
                        }
                    }
                case .failure(let failure):
                    os_log(.error, "\(failure.localizedDescription)")
                }
            }
        }
    }
~~~

<br>

- 네트워크에서 `Response`를 받는다. - NetworkManager

- 성공적이라면 Data를 이용해 `필요한 Model로 바꾼다`. - NetworkManager

- Model을 `View에 뿌려준다`. - VC

### 네트워크 요청과 Decoding된 모델을 만드는 로직을 분리해보자!

받아온 데이터를 모델로 바꿔주는 `중간 계층`을 하나더 만든다.

~~~swift
final class NetworkRepository {
    // 어떤 NetworkManagable를 채탁한 NetworkManager가 어떤 것일지에 따라 request가 달라짐.
    private var networkManager: NetworkManagable?
    
    init(networkManager: NetworkManagable) {
        self.networkManager = networkManager
    }
    // request를 처리하고 성공했다면 Decoding된 데이터를 completionHandler에 담아서 보냄.
    // 어떤 Type이 들어오든 Decoding이 되어야 하므로 Codable을 채택한 Type을 매개변수로 받는다.
    func fetchData<T: Codable>(endpoint: Endpointable, decodeType: T.Type, onCompleted: @escaping(T?) -> Void) {
        networkManager?.request(endpoint: endpoint, completion: { (result: Result<T?, NetworkError>) in
            switch result {
            case .success(let success):
                onCompleted(success)
            case .failure(let error):
                os_log(.error, "\(error.localizedDescription)")
                }
            }
        )
    }
}
~~~

실제 사용시 FetchedData를 이용해 `View를 업데이트만 한다`.
~~~Swift
    private func getSideDishInfo() {
        Category.allCases.forEach { category in
            // 특정 NetworkManager를 Repository에 주입함
            networkRepository = NetworkRepository(networkManager: NetworkManager(session: .shared))

            networkRepository?.fetchData(endpoint: EndPointCase.get(category: category).endpoint,
                                         decodeType: SideDishInfo.self,
                                         onCompleted: { fetchedData in
                // Repository에 요청한 Data에서 필요한 부분으로 로직을 처리함.
                guard let menus = fetchedData?.body else { return }
                
                // View에 model을 넘김
                self.collectionViewDataSource.fetch(menus: menus, category: category)
                self.setHeaderViewDelegate()
                
                //View 업데이트
                DispatchQueue.main.async {
                    guard let sectionIndex = Category.allCases.firstIndex(of: category) else { return }
                    switch category {
                    case .main:
                        self.orderingCollectionView.reloadSections(IndexSet(integer: sectionIndex))
                    case .soup:
                        self.orderingCollectionView.reloadSections(IndexSet(integer: sectionIndex))
                    case .side:
                        self.orderingCollectionView.reloadSections(IndexSet(integer: sectionIndex))
                    }
                }
            }
        )
    }
}
~~~

### Flow 다시 그리기
![스크린샷 2022-05-17 오후 5 37 24](https://user-images.githubusercontent.com/80263729/168768239-c7c58b30-76cb-455e-bedb-9d10f8782422.png)

### 결론 및 생각
- VC 및 역할이 명확 및 간단해 졌다.  
Request를 보내고, Model을 만들고, View를 업데이트하라고 시켜야 했던 VC가 `단순히 Data를 받아서 View 업데이트만 지시`하면 된다.  

- 재사용성이 높아졌다.  
Layer를 나누면 어쩔수 없이 코드가 많아지고 복잡해진다.  
그래서 재사용성은 중요하다고 생각이 드는데, Repository를 `재사용 하지 못한다면 코드와 클래스가 기하급수적으로 늘 수 밖에 없다`.  
NetworkRepository는 `어떤 타입으로 요청을 할지 모른다`.
그저 `주입된` NetworkManager으로 request하고 주어진 타입으로 Decoding해서 VC에게 전달한다.  
따라서, VC에서 NetworkRepository로 값을 넣어서 Fetch만 하면 서버에서 Response를 받을 수 있게 되었고, `구현부에서 필요한 부분은 추출`해서 사용한다.  

- `더 세분화된 테스트`가 가능해졌다.  
기존 코드의 로직을 나누었기때문에, 클래스 별로 더 세분화된 테스트가 가능해졌다.

- `Repository`?  
데이터 출처(로컬 DB인지 API응답인지 등)와 관계 없이 동일 인터페이스로 데이터에 접속할 수 있도록 만드는 것을 Repository 패턴이라고 하는데, 잘 사용한 것인지 모르겠다.  
이 패턴을 사용한 여러 예제를 보면 ViewModel을 사용하는 것을 확인 할 수 있는데, 아마도 MVVM패턴에서 사용이 자주 되는 것 같다.
후에 ViewModel을 추가하게 된다면 `Decoding된 Model을 View에 뿌리기 전 작업까지 분리` 가능 할 것 같다.

