DB 👉 Google Cloud Datastore

# User
- ID `string`
- Name `string`
- Icon `string`
- Deleted `bool`
- Admin `bool`
- CreatedAt `time.Time`
- UpdatedAt `time.Time`

# Comment
- ID `int`
- CommentText `string`
- Deleted `bool`
- UserKey `*datastore.Key`
- MovieID `int`
- CreatedAt `time.Time`
- UpdatedAt `time.Time`