For prototyping, we are not concerned with resizing images, as it doesn't appear to pose a risk to the app functioning adequately. Below is our planned approach for production.

Images associated with PointItem objects are used throughout the application with several distinct sizes:

* Raw: full raw size from server. Used when pinching and zooming to see the full detail of an image.
* Detail: width equal to that of the device; image cropped to safe area height / 2. Used in the detail view.
* Collection: width approximately equal to half of the device's; equal height. Used in the collection view.
* Thumbnail: width approximately equal to one fifth of the device's; equal height. Used in the detail view.
<table>
<tr>
<th>Raw</th>
<th>Detail</th>
<th>Collection</th>
<th>Thumbnail</th>
</tr>
<tr>
<td><img src="https://github.com/MobileApps-Cascadia/photopoints-ios/blob/develop/Documentation/imgtype_default.png" width="200" height="432"></td>
<td><img src="https://github.com/MobileApps-Cascadia/photopoints-ios/blob/develop/Documentation/imgtype_detail.png" width="200" height="432"></td>
<td><img src="https://github.com/MobileApps-Cascadia/photopoints-ios/blob/develop/Documentation/imgtype_collection.png" width="200" height="432"></td>
<td><img src="https://github.com/MobileApps-Cascadia/photopoints-ios/blob/develop/Documentation/imgtype_thumbnail.png" width="200" height="432"></td>
</tr>
</table>

Default images are loaded from the web to the application's document directory, with paths recorded in Realm. All sizes are obtained by resizing from Default, as needed. The ImageManager class is responsible for creating resized images appropriate to the specific device running the app. This is accomplished by passing in the width and height of the UIScreen in the resizing methods.

Once an image has been resized, it is added to the document directory and it's path is recorded in Realm. This way, image resizing only needs to be done once.
