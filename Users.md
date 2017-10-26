## Create

```swift
AzureData.createUser(databaseId, userId: newUserId) { response in
    if let user = response.resource {
        print(user)
    } else if let error = response.error {
        error.pringLog()
    }
}
```

Or directly from an instance of `ADDatabase`
```swift
database.create (userWithId: newUserId) { response in
    if let user = response.resource {
        print(user)
    } else if let error = response.error {
        error.printLog()
    }
}
```

## List

```swift
AzureData.users(databaseId) { response in
    if let users = response.resource?.items {
        print(users)
    } else if let error = response.error {
        error.printLog()
    }
}
```

Or directly from an instance of `ADDatabase`
```swift
database.getUsers () {
    if let users = response.resource?.items {
        print(users)
    } else if let error = response.error {
        error.printLog()
    }
}
```

## Get

```swift
AzureData.user(databaseId, userId: userId) { response in
    if let user = response.resource {
        print(user)
    } else if let error = response.error {
        error.pringLog()
    }
}
```

Or directly from an instance of `ADDatabase`
```swift
database.get (userWithId: newUserId) { response in
    if let user = response.resource {
        print(user)
    } else if let error = response.error {
        error.printLog()
    }
}
```

## Delete

```swift
AzureData.delete(user, databaseId: databaseId) { success in
    if success { /* successfully deleted */ }
}
```

Or directly from an instance of `ADDatabase`
```swift
database.delete (user: user) { success in
    if success { /* successfully deleted */ }
}
```

## Replace

```swift
AzureData.replace (databaseId, userId: userId, newUserId: newUserId) { response in
    if let user = response.resource {
        print(user)
    } else if let error = response.error {
        error.printLog()
    }
}
```

Or directly from an instance of `ADDatabase`
```swift
database.replace (userWithId: userId) { response in
    if let user = response.resource {
        print(user)
    } else if let error = response.error {
        error.printLog()
    }
}
```