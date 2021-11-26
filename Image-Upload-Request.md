You can make a image upload request like this example:

```dart
 Future<String?> uploadFile({required File file}) async {
    final _formData = FormData.fromMap({
      "image": await MultipartFile.fromFile(file.path)
    });
    return (await _networkManager.uploadFile<String>('http/upload_server.com', _formData,
            headers: Map.fromEntries([MapEntry('custom_config', '{"type":"ATTACHMENT"}')])))
        .data;
  }
```