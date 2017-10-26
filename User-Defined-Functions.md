## Create

```swift
AzureData.createUserDefinedFunction (databaseId, collectionId: collectionId, functionId: functionId, body: body) { response in
    if let userDefinedFunction = response.resource {
        print(userDefinedFunction)
    } else if let error = response.error {
        error.printLog()
    }
}
```

Or directly from an instance of `ADDocumentCollection`
```swift
collection.create (userDefinedFunctionWithId: userDefinedFunctionId, andBody: body) { response in
    if let userDefinedFunction = response.resource {
        print (userDefinedFunction)
    } else if let error = response.error {
        error.printLog()
    }
}
```

## List

```swift
AzureData.userDefinedFunctions(databaseId, collectionId: collectionId) { response in
    if let udfs = response.resource?.items {
        print(udfs)
    } else if let error = response.error {
        error.printLog()
    }
}
```

Or directly from an instance of `ADDocumentCollection`
```swift
collection.getUserDefinedFunctions () { response in
    if let userDefinedFunctions in response.resource?.list {
        print(userDefinedFunctions)
    } else if let error = response.error {
        error.printLog()
    }
}
```

## Delete

```swift
AzureData.delete(udf, databaseId: databaseId, collectionId: collectionId) { success in
    if success { /* successfully deleted */ }
}
```

Or directly from an instance of `ADDocumentCollection`
```swift
collection.delete (userDefinedFunction) { success in
    if success { /* successfully deleted */ }
}
```

## Replace

```swift
AzureData.replace (databaseId, collectionId: collectionId, functionId: functionId, body: body) { response in
    if let userDefinedFunction = response.resource {
        print(userDefinedFunction)
    } else if let error = response.error {
        error.printLog()
    }
}
```

Or directly from an instance of `ADDocumentCollection`
```swift
collection.replace (userDefinedFunctionWithId: userDefinedFunctionId, andBody: body) { response in
    if let userDefinedFunction = response.resource {
        print (userDefinedFunction)
    } else if let error = response.error {
        error.printLog()
    }
}
```