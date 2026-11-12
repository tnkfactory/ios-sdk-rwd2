# 신규 오퍼월 UI 커스터마이징 가이드 (iOS)

새로운 보상형 SDK는 사용자에게 적절한 광고를 보다 효과적으로 제공하기 위하여 기본 광고 목록외에 추가로 다양한 큐레이션 UI 를 제공합니다. 큐레이션은 사용자가 참여 중인 멀티리워드 광고, 새로 등록된 광고, 운영자 추천 광고 등을 페이징 방식, 횡스크롤 방식 등으로 기본 광고 목록과 구별되는 방식으로 제공함으로써 사용자의 주목도를 높일 수 있습니다.

또한 여러 종류의 큐레이션 UI 를 쉽게 커스터마이징 할 수 있는 다수의 View 와 Layout 들이 만들어져 있으며, 개발사가 원할 경우 완전히 다른 형태의 UI 도 구현될 수 있도록 기능을 제공하고 있습니다.

새로운 SDK를 적용하기 위한 개발 가이드는 여기를 참고하세요. &rightarrow; [SDK 적용 가이드](./iOS_Guide.md)

#### 일반 광고 UI 예시
![offerwall_ui_app2](./img/offerwall_ui_app2.jpg)

#### 구매형 광고 UI 예시
![offerwall_ui_cps2](./img/offerwall_ui_cps2.jpg)

