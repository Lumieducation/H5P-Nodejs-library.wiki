The Ajax-Endpoint is the endpoint that the Editor uses to load and save data from the server. Instead of providing different endpoints the H5P-Team used one endpoint which can be configured via the `ajaxPath`-field in the [Editor-Integration-Object](https://github.com/Lumieducation/H5P-Editor-Nodejs-library/blob/master/src/default_editor_integration.json)

As far as my research goes, it works like this:

` GET or POST /ajaxPath?action= `


### 1. Get Content-Type-Cache

Method:
` GET /ajaxPath?action=content-type-cache ` 

Response: 
```ts 
{
"outdated": boolean,
"libraries": Array<Library>
}
```

See [[Communication with the H5P Hub]] for details on how to construct the content type cache (which confusingly is actually a "view" of the user on the usable libraries).

[Example of a response](https://github.com/Lumieducation/H5P-Editor-Nodejs-library/blob/ba394e6172a44a52f4e01faa69743ab60d6756e1/src/content_type_cache.json)

### 2. Get Libraries

Method: 
`GET /ajaxPath?action=libraries?machineName=<machine_name>&majorVersion=<major_version>&minorVersion=<minor_version>`

Response: 
```ts
{
"semantics": LibrarySemantics,
"language": LibraryLanguage,
"javascript": Array<JSDependency>,
"css": Array<CSSDependency>,
"translation": LibraryTranslation
}
```
### 3. Post Libraries

Method:
`POST /ajaxPath?action=libraries`

Body:

```ts
Array<LibraryName>
```

Example:
`["H5P.AdvancedText 1.1", "H5P.AppearIn 1.0"]`

Response:
```ts
Array<Library>
```

### 4. Post files

Method:
` POST /ajaxPath?action=files`

Body: file

Response: 
```ts
{
mime: MimeType,
path: Path
}
```

### 5. Filter

Method:
` POST /????`

Body (form data): 
```ts
libraryParameters = {
  library: string, // machine name with whitespace
  params: any, // content paramteres
  metadata: { // = subset of IContentMetadata
    title: string,
    license: string
  }
}
```

Response: 
```ts
{
  data: {
    // ... the filtered data from the request (same basic structure)
  },
  success: boolean
}
```

I hope this makes it a little bit clearer and helps you understand how the H5P-Editor works. There might be other mechanisms that I am not aware of, so please feel free to contribute and share your knowledge about the H5P-Structure.