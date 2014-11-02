#### PushNoteRequest
- **device_iden** `string`
- **email** `string`
- **type** `string`
- **title** `string`
- **body** `string`

#### PushListRequest
- **device_iden** `string`
- **email** `string`
- **type** `string`
- **title** `string`
- **items** `List<string>`

#### PushAddressRequest
- **device_iden** `string`
- **email** `string`
- **type** `string`
- **name** `string`
- **address** `string`

#### PushLinkRequest
- **device_iden** `string`
- **email** `string`
- **type** `string`
- **title** `string`
- **url** `string`
- **body** `string`

#### PushFileRequest
- **device_iden** `string`
- **email** `string`
- **type** `string`
- **file_name** `string`
- **file_type** `string`
- **file_stream** `Stream`
- **file_url** `string`
- **body** `string`