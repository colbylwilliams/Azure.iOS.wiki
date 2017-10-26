## List

```swift
AzureData.offers { response in
    if let offers = response.resource?.items {
        print(offers)
    } else if let error = response.error {
        error.printLog()
    }
}
```

## Get

```swift
AzureData.offer(offerId) { response in
    if let offer = response.resource {
        print(offer)
    } else if let error = response.error {
        error.pringLog()
    }
}
```

## Replace

```swift
// TODO...
```

## Query

```swift
// TODO...
```
