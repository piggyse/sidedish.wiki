## 계기
프로젝트 기간 중 기능구현과 설계를 나름 신경쓴다고 썼지만 시간이 정해져 있기 때문에, 찝찝한 부분들을 그냥 넘길 수밖에 없었다.<br>
프로젝트가 끝난 후 혼자서 다시 되짚어가며 리팩토링을 진행해보고자 한다.<br>
특히, TestCode를 짜지 못했는데, 리팩토링과 동시에 `TestCode를 작성하고 싶었다.`<br>
하지만 그전에 현재 MVC구조랍시고 짜놓은 내 코드와 설계를 `다시 한번 점검하고 리팩토링`을 해본다.

### 현재 Flow
현재 프로젝트의 `전반적인 Flow`를 그려보았다.

<br>

![스크린샷 2022-05-17 오후 4 45 30](https://user-images.githubusercontent.com/80263729/168757596-76aa3eea-1570-4944-aaeb-01ffaafce68f.png)


<br>

처음 설계할 당시의 기본 전제는 ` VC가 커질것 같으면 Custom Class로 분리한다.` 였다.  
따라서, DataSource나 Delegate도 따로 분리해서 CustomClass로 만들었다.
~~~swift
    private var orderingCollectionView = UICollectionView(frame: .zero, collectionViewLayout: UICollectionViewLayout())
    private var collectionViewDataSource = OrderingCollectionViewDataSource()
    private var collectionViewDelegate = OrderingCollectionViewDelegate()
    private var networkManager: NetworkManagable?
~~~


## 문제점
`VC의 너무 많은 역할`<br>
VC가 MVC패턴에서 비대해지는 것은 어쩔수 없다지만, 너무 많은 책임과 역할을 가진것 처럼 보였다.<br>
특히, `Network부분이 눈에 띄였다`
 - request를 해서 Data를 받아옴  

<br>

 - 필요한 Model로 바꾼다.  

<br>

 - Model을 View에 뿌려준다.  

### 고민
`너무 많은 로직을 VC가 가지고 있지는 않는가?` 나눌 수 는 없을까?

### 해결책
`모델을 만드는 로직을 분리해보자!`

- 받아온 데이터를 모델로 바꿔주는 중간 계층을 하나더 만든다.

<br>

## 문제점 

`ImageNetworkManager의 역할`
  
![스크린샷 2022-05-17 오전 10 58 48](https://user-images.githubusercontent.com/80263729/168712883-11181e94-31b0-404e-bf79-1415317db3a8.png)
<br>

현재, ImageNetworkManager는 `Cache처리가 추가된 NetworkManager`라고 할 수 있다.<br>
따라서, Cache Value로 `UIImage`가 들어간다.
### 고민

- `NetworkManager가 UIKit를 Import` 하는 것이 맞을까?<br>

- UIKit을 Import 한다면 `test코드 작성시에 문제가 생기지 않을까?`<br>

- Data를 전달만 해주고 `그리는 것은 View단에서 해야되지 않을까?`

<br>

### 해결책
- UIImage 대신 좀더 `Low한 Level인 Data`타입으로 바꾼다.
- 실제 사용하는 곳에서 `Data를 UIImage`로 바꾼다.

<br>

## 문제점 
`DataSource의 역할`

DataSource는 말그대로 Data의 Source가 있는 곳이고 `View에 그려질 Data를 정하는 곳`이라 생각을 한다.  
현재 DataSource에는 `Menus라는 Dictionary`가 있고 이 값에 따라 Cell에 뭐가 그려질지 정해준다.  
하지만 Menus의 Value에는 `UIImage가 아니라 URL`이 있기 때문에 한번 더 요청을 해야만 한다.
이때, `Network로직을 DataSource안에 넣어야 할까?`

~~~swift
extension OrderingCollectionViewDataSource {
    private func setImage(cell: OrderingCollectionViewCell, by imageURL: String) {
        imageNetworkManager = ImageNetworkManager.shared
        guard let imageNetworkManager = imageNetworkManager as? ImageNetworkManager,
              let imageURL = URL(string: imageURL) else { return }
        imageNetworkManager.request(endpoint: EndPointCase.getImage(imagePath: imageURL.path).endpoint) { (result: Result<UIImage?, NetworkError>) in
            switch result {
            case .success(let image):
                DispatchQueue.main.async {
                    cell.setMenu(image: image)
                }
            case .failure(let failure):
                os_log(.error, "\(failure.localizedDescription)")
            }
        }
    }
}
~~~


<br>

- ImageNetworkManager가 있는 것이 역할에 맞나?

<br>

- VC에서 Model을 넘겨주면 Datasource가 NetworkManger를 이용해 `알아서 요청하도록 하는 편`이 더 맞는 편인가?
- 그렇다면 `DataSource라는 이름대신에 Controller`라는 이름이 더 맞지 않나?
- 만약 Controller의 역할을 하는 것 같다면, `OrderingVC처럼 중간 계층을 사용해서 로직을 분리` 할 수 있나?

### 해결책
- Naming 수정
- data를 Image로 바꾸어 처리하는 중간계층 추가.

### Todo

1. VC 안의 NetworkManager의 로직을 분리하고, VC는 Model을 View에 넘겨주는 역할만 하도록 리팩토링 해보자.

2. Test Coverage를 높여보자! `목표 50%`  

3. Test코드를 작성을 시도함에 따라 `로직을 분리` 하는 것이 `왜 테스트에 도움`이 되는지 알아본다.

- Test Coverage 목표 `20.05.20 성공 🙃`  
<img width="786" alt="스크린샷 2022-05-20 오전 12 42 26" src="https://user-images.githubusercontent.com/80263729/169340209-0098a1fd-c2cf-458c-8b1f-194688bff824.png">



