## Create

Link to existing media asset:
```swift
AzureData.createAttachment(databaseId, collectionId: collectionId, documentId: documentId, attachmentId: attachmentId, contentType: contentType, mediaUrl: mediaUrl) { response in
    if let attachment = response.resource {
        print(attachment)
    } else if let error = response.error {
        error.printLog()
    }
}
```

Or upload the media directly:
```swift
AzureData.createAttachment(databaseId, collectionId: collectionId, documentId: documentId, contentType: contentType, mediaName: mediaName, media: media) { response in
    if let attachment = response.resource {
        print(attachment)
    } else if let error = response.error {
        error.printLog()
    }
}
```

## List

```swift
AzureData.attachemnts(databaseId, collectionId: collectionId, documentId: documentId) { response in
    if let attachments = response.resource?.items {
        print(attachments)
    } else if let error = response.error {
        error.printLog()
    }
}
```

## Delete

```swift
AzureData.delete (attachment, databaseId: databaseId, collectionId: collectionId, documentId: documentId) { success in
    if success { /* successfully deleted */ }
}
```

## Replace

Link to existing media asset:
```swift
AzureData.replace(databaseId, collectionId: collectionId, documentId: documentId, attachmentId: attachmentId, contentType: contentType, mediaUrl: mediaUrl) { response in
    if let attachment = response.resource {
        print(attachment)
    } else if let error = response.error {
        error.printLog()
    }
}
```

Or upload the media directly:
```swift
AzureData.replace(databaseId, collectionId: collectionId, documentId: documentId, attachmentId: attachmentId, contentType: contentType, mediaName: mediaName, media: media) { response in
    if let attachment = response.resource {
        print(attachment)
    } else if let error = response.error {
        error.printLog()
    }
}
```