## 목차
- [포인트 아이콘 변경](#포인트-아이콘-변경)
1. [기본 광고 목록](#1-기본-광고-목록)
   * [DefaultAdListItemView](#DefaultAdListItemView)
   * [AdListItemViewLayout](#AdListItemViewLayout)
   * [레이아웃 등록하기](#레이아웃-등록하기)
   * [RightIconAdListItemView, FeedAdListItemView](#righticonadlistitemview-feedadlistitemview)
   * [횡 스크롤 설정하기](#횡-스크롤-설정하기)
   * [큐레이션 Layout 설정](#큐레이션-Layout-설정)
 2. [구매형 광고 목록](#2-구매형-광고-목록)
    * [CpsBoxItemView](#CpsBoxItemView)
 3. [TnkStyles 및 기타 UI](#3-tnkstyles-및-기타-ui-설정)
    * [TnkStyles](#TnkStyles)
    * [TnkLayout](#TnkLayout)
    * [Menu 와 Filter](#Menu-와-Filter)
    * [AlertControl](#AlertControl)
    * [LoadingIndicator](#LoadingIndicator)
 4. [새로운 Layout 구현하기](#4-새로운-Layout-구현하기)

## 포인트 아이콘 변경

OfferWall 화면 진입전 아래 예시 코드와 같이 UIImage로 이미지 변경이 가능합니다.
 - AppDelegate(or SceneDeleagte)에서 앱 실행시 1회만 호출드리는 것을 권장합니다.
 - 앱 아이콘 Size는 16 x 16으로 기본 설정되어 있으며 해당 사이즈를 사용하시는 것을 권장합니다.

```swift
//아이콘 처리 영역 - 별도의 포인트 아이콘을 UIImage로 대입해주세요.
TnkStyles.shared.adListItem.pointIconImage.imageNormal = UIImage(systemName: "star")
TnkStyles.shared.adListItem.pointIconImage.imageDisabled = UIImage(systemName: "star")
TnkStyles.shared.adListItem.pointIconImage.imageHighlighted = UIImage(systemName: "star.fill")
```

 
## 1. 기본 광고 목록

광고 목록 표시를 위하여 AdListItemView 와 AdListItemViewLayout 이 사용됩니다. AdListItemView는 하나의 광고 아이템이 표시되는 View 이며 내부에 아이콘 이미지, 타이틀 , 포인트 등의 구성 요소들이 배치되어 있습니다. 

AdListItemViewLayout 은 AdListItemView 내의 구성요소들의 크기, 색상, 폰트, 간격 등을 정의하고 있으며 추가로 해당 광고 아이템이 표시되는 섹션(또는 큐레이션)의 컬럼 수, 스크롤 방식, 헤더, 푸터 등의 추가적인 요소를 표현하기 위한 설정 값을 제공하고 있습니다.

### DefaultAdListItemView

아래의 이미지와 같은 형태의 배치를 가지고 있으며 기본 광고 목록을 표시하기 위하여 사용됩니다. 

![default_adlistitemview](./img/default_adlistitemview.jpg)

iconImage 와 pointIconImage 는 UIImageView 가 사용되며 아래와 같은 속성을 가지고 있습니다. 추가로 AdListItemView 가 피드형태로 표시되는 경우에는 feedImage 추가로 사용됩니다.

##### ImageAttribute

```swift
class ImageAttribute  {
    var width:CGFloat = 10                 // 이미지의 가로 크기
    var height:CGFloat = 10                // 이미지의 새로 크기
    var backgroundColor:UIColor = .clear   // 이미지의 배경색
    var cornerRadius:CGFloat = 0           // 이미지의 코너 라운드 처리를 위한 반지름 값
    var strokeColor:UIColor = .clear       // 이미지의 테두리 색상
    var strokeWidth:CGFloat = 0            // 이미지의 테두리 두께
    var interSpace:CGFloat = 0             // 위에 있는 구성 요소와의 간격
    var leadingSpace:CGFloat = 0           // 앞에 있는 구성 요소와의 간격
    var imageNormal:UIImage? = nil         // 표시할 이미지
    var imageHighlighted:UIImage? = nil    // highlighted 상태에서 표시할 이미지
    var imageDisabled:UIImage? = nil       // disabled 상태에서 표시할 이미지
}
```

titleLabel, descLabel, descPointLabel, pointAmountLabel, pointUnitLabel 은 UILabel 이 사용되며 아래와 같은 속성을 가지고 있습니다. 참고로 descPointLabel 은 descLabel 과 같은 UILabel 객체를 사용하며 2배 이벤트를 진행할 때 원래 지급 포인트를 표시하기 위하여 사용되는 속성입니다.

##### LabelAttribute

```swift
class LabelAttribute {
    var width:CGFloat = -2          // 라벨의 너비, 음수로 지정하면 text 에 맞춰진다.
    var height:CGFloat = 10                            // 라벨의 높이
    var font:UIFont = TnkFonts.shared.fontManager.getFont(ofSize: 14) // 라벨의 text 에 사용되는 폰트
    var color:UIColor = .clear                         // 라벨의 text 에 사용되는 색상
    var backgroundColor:UIColor = .clear               // 라벨의 배경색
    var cornerRadius:CGFloat = 0                       // 라벨의 코너 라운드 처리를 위한 반지름 값
    var strokeColor:UIColor = .clear                   // 라벨의 테두리 색상
    var strokeWidth:CGFloat = 0                        // 라벨의 테두리 두께
    var interSpace:CGFloat = 0                         // 위에 있는 구성 요소와의 간격
    var leadingSpace:CGFloat = 0                       // 앞에 있는 구성 요소와의 간격
    var numberOfLines:Int = 1                          // 라벨의 numberOfLines 값
    var lineBreakMode:NSLineBreakMode = .byTruncatingTail  // 라벨의 lineBreakMode 값
    var text:String = ""                               // 라벨 문구 초기값
    var textAlignment:NSTextAlignment = .natural       // 라벨 정렬 초기값
}
```

### AdListItemViewLayout

AdListItemViewLayout 은 앞서 설명한 구성요소(iconImage, titleLabel, descLabel 등)들의 속성값을 정의하는 것 외에 아래와 같은 값들을 정의합니다. (아래에 나열된 항목 외에도 구매형 광고를 위한 속성과 표시되는 광고 아이템의 스크롤 방향, 섹션 헤더와 푸터 등에 대한 설정 값이 존재합니다. 이 부분은 나중에 설명드리겠습니다.)

```swift
class AdListItemViewLayout  {
    
    // 섹션 영역의 Inset
    var sectionInset:UIEdgeInsets = UIEdgeInsets(top: 0, left: 10, bottom: 0, right: 10)

    var useIconImage:Bool = true       // AdListItemView 에서 iconImage 가 사용되면 true 로 설정
    var useFeedImage:Bool = false      // AdListItemView 에서 feedImage 가 사용되면 true 로 설정

    var itemCornerRadius:CGFloat = 0       // AdListItemView 의 코너 라운드 처리
    var itemStrokeColor:UIColor = .clear   // AdListItemView 의 테두리 색상
    var itemStrokeWidth:CGFloat = 0        // AdListItemView 의 테두리 두께
    
    var itemBackgroundColor:UIColor = TnkColor.MAIN_BACKGROUND_COLOR   // AdListItemView 의 배경색 (라이트 #FFFFFF / 다크 #151515)
    var itemHighlightedColor:UIColor = TnkColor.semantic(argb1: 0xa0f8f8f8, argb2: 0xff252525)   // AdListItemView 가 눌렸을 때의 배경색
    
    // AdListItemView 내부의 Inset 값
    var itemInset:UIEdgeInsets = UIEdgeInsets(top: 6, left: 10, bottom: 7, right: 10)
    var lineSpace:CGFloat = 0      // AdListItemView 들의 위아래 사이 간격
    var itemSpace:CGFloat = 0      // AdListItemView 들의 좌우 사이 간격

    var pointUnitVisible:Bool = true  // pointUnitLabel 을 보여줄지 여부 설정
    var pointAmountDisabledColor:UIColor = TnkColor.argb(0xff969696) // 적립완료 등 참여 불가인 경우 표시문구 색상
    var pointAmountConfirmColor:UIColor = TnkColor.PRIMARY_COLOR // 설치확인 문구 색상 (라이트 #4572EF / 다크 #77A5FF)

    // 구분선(divider)
    var dividerHeight:CGFloat = 1	                     // 구분선 두께
    var dividerColor:UIColor = TnkColor.semantic(argb1: 0xfff2f2f2, argb2: 0xff353535) // 구분선 색상
    var dividerLeadingSpace:CGFloat = 10 + 72 + 12       // 구분선 앞의 여백 (itemInset.left + 아이콘 크기 + 아이콘 leadingSpace)
    var dividerTrailingSpace:CGFloat = 10                // 구분선 뒤의 여백 (itemInset.right)
    var dividerHiddenAtLastItem:Bool = true              // 맨 밑에 있는 아이템의 divider 는 숨기기
}
```
### 레이아웃 등록하기

필요한 AdListItemView 와 AdListItemViewLayout 이 만들어 졌다면 이를 어떤 큐레이션에 사용할지 등록해야 합니다. 이를 위하여 TnkLayout 을 사용합니다. 아래에는 기본 광고 목록에 DefaultAdListItemView 와 AdListItemViewLayout 을 연결하는 예시입니다.

```swift
// TnkLayout 메소드
// func registerItemViewLayout(type:LayoutType, viewClass: AnyClass, viewLayout:AdListItemViewLayout)

// 사용예시
TnkLayout.shared.registerItemViewLayout(type: .normal, 
                                        viewClass: DefaultAdListItemView.self, 
                                        viewLayout: AdListItemViewLayout())
```
LayoutType 은 일반 광고 목록이나 큐레이션 등의 종류를 정의하고 있습니다. [LayoutType 보기](./Layout_Type.md)

지금까지 설명한 것을 바탕으로 기본 목록의 UI 구성을 변경해보겠습니다. 아래의 예시에서는 기본 광고 목록을 표시하기 위하여 SDK 가 제공하는 DefaultAdListItemView 를 사용하였으며 여기에 아이콘 이미지의 크기와 모서리, 테두리 설정을 변경하고 타이틀의 폰트 크기와 색상 등을 변경하였습니다.

```swift
@IBAction
func onClickOfferwall() {
     
    let viewLayout = AdListItemViewLayout()
        
    // iconImage 의 크기 변경, 라운드 없이 각지게 표시, 테두리 검은색으로 2 pixel
    viewLayout.iconImage.width = 80
    viewLayout.iconImage.height = 80
    viewLayout.iconImage.cornerRadius = 0
    viewLayout.iconImage.strokeWidth = 2
    viewLayout.iconImage.strokeColor = .black
        
    // titleLabel 의 폰트 크기, 색상 변경
    viewLayout.titleLabel.font = UIFont.systemFont(ofSize: 17) // 기본값 14
    viewLayout.titleLabel.color = .orange
        
    // 포인트 명칭 숨기기
    viewLayout.pointUnitVisible = false
        
    // descLabel 안쪽으로 더 밀어넣기 (기본값 12)
    viewLayout.descLabel.leadingSpace = 15
        
    // divider 두께 변경 및 양쪽 여백 없애기
    viewLayout.dividerHeight = 2
    viewLayout.dividerLeadingSpace = 0 // sectionInset.left 가 10 이라 앞에 여백은 남음
    viewLayout.dividerTrailingSpace = 0
        
    // Layout 등록
    TnkLayout.shared.registerItemViewLayout(type: .normal, 
                                            viewClass: DefaultAdListItemView.self, 
                                            viewLayout: viewLayout)
             
    showOfferwall()
        
}
```

![offerwall_ui_test1](./img/offerwall_ui_test1.jpg)

### RightIconAdListItemView, FeedAdListItemView

SDK 제공하는 AdListItemView 의 구현 클래스에는 앞서 설명한 DefaultAdListItemView 외에도 추가로 RightIconAdListItemView 와 FeedAdListItemView 가 있습니다. RightIconAdListItemView 는 아이콘이 오른쪽에 배치되는 형태의 View 이며 FeedAdListItemView 는 피드 형태로 표시하기위한 View 입니다. 각각은 아래와 같은 배치를 가지고 있습니다.

![more_adlistItemview](./img/more_adlistItemview.jpg)

RightIconAdListItemView 를 기본 광고 목록으로 지정하는 예시와 FeedAdListItemView 를 기본 광고 목록으로 지정하는 예시 코드를 참고하세요.

```swift
@IBAction
func onClickOfferwall1() {
    
    let viewLayout = AdListItemViewLayout()

    viewLayout.sectionInset = UIEdgeInsets(top: 0, left: 10, bottom: 0, right: 10)
    viewLayout.itemInset = UIEdgeInsets(top: 6, left: 10, bottom: 7, right: 10)
    viewLayout.dividerLeadingSpace = 10
    viewLayout.dividerTrailingSpace = 10
    
    // RightIconAdListItemView 를 기본 광고 목록으로 설정
    TnkLayout.shared.registerItemViewLayout(type: .normal, viewClass: RightIconAdListItemView.self, 
                                            viewLayout: viewLayout)
     
    showOfferwall()        
}

@IBAction
func onClickOfferwall2() {
    // FeedAdListItemView 를 기본 광고 목록으로 설정
    TnkLayout.shared.registerItemViewLayout(type: .normal, viewClass: FeedAdListItemView.self, 
                                            viewLayout: FeedAdItemLargeViewLayout())

    showOfferwall()
}
```

### 횡 스크롤 설정하기

목록의 스크롤 방향을 가로 방향으로 하고 싶은 경우 AdListItemViewLayout 클래스를 상속받아 itemColumns() 함수를 override 합니다. 그리고 orthogonalScrolling 값과 itemDirection 값을 아래와 예시와 같이 설정합니다. 

itemColumns() 함수는 길이가 2인 Int 배열을 반환하는데 첫번째 값으로 표시할 컬럼 수를 반환합니다. 횡스크롤인 경우에는 Row 수를 의미합니다. 두번째 값은 페이징 처리에서 사용되는 값이며 페이징이 아닌 경우에는 0으로 설정하면 됩니다. itemColumns() 함수의 파라메터로 numberOfItems 값이 전달되는 데 이 값은 표시되는 광고 갯수이므로 이 갯수에 따라서 컬럼 수를 조절하여 반환하실 수 있습니다.

```swift
class FeedAdItemScrollViewLayout: AdListItemViewLayout {
    
    override public init() {
        super.init()
        
        itemDirection = 1  // 아이템 배치 순서를 위에서 아래 방향으로 설정
        
        orthogonalScrolling = .continuous // .paging 또는 .groupPaging 설정 가능
        
        // ...
   }

    override public func itemColumns(_ parentSize:CGSize, numberOfItems:Int) -> [Int] {
        if numberOfItems > 3 {
            return [2,0]    // 광고 갯수가 4개 이상인 경우는 2줄로 표시
        }
        else {
            return [1,0]   // 광고 갯수가 3개 이하인 경우는 1줄로 표시
        }
    }
}
```

아래는 SDK 가 제공하는 FeedAdListItemView 와 FeedAdItemScrollViewLayout 을 사용하여 기본목록을 횡스크롤 피드형태로 표시하는 Layout 설정 예시입니다.

```swift
let viewLayout = FeedAdItemScrollViewLayout()

viewLayout.sectionHeaderViewClass = nil // 섹션 헤더 표시하지 않기
viewLayout.sectionFooterViewClass = nil // 섹션 푸터 표시하지 않기

TnkLayout.shared.registerItemViewLayout(type: .normal, viewClass: FeedAdListItemView.self, viewLayout: viewLayout)
```

![offerall_ui_test2](./img/offerwall_ui_test2.jpg)

접는 iPhone 이나 가로 iPhone 에서 가로 목록을 화면 끝까지 펼치려면 아래 [TnkLayout](#TnkLayout) 의 '목록을 화면 끝까지 표시하기' 를 참고하세요.

### 큐레이션 Layout 설정

큐레이션의 Layout 설정은 기본 광고 목록의 Layout 설정과 동일합니다. TnkLayout 의 registerItemViewLayout 의 첫번째 파라메터(type)로 설정하고 싶은 큐레이션의 LayoutType 을 지정하면 됩니다. [LayoutType 보기](./Layout_Type.md)

아래의 예시는 신규 광고 큐레이션을 RightIconAdListItemView 를 사용하여 페이징으로 표시하도록 설정하는 예시입니다.

```swift
TnkLayout.shared.registerItemViewLayout(type: .newapps, viewClass: RightIconAdListItemView.self, 
                                        viewLayout: RoundAdItemPageViewLayout())
```

SDK 가 제공하는 AdListItemView 와 AdListItemViewLayout 클래스의 전체 목록과 기본 설정값은 여기를 참고하세요. &rightarrow; [Laytout 클래스 목록](./Layout_Classes.md)

## 2. 구매형 광고 목록

### CpsBoxItemView

구매형 광고 목록을 위하여 CpsBoxItemView 가 기본적으로 사용됩니다. CpsBoxItemView 는 아래와 같은 배치를 가지고 있으며 productPriceLabel, discountRateLabel, favoriteButton 의 추가적인 구성요소를 가지고 있습니다.

![cps_adlistitemview](./img/cps_adlistitemview.jpg)

productPriceLabel 과 discountRateLabel 은 UILabel 이 사용되며 [LabelAttribute](#LabelAttribute) 속성을 가지고 있습니다. favoriteButton 은 UIButton 이 사용되며 ButtonAttribute 속성을 가지고 있습니다.

##### ButtonAttribute

```swift
class ButtonAttribute {
    var width:CGFloat = 10             // 버튼의 너비
    var height:CGFloat = 10            // 버튼의 높이
    var font:UIFont = TnkFonts.shared.fontManager.getFont(ofSize: 15) // 버튼 title 에 사용되는 폰트
    var colorNormal:UIColor = .blue                // 버튼 title 에 사용되는 색상
    var colorHighlighted:UIColor = .black          // highlighted 상태에서의 title 색상
    var colorSelected:UIColor = .black             // selected 상태에서의 title 색상
    var cornerRadius:CGFloat = 0                   // 버튼의 코너 라운드 처리를 위한 반지름 값
    var strokeColor:UIColor = .clear               // 버튼의 테두리 색상
    var strokeWidth:CGFloat = 0                    // 버튼의 테두리 두께
    var interSpace:CGFloat = 0                     // 위에 있는 구성 요소와의 간격
    var leadingSpace:CGFloat = 0                   // 앞에 있는 구성 요소와의 간격
    var backgroundNormal:Any? = nil                // 배경색 또는 배경 이미지
    var backgroundHighlighted:Any? = nil           // highlighted 상태에서의 배경색 또는 이미지
    var backgroundSelected:Any? = nil              // selected 상태애서의 배경색 또는 이미지
    var backgroundDisable:Any? = nil               // disabled 상태에서의 배경색 또는 이미지
    var inset:UIEdgeInsets = UIEdgeInsets.zero     // 버튼 내부 inset
    var iconImage:UIImage? = nil                   // 버튼 아이콘
    var strokeColorSelected:UIColor = .clear       // selected 상태에서의 테두리 색상 (메뉴 버튼에만 적용)
    var strokeWidthSelected:CGFloat = 0            // selected 상태에서의 테두리 두께 (메뉴 버튼에만 적용)
    var fontSelected:UIFont? = nil                 // selected 상태에서의 title 폰트 (메뉴 버튼에만 적용)
}
```

구매형 광고 목록의 Layout 설정은 앞서 설명드린 일반광고의 Layout 설정과 동일합니다. TnkLayout 의 registerItemViewLayout 의 첫번째 파라메터로 구매형 기본 목록 (.cpslist) 이나 구매형 큐레이션의 LayoutType 을 지정하면 됩니다. [LayoutType 보기](./Layout_Type.md)

SDK 가 기본적으로 제공하는 구매형 광고 표시용 AdListItemView 의 구현 클래스에는 CpsBoxItemView, CpsListItemView, CpsFeedItemView 가 있으며 이를 사용하는 AdListItemViewLayout 역시 다수 제공하고 있습니다. 전체 클래스 목록과 기본 설정값은 여기를 참고하세요. &rightarrow; [Laytout 클래스 목록](./Layout_Classes.md)

## 3. TnkStyles 및 기타 UI 설정

### TnkStyles

앞서 설명드린 AdListItemViewLayout 의 속성 값을 변경함으로써 원하는 형태의 UI 를 설정할 수 있습니다. 하지만 전체적으로 타이틀 색상이나 폰트를 변경하고자 한다면 모든 큐레이션에 설정된 Layout 을 다 수정해야하는 번거로움이 있습니다. 
이를 위하여 일괄적으로 UI 스타일을 변경할 수 있도록 TnkStyles 클래스를 제공합니다.

TnkStyles 에서 제공하는 스타일 설정 값은 아래와 같으며 AdListItemViewLayout 에서 사용되는 속성값과 의미는 일치합니다. 스타일 변경은 Layout 을 설정하기 이전에 선행되어야 합니다.

- titleLabel:LabelAttribute
- descLabel:LabelAttribute
- pointAmountLabel:LabelAttribute
- pointUnitLabel:LabelAttribute
- pointIconImage:ImageAttribute
- pointUnitVisible:Bool
- pointAmountDisabledColor:UIColor
- pointAmountConfirmColor:UIColor
- favoriteButton:ButtonAttribute
- productPriceLabel:LabelAttribute
- discountRateLabel:LabelAttribute
 
아래는 전체적으로 title 색상을 변경하는 예시 코드입니다.

```swift
TnkStyles.shared.adListItem.titleLabel.color = .red
```

#### 재화 아이콘 변경 예시

포인트 아이콘 감춤
```swift
TnkStyles.shared.adListItem.pointIconImage.imageNormal = nil
TnkStyles.shared.adListItem.pointIconImage.imageHighlighted = nil
TnkStyles.shared.adListItem.pointIconImage.imageDisabled = nil
```
포인트 아이콘 변경
```swift
TnkStyles.shared.adListItem.pointIconImage.imageNormal = UIImage(named: "이미지 명")
TnkStyles.shared.adListItem.pointIconImage.imageHighlighted = UIImage(named: "이미지 명")
TnkStyles.shared.adListItem.pointIconImage.imageDisabled = UIImage(named: "이미지 명")
```

### TnkLayout

TnkLayout 은 앞서 설명드린바와 같이 layout 설정을 위한 registerItemViewLayout() 함수를 제공합니다. 추가로 아래와 같은 설정 기능을 제공합니다.

- leftBarButtonItem : AdOfferwallViewController 를 UINavigationController 와 함께 사용할 때 왼쪽의 BarButton 을 지정합니다. .none, .close, .help, .helpWithBadge, .info, .back 의 값을 가질 수 있습니다. (기본값 .close)
- rightBarButtonItem : 오른쪽의 BarButton 을 지정합니다. (기본값 .none)
- closeBarButtonImage : BarButton 이 닫기일 때 사용할 UIImage 를 지정합니다. (기본값 nil)
- closeBarButtonTitle: BarButton 이 닫기일 때 사용할 String 을 지정합니다. (기본값 '닫기')
- helpBarButtonNormalImage : BarButton 이 help 일 때 사용할 UIImage 를 지정합니다.
- helpBarButtonBadgeImage: help 버튼에 badge 표시를 할 때 사용할 UIImage 를 지정합니다.
- helpBarButtonTitle: help 버튼에 표시할 String 지정합니다. (기본값 '문의하기')
- menuPinToVisibleBounds : 상단의 메뉴와 필터의 스크롤 고정여부를 지정합니다. .all, .menu, .filter, .none 의 값을 가질 수 있습니다. (기본값 .none) 메뉴 영역에 추천 영역(.recommend)이 포함된 기본 구성에서는 설정값과 관계없이 .none 으로 동작합니다.
- 앱바 불투명 스타일(navigationBarStyle, navigationBarBackgroundColor)은 TnkLayout 이 아니라 TnkStyles 로 지정합니다. 아래 '앱바 불투명 스타일' 을 참고하세요.
- listViewEdgeToEdge : 오퍼월 목록을 화면 좌우 끝까지 깔지 지정합니다. (기본값 false) 5.992 부터 사용할 수 있습니다. 자세한 내용은 아래 '목록을 화면 끝까지 표시하기' 를 참고하세요.
- listViewTopMargin : 광고 목록 상단의 여백 높이를 지정합니다. (기본값 8)
- listViewBottomMargin : 광고 목록 하단의 여백 높이를 지정합니다. (기본값 16)
- listViewMaxWidth, listViewMinWidth : 5.97 부터 사용하지 않습니다(deprecated). 값을 지정하는 코드는 경고만 표시되고 그대로 빌드되지만 화면에는 영향이 없습니다.
  - 5.97 부터 오퍼월 목록, 광고 상세, 마이메뉴, 검색, 포인트 스토어 등 SDK 화면은 폭 상한 없이 화면 전체 폭을 사용합니다. 노치가 있는 iPhone 의 가로 화면에서는 좌우 safe area 안쪽 폭을 사용합니다. 폴더블 기기를 접거나 펼칠 때, 기기를 회전할 때, iPad 에서 창 크기가 바뀔 때에는 바뀐 폭에 맞춰 화면이 다시 표시됩니다.
  - 5.96 이하에서는 listViewMaxWidth(기본값 440) 가 광고 상세, 마이메뉴, 검색, 포인트 스토어 화면의 최대 너비로 적용되어 태블릿이나 가로 화면에서 가운데 정렬된 좁은 폭으로 표시되었습니다. 오퍼월 목록(AdOfferwallView, AdOfferwallViewController)에는 5.95 이하에서만 적용되었습니다.
  - 오퍼월의 폭을 제한하고 싶다면 오퍼월을 담는 뷰(컨테이너)의 폭을 앱에서 제한하세요. SDK 가 직접 띄우는 광고 상세, 마이메뉴, 검색, 포인트 스토어 화면의 폭은 지정할 수 없습니다.
- 광고 목록의 배경색은 TnkLayout 이 아니라 TnkStyles.shared.adListItem.listViewBackgroundColor 로 지정합니다. (기본값 TnkColor.MAIN_BACKGROUND_COLOR, 라이트 모드에서 흰색)
- listViewTopButtonImage : 광고 목록 하단에 상단으로 스크롤시키는 버튼(TopButton)이 나타납니다. 이 버튼의 이미지를 설정합니다. nil 로 설정하면 버튼은 나타나지 않습니다.
- listViewTopButtonSize : TopButton 의 크기(CGSize)를 지정합니다. 기본값 CGSize(width: 50, height: 50)

#### 앱바 불투명 스타일

iOS 26 이상에서는 시스템이 앱바와 앱바 버튼(예: '닫기')을 반투명한 리퀴드 글라스 모양으로 그립니다. 5.992 부터 SDK 는 기본으로 앱바를 단색의 불투명한 배경으로, 버튼을 배경 없는 글자나 이미지로 표시합니다. 5.991 까지처럼 투명한 앱바를 쓰려면 오퍼월을 띄우기 전에 TnkStyles.navigationBarStyle 을 .transparent 로 지정합니다.

- navigationBarStyle : 앱바의 스타일을 지정합니다. .transparent, .opaque 의 값을 가질 수 있습니다. (기본값 .opaque)
- navigationBarBackgroundColor : navigationBarStyle 이 .opaque 일 때 앱바의 배경색(UIColor?)을 지정합니다. (기본값 nil, 광고 목록 배경색과 같은 색을 사용하며 라이트/다크 모드에 맞춰 바뀝니다)
- TnkStyles 의 다른 값(광고 목록 배경색 등)보다 먼저 지정해도 됩니다.

- 앱바 배경이 단색으로 채워지고 하단 구분선(그림자)이 없어집니다.
- iOS 26 이상에서는 앱바 버튼과, 오퍼월에서 이동하는 화면(광고 상세 등)의 뒤로가기 버튼에서 글라스 배경이 제거됩니다. 버튼의 글자·이미지는 기존과 같습니다.
- iOS 15 ~ 25 에서도 같은 불투명 앱바로 표시됩니다.
- 상세 화면 등의 뒤로가기 버튼을 글라스 없는 버튼으로 바꾸기 때문에, 화면 왼쪽 끝에서 밀어 돌아갈 때 화면이 손가락을 따라오지 않습니다(돌아가기 동작은 같습니다).
- .transparent 로 지정하면 5.991 까지와 같은 투명 앱바로 표시됩니다. iOS 26 이상에서는 앱바 버튼이 리퀴드 글라스로 그려집니다.
- 앱바의 제목과 버튼 글자색은 테마(라이트/다크)에 따라 정해지고, navigationBarBackgroundColor 에 맞춰 바뀌지 않습니다. 밝은 고정색을 지정하면 다크 모드에서 흰 글자가 잘 보이지 않으니, 라이트/다크에 따라 바뀌는 색을 지정하거나 밝은 색은 라이트 테마(TnkStyles.offerwallTheme = .light)에서만 사용하세요.

```swift
// 기본값은 .opaque 입니다. 5.991 까지의 투명 앱바를 쓰려면 오퍼월을 띄우기 전에 지정합니다.
TnkStyles.navigationBarStyle = .transparent

// (선택) 앱바 배경색 지정. 지정하지 않으면 광고 목록 배경색과 같은 색을 사용합니다.
TnkStyles.navigationBarBackgroundColor = UIColor.systemBackground

// (선택) 라이트/다크에 따라 다른 색을 쓰려면 동적 색을 지정합니다.
TnkStyles.navigationBarBackgroundColor = UIColor { trait in
    trait.userInterfaceStyle == .dark ? UIColor(red: 0.16, green: 0.12, blue: 0.08, alpha: 1)
                                      : UIColor(red: 1.0, green: 0.95, blue: 0.88, alpha: 1)
}
```

Objective-C 에서도 같은 이름으로 사용할 수 있습니다.

```objc
TnkStyles.navigationBarStyle = NavigationBarStyleTransparent;
```

TnkLayout.shared.navigationBarStyle, TnkLayout.shared.navigationBarBackgroundColor 로 지정해도 같은 값이 적용됩니다. 다만 TnkLayout 은 처음 사용하는 시점의 TnkStyles 값으로 화면 구성을 만들기 때문에, TnkStyles 로 광고 목록 배경색 등을 바꾸기 전에 TnkLayout 을 사용하면 바꾼 색이 일부 영역(메뉴·필터 영역 등)에 적용되지 않습니다. TnkStyles 로 지정하는 것을 권장합니다.

#### 목록을 화면 끝까지 표시하기

접는 iPhone 이나 가로로 돌린 iPhone 처럼 화면 좌우에 safe area 가 있는 경우, 기본 설정에서는 오퍼월 목록 전체가 safe area 안에 표시되어 가로로 넘기는 목록도 safe area 경계에서 잘립니다. App Store 처럼 가로 목록을 화면 끝까지 펼치려면 오퍼월을 만들기 전에 listViewEdgeToEdge 를 true 로 지정합니다. 5.992 부터 사용할 수 있습니다.

- 가로로 넘기는 목록과 상단 '오늘의 추천' 목록이 화면 끝까지 표시됩니다. 첫 카드는 safe area 안쪽에서 시작하고, 끝까지 넘기면 마지막 카드 뒤에 safe area 만큼 여백이 남습니다.
- 섹션 배경과 메뉴 영역의 배경도 화면 끝까지 표시됩니다.
- 세로 목록, 섹션 제목, 메뉴와 필터 버튼, 맨 위로 버튼 등 누르거나 읽는 내용은 safe area 안에 표시됩니다.
- 좌우 safe area 가 없는 화면(세로 iPhone, iPad)에서는 지정하지 않았을 때와 같습니다.
- AdOfferwallView 를 직접 화면에 추가하는 경우, AdOfferwallView 의 좌우를 safe area 가 아니라 화면 좌우 끝(view.leadingAnchor, view.trailingAnchor)에 맞춰야 효과가 있습니다. AdOfferwallViewController 를 사용하는 경우에는 이미 화면 끝에 맞춰져 있어 listViewEdgeToEdge 만 지정하면 됩니다.

```swift
// 오퍼월을 만들기 전에 지정합니다.
TnkLayout.shared.listViewEdgeToEdge = true

let offerwallView = AdOfferwallView(frame: view.frame, viewController: self)
view.addSubview(offerwallView)
offerwallView.translatesAutoresizingMaskIntoConstraints = false
NSLayoutConstraint.activate([
    offerwallView.leadingAnchor.constraint(equalTo: view.leadingAnchor),     // safe area 가 아니라 화면 끝
    offerwallView.trailingAnchor.constraint(equalTo: view.trailingAnchor),
    offerwallView.topAnchor.constraint(equalTo: view.topAnchor),
    offerwallView.bottomAnchor.constraint(equalTo: view.bottomAnchor),
])
offerwallView.loadData()
```

### Menu 와 Filter

오퍼월 내의 메뉴와 필터의 UI 를 커스터마이징 할 수 있습니다. 각각 AdListMenuViewLayout 과 AdListFilterViewLayout 객체를 사용하며 다음과 같은 속성과 기본값을 가지고 있습니다.

```swift
class AdListMenuViewLayout {

    var menuBackgroundColor:UIColor = .clear
    var menuInset:UIEdgeInsets = UIEdgeInsets(top: 0, left: 10, bottom: 0, right: 10) // 메뉴뷰의 inset

    var itemButton = ButtonAttribute(width: TnkLayout.wrapContent,
                                     height: 45,
                                     font: TnkFonts.shared.fontManager.getBoldFont(ofSize: 18),
                                     colorNormal: TnkColor.semantic(argb1: 0xffaaaaaa, argb2: 0xff969696),
                                     colorHighlighted: TnkColor.semantic(argb1: 0xff000000, argb2: 0xffffffff),
                                     colorSelected: TnkColor.semantic(argb1: 0xff000000, argb2: 0xffffffff),
                                     cornerRadius: 0,
                                     strokeColor: .clear,
                                     strokeWidth: 0,
                                     backgroundNormal: UIColor.clear,
                                     backgroundHighlighted: UIColor.clear,
                                     backgroundSelected: UIColor.clear,
                                     inset: UIEdgeInsets(top: 10, left: 10, bottom: 10, right: 10))
        
    var itemSpace:CGFloat = 0  // 메뉴 아이템 사이 간격

    // ...
}

class AdListFilterViewLayout : AdListMenuViewLayout {
 
    override public init() {
        super.init()
        
        self.menuInset = UIEdgeInsets(top: 6, left: 20, bottom: 6, right: 20) // 메뉴뷰의 inset
        
        self.itemButton = ButtonAttribute(width: TnkLayout.wrapContent,
                                          height: 36,
                                          font: TnkFonts.shared.fontManager.getBoldFont(ofSize: 14),
                                          colorNormal: TnkColor.semantic(argb1: 0xff505050, argb2: 0xffe8e8e8),
                                          colorHighlighted: TnkColor.UI_DEFAULT_COLOR,
                                          colorSelected: TnkColor.UI_DEFAULT_COLOR,
                                          cornerRadius: 18,
                                          strokeColor: TnkColor.semantic(argb1: 0x90e0e0e0, argb2: 0xff505050),
                                          strokeWidth: 1,
                                          backgroundNormal: TnkColor.UI_DEFAULT_COLOR,
                                          backgroundHighlighted: TnkColor.PRIMARY_COLOR,
                                          backgroundSelected: TnkColor.PRIMARY_COLOR,
                                          inset: UIEdgeInsets(top: 7, left: 12, bottom: 7, right: 12))
        
        self.itemSpace = 4  // 메뉴 아이템 사이 간격
        
        // ...
    }
}
```

커스터마이징을 위해서 해당 객체를 생성하고 필요한 부분의 속성값을 변경한 후에 TnkLayout 의 registerMenuViewLayout() 함수를 이용해 등록합니다. 아래의 예시는 필터 메뉴에서 선택된 메뉴 항목의 배경색을 검은색으로 변경합니다.

```swift
// Filter 메뉴 UI 변경
let filterMenuLayout = AdListFilterViewLayout()
filterMenuLayout.itemButton.backgroundSelected = UIColor.black
filterMenuLayout.itemButton.backgroundHighlighted = UIColor.black
        
TnkLayout.shared.registerMenuViewLayout(type: .filter, viewClass: DefaultAdListMenuView.self, 
                                        viewLayout: filterMenuLayout)
```

### AlertControl

에러나 안내 표시를 위한 Alert 창의 UI 를 커스터마이징 할 수 있습니다. 아래의 AlertControl Protocol 을 구현한 클래스를 TnkLayout.shared.alertControl 에 지정합니다.

```swift
public protocol AlertControl : NSObjectProtocol {
    func showAlert(_ viewController:UIViewController?,
                   title:String?,
                   message:String,
                   agree:String,
                   reject:String?,
                   agreeAction:(()->Void)?,
                   rejectAction:(()->Void)?)
}

// 설정 예시
TnkLayout.shared.alertControl = MyAlertControl()

// OS 가 제공하는 Alert 기능을 사용하려면 아래와 같이 설정합니다.
TnkLayout.shared.alertControl = DefaultAlertControl()
```

### LoadingIndicator

광고 로딩 등의 작업이 진행 될 때 화면에 표시하는 loading indicator 를 커스터마이징 할 수 있습니다. 아래의 LoadingIndicator Protocol 을 구현한 클래스를 작성하시고 이 클래스의 객체를 생성하는 LoadingIndicatorFactory 클래스를 작성합니다. 작성된 LoadingIndicatorFactory 를 TnkLayout.shared.loadingIndicatorFactory 에 지정합니다.

```swift
public protocol LoadingIndicator : NSObjectProtocol {
    func startAnimating()
    func stopAnimating()
    func indicatorView() -> UIView
}

public protocol LoadingIndicatorFactory : NSObjectProtocol {
    func loadingIndicator() -> LoadingIndicator
}

// 설정 예시
TnkLayout.shared.loadingIndicatorFactory = MyLoadingIndicatorFactory()

// OS 가 제공하는 기본 UIActivityIndicator 를 사용하려면 아래와 같이 설정합니다.
TnkLayout.shared.loadingIndicatorFactory = DefaultLoadingIndicatorFactory()
```

## 4. 새로운 Layout 구현하기

SDK 가 제공하는 형태의 AdListItemView 가 아닌 새로운 형태의 UI 를 원하는 경우 아래의 AdListItemView 클래스를 상속받아서 직접 구현하실 수 있습니다.  AdListItemView 의 상세 정의는 여기를 참고하세요. &rightarrow; [AdListItemView](./AdListItemView_Swift.md)

아래와 같이 Feed 이미지와 Icon 이미지를 같이 사용하는 형태의 UI 를 직접 구현하면서 설명드리겠습니다. 전체 XCode 프로젝트는 여기에서 다운받으실 수 있습니다. [샘플 프로젝트 다운받기](./sdk/TnkOfferwallUISample_20230227.zip)

![offerwall_ui_test3](./img/offerwall_ui_test3.jpg)

AdListItemView 의 커스텀 UI 를 작성할 XIB 파일을 생성합니다. 여기에서는 CustomItemView.xib 파일을 생성하였습니다. Interface Builder 를 사용하여 원하는 형태의 UI 를 디자인합니다. 

![offerwall_ui_ib](./img/offerwall_ui_ib.jpg)

XIB 를 load 할 커스텀 UIView 를 생성하고 이를 사용하여 CustomAdListItemView 를 구현합니다. setData() 함수에서 광고 데이터를 화면에 표시하도록 구현합니다. 이때 광고 정보는 AdItem 객체를 통하여 전달됩니다. AdItem 내의 항목들은 여기를 참고하세요. &rightarrow; [AdItem 항목 보기](./AdItem_Swift.md)

```swift
import UIKit
import TnkRwdSdk2

class CustomAdListItemView : AdListItemView {
    var itemView:CustomItemView?
    
    override init(frame:CGRect) {
        super.init(frame:frame)
        
        itemView = loadView()
        
        if let view = itemView {
            contentView.addSubview(view)
            NSLayoutConstraint.activate([
                view.leftAnchor.constraint(equalTo: contentView.leftAnchor),
                view.rightAnchor.constraint(equalTo: contentView.rightAnchor),
                view.topAnchor.constraint(equalTo: contentView.topAnchor),
                view.bottomAnchor.constraint(equalTo: contentView.bottomAnchor),
            ])
            
            view.feedImageView.layer.cornerRadius = 16
            view.feedImageView.layer.borderWidth = 1
            view.feedImageView.layer.borderColor = UIColor.lightGray.cgColor
            
            view.iconImageView.layer.cornerRadius = 8
            view.iconImageView.layer.borderWidth = 1
            view.iconImageView.layer.borderColor = UIColor.lightGray.cgColor
        }
        
    }
    
    required init?(coder aDecoder: NSCoder) {
        fatalError("init(coder:) has not been implemented")
    }
    
    func loadView() -> CustomItemView {
        let bundleName = Bundle(for: type(of: self))
        let nib = UINib(nibName: "CustomItemView", bundle: bundleName)
        let view = nib.instantiate(withOwner: nil, options: nil).first as! CustomItemView
        view.translatesAutoresizingMaskIntoConstraints = false
        
        return view
    }
    
    override func getFeedImageView() -> UIImageView? {
        return itemView?.feedImageView
    }
    
    override func getIconImageView() -> UIImageView? {
        return itemView?.iconImageView
    }
    
    override func useImageFeed() -> Bool {
        return true
    }
    
    override func useImageIcon() -> Bool {
        return true
    }
    
    override func setData(_ adItem: AdItem?, row: Int, itemsPerPage: Int, itemIndex: Int, numberOfItems: Int) {
        if let adItem = adItem as? AdListItem {
            itemView?.titleLabel.text = adItem.appName
            itemView?.pointUnitLabel.text = adItem.pointUnit
            
            if adItem.state == .confirm {
                itemView?.descLabel.text = ""
                itemView?.pointAmountLabel.text = "설치확인 후 리워드가 지급됩니다."
                itemView?.pointUnitLabel.isHidden = true
            }
            else if adItem.state == .paid {
                itemView?.descLabel.text = ""
                itemView?.pointAmountLabel.text = "이미 지급된 광고입니다."
                itemView?.pointUnitLabel.isHidden = true
            }
            else if adItem.state == .disabled || adItem.state == .ended {
                itemView?.descLabel.text = ""
                itemView?.pointAmountLabel.text = "종료된 광고입니다."
                itemView?.pointUnitLabel.isHidden = true
            }
            else {
                itemView?.descLabel.text = adItem.cmpnDesc
                itemView?.pointAmountLabel.text = adItem.pointText
                itemView?.pointUnitLabel.isHidden = false
            }
        }
    }
}

class CustomItemView : UIView {
    @IBOutlet var feedImageView:UIImageView!
    @IBOutlet var iconImageView:UIImageView!
    @IBOutlet var titleLabel:UILabel!
    @IBOutlet var descLabel:UILabel!
    @IBOutlet var pointAmountLabel:UILabel!
    @IBOutlet var pointUnitLabel:UILabel!
}
```

CustomAdListItemView 에서 사용할 CustomAdListItemViewLayout 클래스를 생성합니다. 여기에서는 디자인 요소들이 모두 IB 를 사용하여 반영되었으므로 ItemView 의 크기를 계산하는 viewSize() 함수만 override 해줍니다. 

```swift
import UIKit
import TnkRwdSdk2

class CustomAdListItemViewLayout : AdListItemViewLayout {
    
    override func viewSize(_ parentSize:CGSize) -> CGSize {
        // 아이템 view 의 너비는 화면 너비에서 양쪽 inset 빼기
        let width = parentSize.width - sectionInset.left - sectionInset.right
        
        // 아이템 view의 너비에서 IB 의 feedImage 양쪽에 설정한 여백 빼기
        let feedWidth = width - 16 - 16
        
        // 피드 이미지 비율 320:167
        let feedHeight = feedWidth * 167 / 320
        let viewHeight = feedHeight + 12 + 72 + 10 + 12 // IB 에서 여백 + icon 높이 더하기
        
        return CGSize(width: width, height:viewHeight)
    }
}
```

마지막으로 CustomAdListItemView 와 CustomAdListItemViewLayout 클래스를 TnkLayout 객체에 등록하고 오퍼월을 띄웁니다.

```swift
import UIKit
import TnkRwdSdk2

class ViewController: UIViewController {

    override func viewDidLoad() {
        super.viewDidLoad()
        // Do any additional setup after loading the view.
        
        TnkSession.initInstance(appId: "c01060e0-XXXX-XXXX-XXXX-1d070e050302")
        TnkSession.sharedInstance()?.setUserName("testUser")
        
        TnkLayout.shared.registerItemViewLayout(type: .normal, viewClass: CustomAdListItemView.self, 
                                                viewLayout: CustomAdListItemViewLayout())
    }


    @IBAction
    func showOfferwall() {
        let vc = AdOfferwallViewController()
        vc.title = "TEST Offerwall"
        
        let navController = UINavigationController(rootViewController: vc)
        navController.modalPresentationStyle = .fullScreen
        navController.navigationBar.titleTextAttributes = [.foregroundColor: UIColor.black]
        self.present(navController, animated: true)
    }
}
```
