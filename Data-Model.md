The **PhotoPoints** data model is designed for extension to additional sites. This requires separating core classes and properties essential to the application concept from those fitting, but not necessarily unique to, the original North Creek Forest site. 

## CoreData Model


<img src="https://github.com/MobileApps-Cascadia/photopoints-ios/blob/develop/Documentation/coredata-model.png">

## API JSON Record Structure

**Items:**


```
[
    {
        "id": "28097",
        "label": "Pacific Willow",
        "enabled": true,
        "qr_code": "https:\/\/www.plantsmap.com\/plants\/28097",
        "type": "plant",
        "location": {
            "latitude": 47.775036,
            "longitude": -122.191449,
            "altitude": 0
        },
        "details": {
            "species_name": "Salix lucida ssp. Lasiandra",
            "common_names": "Pacific Willow, Yellow Willow, Waxy Willow",
            "short_description": "Pacific Willow",
            "full_description": "Pacific Willow",
            "category": "Deciduous, Tree",
            "site": "2",
            "story": "Pacific willow contributes to wildlife cover for species such as deer, mice, voles, beavers, and birds. Beavers use this willow in the construction of their dams.\n\nWillows grow rapidly and quickly provide part-shade. This creates poorer conditions for weeds by over-shading, and better conditions for fish by cooling streams. Willow's roots also grow swiftly which controls soil erosion. This tree is easily grown from cuttings, making a cost effective plant source.\n"
        },
        "images": [
            {
                "basefile": "0de693ef54a38b1224975fad7cac4e39",
                "filename": "0de693ef54a38b1224975fad7cac4e39",
                "imageType": "full",
                "fileformat": "png",
                "url": "https:\/\/photopoints.gomezfox.net\/images\/0de693ef54a38b1224975fad7cac4e39.png"
            }
        ]
    }
]
```