## Create

```swift
AzureData.createPermission (resource, databaseId: databaseId, userId: userId, permissionId: permissionId, permissionMode: permissionMode) { response in
    if let permission = response.resource {
        print(permission)
    } else if let error = response.error {
        error.printLog()
    }
}
```

## List

```swift
AzureData.permissions (databaseId, userId: databaseId) { response in
    if let permissions = response.resource?.items {
        print(permissions)
    } else if let error = response.error {
        error.printLog()
    }
}
```

## Get

```swift
AzureData.permission (databaseId, userId: String, permissionId: permissionId) { response in
    if let permission = response.resource {
        print(permission)
    } else if let error = response.error {
        error.pringLog()
    }
}
```

## Delete

```swift
AzureData.delete(permission, databaseId: databaseId, collectionId: collectionId, userId: userId) { success in
    if success { /* successfully deleted */ }
}
```

## Replace

```swift
AzureData.replace (databaseId, userId: userId, permissionId: permissionId, permissionMode: permissionMode, resource: resource) { response in
    if let permission = response.resource {
        print(permission)
    } else if let error = response.error {
        error.printLog()
    }
}
```