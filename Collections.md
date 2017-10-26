## Create

```swift
AzureData.createCollection(databaseId, collectionId: newCollectionId) { response in
    if let collection = response.resource {
        print(collection)
    } else if let error = response.error {
        error.pringLog()
    }
}
```

Or directly from an instance of `ADDatabase`:
```swift
database.create(collectionWithId: newCollectionId) { response in
    if let collection = response.resource {
        print(collection)
    } else if let error = response.error {
        error.pringLog()
    }
}
```

## List

```swift
AzureData.collections(databaseId) { response in
    if let collections = response.resource?.items {
        print(collections)
    } else if let error = response.error {
        error.printLog()
    }
}
```

Or directly from an instance of `ADDatabase`
```swift
database.getCollections () {
    if let collections = response.resource?.items {
        print(collections)
    } else if let error = response.error {
        error.printLog()
    }
}
```

## Get

```swift
AzureData.collection(databaseId, collectionId: collectionId) { response in
    if let collection = response.resource {
        print(collection)
    } else if let error = response.error {
        error.pringLog()
    }
}
```

Or directly from an instance of `ADDatabase`
```swift
database.get (collectionWithId: newCollectionId) { response in
    if let collection = response.resource {
        print(collection)
    } else if let error = response.error {
        error.printLog()
    }
}
```

## Delete

```swift
AzureData.delete(collection, databaseId: databaseId) { success in
    if success { /* successfully deleted */ }
}
```

Or directly from an instance of `ADDatabase`
```swift
database.delete (collection: collection) { success in
    if success { /* successfully deleted */ }
}
```

## Replace

```swift
// TODO...
```