## Create

```swift
AzureData.createTrigger (databaseId, collectionId: collectionId, triggerId: triggerId, triggerBody: triggerBody, operation: operation, triggerType: triggerType) { response in
    if let trigger = response.resource {
        print(trigger)
    } else if let error = response.error {
        error.printLog()
    }
}
```

Or directly from an instance of `ADDocumentCollection`
```swift
collection.create (triggerWithId: triggerId, andBody: body, operation: operation, type: type) { response in
    if let trigger = response.resource {
        print (trigger)
    } else if let error = response.error {
        error.printLog()
    }
}
```

## List

```swift
AzureData.triggers(databaseId, collectionId: collectionId) { response in
    if let triggers = response.resource?.items {
        print(triggers)
    } else if let error = response.error {
        error.printLog()
    }
}
```

Or directly from an instance of `ADDocumentCollection`
```swift
collection.getTriggers () { response in
    if let triggers in response.resource?.list {
        print(triggers)
    } else if let error = response.error {
        error.printLog()
    }
}
```

## Delete

```swift
AzureData.delete(trigger, databaseId: databaseId, collectionId: collectionId) { success in
    if success { /* successfully deleted */ }
}
```

Or directly from an instance of `ADDocumentCollection`
```swift
collection.delete (trigger) { success in
    if success { /* successfully deleted */ }
}
```

## Replace

```swift
AzureData.replace (databaseId, collectionId: collectionId, triggerId: triggerId, triggerBody: triggerBody, operation: operation, triggerType: triggerType) { response in
    if let trigger = response.resource {
        print(trigger)
    } else if let error = response.error {
        error.printLog()
    }
}
```

Or directly from an instance of `ADDocumentCollection`
```swift
collection.replace (triggerWithId: triggerId, andBody: body, operation: operation, type: type) { response in
    if let trigger = response.resource {
        print (trigger)
    } else if let error = response.error {
        error.printLog()
    }
}
```