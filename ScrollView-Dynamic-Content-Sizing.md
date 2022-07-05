### 배경
DetailView로 들어가게 되면 상품의 정보와 함께 `서버의 응답에 따라 유동적으로 여러장의 상품 설명 사진`이 보여진다.

### 고민
- 유동적으로 들어오는 이미지의 갯수에 맞추어서 ScrollView의 ContentSize를 늘릴 수 있을까?
- 이미지가 잘리거나 확대되지않고 적절하게 우리가 원하는 대로 보여주려면 어떻게 해야할까?
- 이미지의 요청은 비동기적으로 실행이 될 것인데 StackView에 순서대로 이미지를 넣어줄 수 있을까?

### Key Point
- StackView
- PlaceHolder View
- ImageView Resizing

### 시도
> 유동적으로 들어오는 이미지의 갯수에 맞추어서 ScrollView의 ContentSize를 늘릴 수 있을까?

**StackView를 중첩해서 Dynamic한 Height를 구현해보자**  

- 여러 StackView를 중첩한 모습.

|![CleanShot 2022-04-27 at 18 20 21](https://user-images.githubusercontent.com/57667738/165486271-71af3188-9d8e-4d44-bc07-3b5e36d7e425.png)|![CleanShot 2022-04-27 at 18 21 05](https://user-images.githubusercontent.com/57667738/165486392-f7227891-7d17-4c63-9d9a-e040c3c088bf.png)
|------|---|

- 사용된 StackView 상세.

  ![스크린샷 2022-04-27 오후 5 07 06](https://user-images.githubusercontent.com/57667738/165483863-b241d05f-f7c1-424e-a3bc-0141c79e9185.png)
  - DetailScrollView
    -  ContentView
       - overViewImageScrollView (메뉴 썸네일 이미지)
       - imagePageControl
       - detailContainerStackView
         - mainInfoView (메뉴명, 메뉴 설명, 가격, 특가 뱃지) - CustomView로 분리
         - subInfoView (적립금, 배송정보, 배송비) - CustomView로 분리
         - countStackView (수량)
         - amountStackView (총 주문금액, 주문하기 버튼)
         - recipeImageStackView (레시피 이미지)

<br>

> 이미지의 요청은 비동기적으로 실행이 될 것인데 StackView에 순서대로 이미지를 넣어줄 수 있을까?

**StackView의 Insert기능을 활용해보자**  
단, Image를 Stack에 Insert할때 그 index값에 값이 없으면 `Out of Range Error`가 발생하므로 PlaceHolder로 사용할 View를 미리 넣어둔다. 

~~~swift   
 func setRecipe(images: [String]) { detailScrollView.addPlaceholderView(count: images.count) }
~~~

<br>

> 이미지가 잘리거나 확대되지않고 적절하게 우리가 원하는 대로 보여주려면 어떻게 해야할까?

**ImageView Resizing을 커스텀하게 구현해서 해결해보자**

|Content모드 미적용|AspectFit|AspectFill|Resizing적용|
|------|------|------|------|
|<img src="https://user-images.githubusercontent.com/80263729/167562660-caa6d910-739a-42ce-b0ce-c79cafa2d3df.png" width="100%" height="400"/>|<img src="https://user-images.githubusercontent.com/80263729/167563665-fe1e5fc4-4568-4911-b3fd-2c5ff7b17198.png" width="100%" height="400"/>|<img src="https://user-images.githubusercontent.com/80263729/167563688-9e11c080-44a2-46de-a7b7-111deec8b1b7.png" width="100%" height="400"/>|<img src="https://user-images.githubusercontent.com/80263729/167564111-86ab55f4-0106-47f1-b868-c81137a04d9e.png" width="100%" height="400"/>|


함수 선언
~~~swift
     //기준으로 잡을 width를 넣어주면 width를 기준으로 조정된 Height를 리턴함.
    func calculateAdjustedHeight(baseWidth: CGFloat) -> CGFloat? {
        guard let imageHeight = self.image?.size.height,
              let imageWidth = self.image?.size.width else { return nil }
        
        let imageRatio = imageHeight / imageWidth         //이미지의 Hight와 Width를 통해 Ratio를 구함.
        let adjustedImageHeight = baseWidth * imageRatio  //input으로 들어온 width와 방금 구한 Ratio를 이용해서 조정된 height값을 구함.
        
        return adjustedImageHeight
    }
~~~
실제 구현부
~~~Swift
    func setRecipe(image: UIImage?, at index: Int) {
        let imageView = UIImageView(image: image)
        
        let baseWidth = self.detailContainerStackView.frame.size.width   //이번 앱에서는 width가 화면을 꽉채우므로 StackView의 width를 기준으로 잡았다.
        guard let adjustedHeight = imageView.calculateAdjustedHeight(baseWidth: baseWidth) else { return }
        imageView.translatesAutoresizingMaskIntoConstraints = false
        imageView.heightAnchor.constraint(equalToConstant: adjustedHeight).isActive = true
        
        self.recipeImageStackView.insertArrangedSubview(imageView, at: index)
    }
~~~
<br>

### 느낀점 및 배운점
- ScrollView안에 너무 많은 StackView가 중첩되다보니 만들면서도 헷갈리는 부분이 많았다.  
ScrollView를 자체 내장하고 있는 CollectionView와 TableView를 왜 권장하는지 알 수 있는 경험이었다.  
CollectionView의 `CompositionLayout`을 이용하면 동일 한 효과를 낼 수 있을 것으로 생각이 된다. 

- ImageHolderView를 미리 만들어 두는 것이 오히려 응답이 올때마다 ImageView를 만들어 넣는것 보다 낫다는 생각이 들었다.  
어짜피 모두 보여주어야할 Image들이라면 미리 placeHolderView를 만들고 insert하는 것이 로직을 더 간단하게 만들고 만약, image들의 요청이 제대로 되지 않았을 경우에는
그 빈자리에 error를 나타낼수 있는 PlaceHolderView를 보여줌으로써 UX도 높일 수 있을 것같다는 생각이 들었다.


