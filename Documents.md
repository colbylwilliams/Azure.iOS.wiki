## Create

```swift
let newDocument = ADDocument()
			
newDocument["aNumber"] = 1_500_000
newDocument["aString"] = "Hello!"
			
AzureData.createDocument(databaseId, collectionId: collectionId, document: newDocument) { response in
    if let document = response.resource {
        print(document)
    } else if let error = response.error {
        error.pringLog()
    }
}
```

Or directly from an instance of `ADDocumentCollection`
```swift
let newDocument = ADDocument()
			
newDocument["aNumber"] = 1_500_000
newDocument["aString"] = "Hello!"

collection.create (document: newDocument) { response in
    if let document = response.resource {
        print (document)
    } else if let error = response.error {
        error.printLog()
    }
}
```

## List

```swift
AzureData.documents(ADDocument.self, databaseId: databaseId, collectionId: collectionId) { response in
    if let documents = response.resource?.items {
        print(documents)
    } else if let error = response.error {
        error.printLog()
    }
}
```

Or directly from an instance of `ADDocumentCollection`
```swift
collection.get (documentsAs: ADDocument.self) { response in
    if let documents in response.resource?.list {
        print(documents)
    } else if let error = response.error {
        error.printLog()
    }
}
```

## Get

```swift
AzureData.document(ADDocument.self, databaseId: databaseId, collectionId: collectionId, documentId: documentId) { response in
    if let document = response.resource {
        print(document)
    } else if let error = response.error {
        error.pringLog()
    }
}
```

Or directly from an instance of `ADDocumentCollection`
```swift
collection.get(documentWithResourceId: documentId: as: ADDocument.self) { response in
    if let document = response.resource {
        print (document)
    } else if let error = response.error {
        error.printLog()
    }
}
```

## Delete

```swift
AzureData.delete(document, databaseId: databaseId, collectionId: collectionId) { success in
    if success { /* successfully deleted */ }
}
```

Or directly from an instance of `ADDocumentCollection`
```swift
collection.delete (document: document) { success in
    if success { /* successfully deleted */ }
}
```

## Replace

```swift
AzureData.replace(databaseId, collectionId: collectionId, document: newDocument) { response in
    if let document = response.resource {
        print(document)
    } else if let error = response.error {
        error.pringLog()
    }
}
```

Or directly from an instance of `ADDocumentCollection`
```swift
collection.replace (document: document) { response in
    if let document = response.resource {
        print (document)
    } else if let error = response.error {
        error.printLog()
    }
}
```

## Query

```swift
let query = ADQuery.select("firstName", "lastName", ...)
                   .from("People")
                   .where("firstName", is: "Colby")
                   .and("lastName", is: "Williams")
                   .and("age", isGreaterThanOrEqualTo: 20)
                   .orderBy("_etag", descending: true)

AzureData.query(databaseId, collectionId: documentCollectionId, query: query) { response in
    if let items = response.resource?.items {
        for item in items {
            print(item)
        }
    } else if let error = response.error {
        error.printLog()
    }
}
```

Or directly from an instance of `ADDocumentCollection`
```swift
let query = ADQuery.select("firstName", "lastName", ...)
                   .from("People")
                   .where("firstName", is: "Colby")
                   .and("lastName", is: "Williams")
                   .and("age", isGreaterThanOrEqualTo: 20)
                   .orderBy("_etag", descending: true)

collection.query (documentsWith: query) { response in
    if let documents in response.resource?.list {
        print(documents)
    } else if let error = response.error {
        error.printLog()
    }
}
```