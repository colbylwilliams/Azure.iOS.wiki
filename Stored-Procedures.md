## Create

```swift
AzureData.createStoredProcedure (databaseId, collectionId: collectionId, storedProcedureId: storedProcedureId, body: body) { response in
    if let storedProcedure = response.resource {
        print(storedProcedure)
    } else if let error = response.error {
        error.printLog()
    }
}
```

Or directly from an instance of `ADDocumentCollection`
```swift
collection.create (storedProcedureWithId: storedProcedureId, andBody: body) { response in
    if let storedProcedure = response.resource {
        print (storedProcedure)
    } else if let error = response.error {
        error.printLog()
    }
}
```

## List

```swift
AzureData.storedProcedures(databaseId, collectionId: collectionId) { response in
    if let storedProcedures = response.resource?.items {
        print(storedProcedures)
    } else if let error = response.error {
        error.printLog()
    }
}
```

Or directly from an instance of `ADDocumentCollection`
```swift
collection.getStoredProcedures () { response in
    if let storedProcedures in response.resource?.list {
        print(storedProcedures)
    } else if let error = response.error {
        error.printLog()
    }
}
```

## Delete

```swift
AzureData.delete(storedProcedure, databaseId: databaseId, collectionId: collectionId) { success in
    if success { /* successfully deleted */ }
}
```

Or directly from an instance of `ADDocumentCollection`
```swift
collection.delete (storedProcedure) { success in
    if success { /* successfully deleted */ }
}
```

## Replace

```swift
AzureData.replace (databaseId, collectionId: collectionId, storedProcedureId: storedProcedureId, body: body) { response in
    if let storedProcedure = response.resource {
        print(storedProcedure)
    } else if let error = response.error {
        error.printLog()
    }
}
```

Or directly from an instance of `ADDocumentCollection`
```swift
collection.replace (storedProcedureWithId: storedProcedureId, andBody: body) { response in
    if let storedProcedure = response.resource {
        print (storedProcedure)
    } else if let error = response.error {
        error.printLog()
    }
}
```

## Execute

```swift
AzureData.execute (databaseId, collectionId: collectionId, storedProcedureId: storedProcedureId, parameters: parameters) { data in
    // data = response from stored procedure
}
```

Or directly from an instance of `ADDocumentCollection`
```swift
collection.execute (storedProcedureWithId: storedProcedureId, usingParameters: parameters) { data in
    // data = response from stored procedure
}
```