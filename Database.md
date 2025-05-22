### Database

#### Firestore Setup

- **Database**: Firestore (in Native mode)
- **Collection**: `SensitiveImages`
- **Document ID**: `imageId` (used as the unique identifier)
- **Fields**:
  - `imageId` (string): Google Photos image ID (same as document ID)
  - `status` (string): Either `"Sensitive"` or `"Not Sensitive"`
  - `updatedAt` (timestamp): UNIX timestamp for when the document was last modified

#### Firestore Logic

Firestore is schemaless, but our code behaves as follows when saving:

```js
await imagesRef.doc(imageId).set({
  imageId,
  status,
  updatedAt: Date.now()
});
```

Retrieving marked IDs:

```js
const snapshot = await imagesRef.get();
const markedIds = snapshot.docs.map(doc => doc.id);
```

#### Backend Endpoints Used

- `GET /get-marked-images`  
  Queries all documents in the `SensitiveImages` collection and returns their IDs to skip already-labeled images.

- `POST /mark-sensitive`  
  Creates or updates a Firestore document with `imageId` and `status`, storing whether the image is sensitive or not.