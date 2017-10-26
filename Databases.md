## Create

```swift
AzureData.createDatabase(newDatabaseId) { response in
    if let database = response.resource {
        print(database)
    } else if let error = response.error {
        error.pringLog()
    }
}
```

## List

```swift
AzureData.databases { response in
    if let databases = response.resource?.items {
        print(databases)
    } else if let error = response.error {
        error.printLog()
    }
}
```

## Get

```swift
AzureData.database(databaseId) { response in
    if let database = response.resource {
        print(database)
    } else if let error = response.error {
        error.pringLog()
    }
}
```

## Delete

```swift
AzureData.delete(databaseId) { success in
    if success { /* successfully deleted */ }
}
```