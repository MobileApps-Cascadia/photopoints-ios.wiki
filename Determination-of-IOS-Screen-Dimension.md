## Determination of IOS Screen Dimensions

This technique can be used to determine the size of images for download

Code
```swift
struct screen {
    static let width = UIScreen.main.bounds.size.width
    static let height = UIScreen.main.bounds.size.height
    static let widthRatio = UIScreen.main.bounds.size.width / 320
    static let heightRatio = (UIScreen.main.bounds.size.height == 480) ?1 :(UIScreen.main.bounds.size.height / 568)
    static let maxLength = max(screen.width, screen.height)
    static let minLength = min(screen.width, screen.height)
}
```

Usage Examples
```swift
// Set UILabel size using on the above struct

UILabel(frame: CGRect(x: 10, y: 0, width: screen.width - 20, height: screen.height - 64))

// Tailor app behavior to specific device

static let iPhoneX = UIDevice.current.userInterfaceIdiom == .phone && screen.maxLength == 812.0
```

Credits:
TechnoTipStack: [Check iOS Device Screen Width Height Width Ratio in Swift](https://technotipstack.com/check-ios-device-screen-width-height-width-ratio-height-ratio-max-length-and-min-length-in-swift/)
