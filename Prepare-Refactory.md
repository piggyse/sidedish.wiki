## MVC 구조로 리팩토링해보자.

### 계기
프로젝트 기간 중 기능구현과 설계를 나름 신경쓴다고 썼지만 시간이 정해져 있기 때문에, 찝찝한 부분들을 그냥 넘길 수밖에 없었다.<br>
프로젝트가 끝난 후 혼자서 다시 되짚어가며 리팩토링을 진행해보고자 한다.<br>
특히, MVVM구조로 리팩토링을 하여 `TestCode를 작성하고 싶었다.`<br>
하지만 그전에 현재 MVC구조랍시고 짜놓은 내 코드와 설계를 `다시 한번 점검하고 리팩토링`을 해본다.


### 현재 Flow
현재 프로젝트의 `전반적인 Flow`를 그려보았다.

<br>

![스크린샷 2022-05-17 오전 10 47 02](https://user-images.githubusercontent.com/80263729/168711546-dfaa68a4-ff68-487c-88b1-672c82021605.png)

<br>

처음 설계할 당시의 기본 전제는 `View는 최대한 멍청하게, VC가 커질것 같으면 Custom Class로 분리한다.` 였다.  
따라서, DataSource나 Delegate도 따로 분리해서 CustomClass로 만들었다.
~~~swift
    private var orderingCollectionView = UICollectionView(frame: .zero, collectionViewLayout: UICollectionViewLayout())
    private var collectionViewDataSource = OrderingCollectionViewDataSource()
    private var collectionViewDelegate = OrderingCollectionViewDelegate()
    private var networkManager: NetworkManagable?
~~~


### 문제점
1. `VC의 너무 많은 역할`<br>
VC가 MVC패턴에서 비대해지는 것은 어쩔수 없다지만, 너무 많은 책임과 역할을 가진것 처럼 보였다.<br>
특히, `MVC에서 Model부분이 없어진 것`처럼 보였다.

<br>

![스크린샷 2022-05-17 오전 10 55 14](https://user-images.githubusercontent.com/80263729/168712461-115767c9-078b-4009-997a-0132f5860beb.png)

<br>

2. `ImageNetworkManager의 역할`<br>
![스크린샷 2022-05-17 오전 10 58 48](https://user-images.githubusercontent.com/80263729/168712883-11181e94-31b0-404e-bf79-1415317db3a8.png)
<br>

현재, ImageNetworkManager는 `Cache처리가 추가된 NetworkManager`라고 할 수 있다.<br>
따라서, Cache Value로 Image가 들어간다.<br>
- `NetworkManager가 UIKit를 Import` 하는 것이 맞을까?<br>

- UIKit을 Import 한다면 `test코드 작성시에 문제가 생기지 않을까?`<br>

- Data를 전달만 해주고 `그리는 것은 View단에서 해야되지 않을까?`<br>


### 해결책
1. `NetworkManager 분리`

2. `Cache Dictionary Value 타입인 UIImage 대체하기`

### Todo

1. 분리를 시도해보고 다시 Flow 그림을 그려본다.

2. MVVM 구조로 리팩토링을 시도해본다.

3. Test코드를 다시 작성해서 MVC구조와 비교를 해본다.




