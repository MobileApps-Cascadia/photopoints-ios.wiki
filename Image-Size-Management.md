## Size Classes

For prototyping, we are not concerned with resizing images, as it doesn't appear to pose a risk to the app functioning adequately. Below is our planned approach for production.

Images associated with Item objects are used throughout the application with several distinct sizes:

* Full: full size from server. Used when pinching and zooming to see the full detail of user photos.
* Detail: width equal to that of the device minus padding. Used in the detail view to display Item images.
* Collection: width approximately equal to one seventh that of the device with equal height. Used in the detail view to preview user photos.
* Thumbnail: width and height equal to table cell height plus padding. Used in main table of PhotoPoints to display Item images.
<table style="width:100%">
<tr>
<th>Full</th>
<th>Detail</th>
<th>Collection</th>
<th>Thumbnail</th>
</tr>
<tr>
<td><img src="https://github.com/MobileApps-Cascadia/photopoints-ios/blob/develop/Documentation/imgtype_default.png" width="150"></td>
<td><img src="https://github.com/MobileApps-Cascadia/photopoints-ios/blob/develop/Documentation/imgtype_detail.png" width="150"></td>
<td><img src="https://github.com/MobileApps-Cascadia/photopoints-ios/blob/develop/Documentation/imgtype_collection.png" width="150"></td>
<td><img src="https://github.com/MobileApps-Cascadia/photopoints-ios/blob/develop/Documentation/imgtype_thumbnail.png" width="150"></td>
</tr>
</table>

Full images are loaded from the web to the application's document directory, with paths recorded in CoreData. Once this is complete, ImageManager will create resized images appropriate to the specific device running the app. This is accomplished by passing in the width and height of the UIScreen in the resizing methods.

Once an image has been resized, it is added to the document directory and its path is recorded in CoreData. This way, image resizing only needs to be done once.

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
