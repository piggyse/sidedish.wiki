### 배경
각 음식마다 Event를 알려주는 Event Badge가 들어 갈 수 있었다.  
이 `Badge의 갯수는 서버에서 오는 값에 따라 결정이 되는데, 정해져 있지 않고, 심지어는 없는 경우`도 있다.

### 고민
- Badge는 터치시 다른 이벤트가 없기 때문에 UILable로 만들기로 결정했다. 하지만, UILable은 UIButton과 다르게 Padding을 줄 수 있는 옵션이 없다고 한다.
`UILable을 사용하면서 Text에 Padding을 줄 수 있는 방법`이 있을까?
- Badge가 들어갈 자리는 한정적인데 어떻게 하면 `갯수에 상관없이 Layout을 깨지 않고 넣을 수 있을까?`

### Key Point
- StackView
- SubClassing UILabel 
### 해결
**UILabel을 Subclassing하여 새로운 Label Class를 만들어 보자**  
새로운 Label Class를 선언후 `intrinsicContentSize`에서 우리가 설정한 padding만큼 Text에 Padding을 넣을 수 있게 해보았다.

~~~ swift
final class PaddingLabel: UILabel {
    private var padding = UIEdgeInsets(top: 0, left: 0, bottom: 0, right: 0)
    
    convenience init(padding: UIEdgeInsets) {
        self.init()
        self.padding = padding
    }
    
    override func drawText(in rect: CGRect) {
        super.drawText(in: rect.inset(by: padding))
    }
    
    override var intrinsicContentSize: CGSize {
        var contentSize = super.intrinsicContentSize
        contentSize.height += padding.top + padding.bottom
        contentSize.width += padding.left + padding.right
        return contentSize
    }
}

~~~

**StackView를 이용 Badge의 크기를 조절해보자**  
여기서 핵심은 `adjustsFontSizeToFitWidth` 와 `minimumScaleFactor`이다.  
adjustsFontSizeToFitWidth를 이용하면 Text가 Lable의 경계를 초과하는 경우 FontSize를 줄여준다.  
단, minimumScaleFactor로 우리가 설정한 만큼 줄여주기 때문에 minimumScaleFactor의 설정도 필수이다.  
~~~swift
private extension UILabel {
    static func makeBadge(title: String, backgroundColor: UIColor) -> UILabel {
        let label = PaddingLabel(padding: UIEdgeInsets(top: 4, left: 16, bottom: 4, right: 16))
        label.text = title
        label.font = .boldSystemFont(ofSize: 14)
        label.adjustsFontSizeToFitWidth = true
        label.minimumScaleFactor = 0.5           //Font가 줄여질 수 있는 Size
        label.textAlignment = .center
        label.textColor = .white
        label.backgroundColor = backgroundColor
        label.layer.cornerRadius = 13
        label.layer.masksToBounds = true
        return label
    }
}
~~~

